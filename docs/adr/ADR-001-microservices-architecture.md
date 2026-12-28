# ADR-001: Adopt Microservices Architecture

## Status
Accepted

## Context
AutoParts Hub requires independent business capabilities
for catalog, inventory, ordering, payment and notifications.

## Decision
Adopt independently deployable Spring Boot services.

## Alternatives considered
- Modular monolith
- Microservices
- Distributed monolith

## Reasons
- Independent deployment
- Business capability boundaries
- Independent scaling
- Asynchronous event-driven workflows

## Consequences
Positive:
- Independent service ownership
- Fault isolation opportunities
- Technology and deployment flexibility

Negative:
- Distributed transaction complexity
- Network failures
- Eventual consistency
- Increased operational complexity

## Mitigation
- Saga orchestration
- Transactional outbox
- Centralized observability
- Automated integration testing

