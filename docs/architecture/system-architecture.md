# AutoParts Hub System Architecture

**Document status:** Target architecture; application implementation is not yet present.  
**Last updated:** December 29, 2026

## System overview

AutoParts Hub is designed as an automotive spare-parts marketplace. A customer should be able to browse parts, check availability, manage a cart, submit an order, complete payment, and receive updates. The repository lays out service areas for these capabilities and a local infrastructure stack, but it does not currently contain application source, build manifests, runtime service configuration, or a frontend implementation. Therefore, the flows and boundaries below describe the intended design, not verified runtime behavior.

The target runtime uses a React client, an API gateway, independently deployable Spring Boot services, PostgreSQL and Redis for state, and Kafka for asynchronous events. A service discovery server is also represented in the repository. See [ADR-001](../adr/ADR-001-microservices-architecture.md) for the architecture decision and trade-offs.

## Client-to-gateway request flow

The intended request path is:

1. A browser-based React client sends an HTTPS request to the API gateway. The actual deployment URL, routes, and TLS termination point are not yet configured.
2. The gateway is the intended public entry point. It should route the request to the appropriate backend capability and enforce shared edge concerns such as authentication/authorization checks, request validation, and consistent error handling where appropriate. Exact route and security policies remain to be defined.
3. For an authenticated request, the gateway and/or destination service should validate the caller's identity and permissions. The location and format of tokens, and which component owns authorization decisions, have not yet been specified.
4. The destination service performs its own business validation and reads or changes data it owns. If checkout needs another service's immediate decision, it uses an explicit synchronous service API; work that can complete later is communicated as an event.
5. The gateway returns the destination service's response to the client. Long-running workflows should expose a pending state and report subsequent progress through a defined client-facing mechanism, which is not yet selected.

Service discovery and gateway routing integration are target-design expectations only; no route, filter, token flow, or application port is currently confirmed in code.

## Service responsibilities

These responsibilities are inferred from the service directory names and should be confirmed as implementation begins.

| Service | Intended responsibility |
|---|---|
| `api-gateway` | Public client entry point; route requests to backend services and apply agreed cross-cutting edge policies. |
| `auth-service` | Own identity-related operations, authentication, and identity data. Authorization policy boundaries remain to be decided. |
| `catalog-service` | Manage part listings and descriptive/product information. |
| `inventory-service` | Manage stock quantities and availability; provide an immediate availability decision when required. |
| `cart-service` | Manage a customer's active cart and cart operations. |
| `order-service` | Own order records and coordinate the order lifecycle and checkout workflow. |
| `payment-service` | Own payment state and integrate with a payment provider once one is selected. |
| `notification-service` | Deliver customer notifications for relevant order/payment lifecycle events through a provider yet to be selected. |
| `discovery-server` | Provide service registration/discovery if retained in the chosen deployment model. |

## Synchronous and asynchronous communication

### Synchronous (intended)

Use request/response APIs, likely HTTP/REST, when the caller must return an immediate result to the user or must make a decision before continuing. Examples include gateway-to-service requests, retrieving product details, reading a cart, and checking current availability during checkout. Set timeouts, handle partial failure explicitly, and avoid using synchronous chains for work that can be completed later. The specific protocols, endpoints, timeout policies, and client libraries are not present yet.

### Asynchronous (intended)

Use Kafka events for decoupled follow-up work such as order lifecycle updates, payment status changes, and notification requests. Event names, schemas, topic ownership, delivery guarantees, retry policy, and consumer behavior have not yet been defined or implemented. The intended reliability approach is to use a transactional outbox for events tied to database updates, idempotent consumers, and saga-style coordination for multi-service checkout; these are design goals, not current features.

Kafka is configured in local Compose as a single-node broker/controller with a host listener on port `9092`. This is suitable only as local development infrastructure and does not provide production availability.

## Database ownership

The target design assigns each service sole write ownership of its business data. Other services should access that data through the owning service's API or published events rather than directly reading or writing another service's tables. This reduces coupling and enables independent deployment. The exact database/schema split, consistency rules, retention policies, and migration process remain to be decided.

The current `docker-compose.yml` starts one PostgreSQL 17 instance and creates one database named `autoparts_hub`; it does not configure service-specific databases or schemas. Consequently, per-service data ownership is an architectural target, not a property enforced by the current local setup. Redis 7.4 is also available locally, but no cache key ownership, persistence policy, or application usage has been defined.

## External dependencies

### Configured for local development

| Dependency | Current local configuration | Intended use / limitation |
|---|---|---|
| PostgreSQL | `postgres:17`, database `autoparts_hub`, host port `5432`, named data volume | Relational persistence. One shared local database is configured; service-level ownership is not yet represented. |
| Redis | `redis:7.4`, host port `6379`, append-only persistence and named data volume | Cache or short-lived/shared infrastructure as decided by services; application usage is not implemented. |
| Apache Kafka | `apache/kafka:4.0.0`, single node, host port `9092` | Intended asynchronous messaging. No topics or application producers/consumers are configured. |

The PostgreSQL credentials in Compose are development-only and must not be used in deployed environments. The Kafka controller listener uses port `9093` inside the configured listener setup and is not published to the host.

### Not yet selected or configured

No payment processor, email/SMS/push provider, identity provider, cloud platform, or production secrets/observability provider is identified in the current application configuration. Payment and notification services will need external providers before those integrations can be considered operational. The repository includes an `infrastructure/monitoring/` area, but no monitoring implementation was verified.

## Known implementation gaps

- No service source, application configuration, or Java build manifests are present in the service directories.
- `frontend/` is empty; no client routes or gateway endpoint are available.
- Gateway routes, authentication behavior, service discovery registration, API contracts, and service ports are undefined.
- Kafka event contracts, database ownership enforcement, migrations, and integration tests are not implemented.
- The Compose stack starts dependencies only; it does not launch AutoParts Hub application services.

