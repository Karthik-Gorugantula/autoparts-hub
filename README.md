# AutoParts Hub

AutoParts Hub is a production-inspired marketplace for finding and purchasing automotive spare parts. Its intended customer journey is to browse a catalog, check availability, manage a cart, place an order, complete payment, and receive order notifications.

The repository is organized around independently deployable business services so catalog, inventory, cart, ordering, payment, and notification capabilities can evolve and scale separately. This boundary also lets the design use synchronous calls for work that needs an immediate response and events for follow-up work that can happen asynchronously. The current repository is an architectural scaffold: service source, application configuration, and frontend implementation are not present yet. The local Compose stack provides development infrastructure only.

## Technology direction

- **Backend:** Java and Spring Boot microservices (intended; application build files are not yet present).
- **Frontend:** React (intended; `frontend/` is currently empty).
- **Messaging:** Apache Kafka for planned asynchronous workflows.
- **Data and cache:** PostgreSQL and Redis.
- **Local infrastructure:** Docker Compose.

The checked-in Compose file currently pins PostgreSQL 17, Redis 7.4, and Apache Kafka 4.0.0. It defines a single local PostgreSQL database and a single-node Kafka setup; it does not yet configure per-service databases, service processes, application ports, or third-party integrations.

## Architecture diagram

> **Placeholder:** Add the verified runtime architecture here once service routes, discovery, event contracts, and data ownership have been implemented.

```text
[React client] --> [API Gateway] --> [Business services]
									  |             |
									  +--> [Kafka]  +--> [PostgreSQL / Redis]
```

This is a conceptual target, not a diagram of currently running application services. See [System Architecture](docs/architecture/system-architecture.md) for the design and the known implementation gaps.

## Repository structure

```text
.
├── docs/                 Architecture, ADRs, API, database, and sequence documentation
├── frontend/             Planned React client (currently empty)
├── infrastructure/       Infrastructure configuration areas (Docker, Kafka, monitoring, data stores)
├── load-tests/           Load-test assets
├── postman/              API request collections
├── services/             Service areas listed below
├── docker-compose.yml    Local PostgreSQL, Redis, and Kafka dependencies
└── README.md
```

The directory names indicate planned responsibilities; implementation details and API contracts should be treated as pending until service code and configuration are added.

## Services

| Service | Intended responsibility |
|---|---|
| `api-gateway` | Client entry point and routing to backend services |
| `auth-service` | Identity, authentication, and access control |
| `catalog-service` | Spare-part listings and product information |
| `inventory-service` | Stock levels and availability |
| `cart-service` | Customer shopping carts |
| `order-service` | Order lifecycle and coordination of checkout |
| `payment-service` | Payment processing integration and payment state |
| `notification-service` | Customer-facing order and payment notifications |
| `discovery-server` | Service registration and discovery for the intended distributed runtime |

These are intended service boundaries inferred from the repository layout, not claims that the services are currently implemented or running.

## Local setup

### Requirements

- Docker Desktop (or Docker Engine) with the Docker Compose plugin.
- A PowerShell terminal on Windows, or an equivalent shell for the commands below.

### Start local dependencies

From the repository root:

```powershell
docker compose up -d
docker compose ps
```

Compose exposes PostgreSQL at `localhost:5432` (`autoparts_hub`, user `aph_admin`), Redis at `localhost:6379`, and Kafka at `localhost:9092`. The Compose file contains a development-only PostgreSQL password; do not reuse it outside a local environment. Kafka's controller listener is internal to the Compose configuration and is not published to the host.

No application launch command is provided yet because service and frontend build manifests are not present. When finished, stop the local dependencies with:

```powershell
docker compose down
```

This preserves named data volumes. To also delete the local database and Redis data, use `docker compose down -v` (destructive).

## Project roadmap

1. Define service API contracts, ownership boundaries, and the initial end-to-end customer flow.
2. Add buildable Spring Boot service skeletons and configure gateway routing, authentication, and service discovery.
3. Implement catalog, inventory, cart, and checkout behavior with explicit data ownership.
4. Add Kafka event contracts and reliable event publication/consumption for order, payment, and notification workflows.
5. Add the React customer experience and connect it through the gateway.
6. Add automated integration tests, observability, load tests, and deployment configuration.
