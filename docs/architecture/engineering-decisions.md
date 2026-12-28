# AutoParts Hub Engineering Decisions

**Document status:** Design guidance for the target architecture. These decisions are not all implemented yet.

This document explains the reasoning behind key architecture choices and calls out their trade-offs. The repository currently contains service directories and local infrastructure configuration, but not running application services; implementation should preserve these principles or update the decisions when evidence warrants it.

## 1. Why choose microservices instead of a modular monolith?

The accepted ADR chooses independently deployable Spring Boot services because AutoParts Hub has distinct business capabilities—catalog, inventory, cart, ordering, payment, and notifications—that may have different change rates, scaling needs, and operational requirements. Service boundaries make ownership explicit and let a capability be deployed or scaled without releasing the entire application. Kafka-based workflows can also decouple follow-up work such as notifications from the checkout request.

This is not a claim that microservices are inherently simpler or faster to build. A well-structured modular monolith would offer simpler local development, testing, transactions, and deployment, with less network and operational overhead. It is a reasonable choice while the team, traffic, and deployment needs are small or uncertain. Microservices are justified only if independent ownership, deployment, or scaling provides enough value to pay for distributed tracing, network failure handling, data consistency, and production operations. The services should remain business-capability boundaries rather than splitting into tiny technical components.

## 2. Why should Inventory Service own its database?

Inventory Service is the authority for stock quantities and availability. It should be the only service that changes inventory records and defines rules such as reservation, release, and adjustment. Owning the data prevents Catalog or Order from bypassing those rules, reduces schema coupling, and allows inventory storage and migrations to evolve independently.

“Own its database” means exclusive logical ownership, not necessarily a separate PostgreSQL server. Services may share a database server in a small deployment, but they should use isolated databases or schemas and credentials where practical, and other services must not query or update inventory tables directly. Other services ask Inventory Service through an API for an immediate availability decision or consume its published events for eventual updates. The current Compose setup has one shared PostgreSQL database and does not yet enforce this boundary.

## 3. Should Order Service call Payment Service synchronously or through Kafka?

Use a **hybrid approach**, based on what the caller needs to know:

- During checkout, Order Service should make a bounded synchronous request to Payment Service to initiate or authorize a payment when the customer needs an immediate acceptance or decline result. Apply a timeout, use an idempotency key, and treat a timeout as an unknown/pending outcome—not proof that the payment failed. Do not hold a database transaction open while waiting on the network.
- Payment Service should publish asynchronous Kafka events for later outcomes, such as capture, settlement, failure, refund, or provider callbacks. Order Service consumes those events and advances the order state. Notifications and other downstream reactions should also be asynchronous.

A synchronous call gives a direct response and a simpler checkout interaction, but couples availability and latency: if Payment Service or its provider is slow or unavailable, checkout may be delayed or fail. Kafka decouples services and supports eventual processing and retries, but introduces pending states, eventual consistency, duplicate/out-of-order delivery handling, and more complicated customer feedback. Making payment initiation entirely asynchronous can be appropriate if checkout is explicitly modeled as “order pending payment,” but the client must then receive and display that state rather than assume payment is complete.

For consistency, Order and Payment must coordinate as a saga, not as a distributed database transaction. Persist state transitions, make operations and event handlers idempotent, and define compensating actions (for example, release a reservation or cancel an order) for failures. The exact payment contract and saga ownership remain to be designed.

## 4. What if Catalog Service goes down? Can customers still view existing orders?

Catalog unavailability should prevent or degrade catalog-dependent actions such as browsing current listings, searching, and obtaining fresh product details. The gateway should report the affected operation clearly and use timeouts/circuit breaking rather than allowing calls to hang. A cache may serve explicitly stale catalog data if product freshness rules permit it, but a cache is not a substitute for a defined availability policy.

Customers should still be able to view existing orders if Order Service and its data store are available. At order placement, Order Service should persist an immutable purchase-time snapshot for each line item—such as SKU, display name, quantity, and unit price—alongside stable identifiers. The order history/detail view then reads that snapshot rather than querying Catalog for every request. This preserves what the customer actually ordered even if a product is renamed, repriced, removed, or temporarily unavailable. The UI can separately label current catalog information as unavailable or stale. Payment status may be independently delayed if Payment Service is also unavailable, but the order record itself should remain readable.

## 5. Why use Redis alongside PostgreSQL?

PostgreSQL is the durable source of truth for transactional business records. Redis is an optional low-latency in-memory store for data that can be recomputed or has an explicit expiration/freshness policy—for example, hot catalog read caches, short-lived cart/session data, or rate-limit counters, if those use cases are selected.

Redis can reduce repeated database reads and response latency, but adds another dependency and consistency/invalidation problems. It must not become the only copy of orders, payments, or inventory. For correctness-sensitive inventory and payment decisions, use authoritative service data and well-defined reservations/transactions; a stale cache must not confirm stock or payment. The Compose file provides Redis locally with persistence enabled, but no current application code uses it and no key ownership, TTL, eviction, or failure policy has been defined. Each service should own its cache keys and tolerate cache loss or unavailability according to the use case.

## 6. What if an order is saved but Kafka publishing fails?

If Order Service commits an order to PostgreSQL and then publishes directly to Kafka, the database write and broker publish are two independent operations. A process crash or broker failure between them can leave a saved order with no event; publishing first can instead create an event for an order that never commits. A simple “save, then publish” sequence is not reliable enough for business-critical transitions.

Use the **transactional outbox** pattern: in one PostgreSQL transaction, persist the order state and an outbox record describing the event. A separate publisher reads pending outbox records and retries delivery until Kafka acknowledges them, then marks them delivered. The order commit and intent to publish are therefore atomic. Delivery can still be repeated (for example, after a lost acknowledgment), so consumers must deduplicate or otherwise process events idempotently using a stable event ID. Monitor outbox age and retry failures, and define retention/recovery procedures.

Until an outbox publisher is implemented, the system must not claim reliable event delivery. The current repository does not yet implement the order database or Kafka publishers/consumers.

## 7. Why use an API Gateway instead of having React call every microservice?

The gateway gives the browser one stable public API entry point. It hides internal service locations and topology, centralizes routing and appropriate edge policies (such as authentication enforcement, TLS termination, rate limits, CORS, and consistent error handling), and reduces the number of backend endpoints the client must know. It also lets internal services be reorganized without requiring a frontend release for every topology change.

If React called each service directly, the browser would need to know every service URL, handle cross-origin and authentication details repeatedly, and cope with partial failures across many independently changing APIs. It would also expose more internal endpoints and make client logic tightly coupled to service boundaries. The gateway is not a place for all business logic and should not become a bottleneck or a single point of failure; keep it thin, scale it horizontally, and put business rules and data ownership in their respective services. For specialized high-volume APIs, direct client access could be reconsidered only with explicit security, versioning, and operational justification.

The gateway directory exists in the repository, but routes, authentication filters, and deployment behavior are not implemented yet.

