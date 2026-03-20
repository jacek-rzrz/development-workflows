---
name: domain-driven-design
description: >-
  Use when designing or implementing features that involve domain models, services, repositories,
  or when reviewing layer boundaries and import rules.
---

# Domain Driven Design

Use the TDD skill for all domain logic implementation.

## Core Concepts

- **Ubiquitous Language:** Name classes, methods, and variables using the domain language. If the business says "order", don't call it "transaction". If the name feels wrong, the model is wrong.
- **Aggregate:** A cluster of domain objects treated as a single unit for data changes. One entity is the aggregate root — all external access goes through it.
- **Value Object:** An immutable object defined by its attributes, not an identity. Two value objects with the same attributes are equal. Examples: Money, DateRange, Address.
- **Entity:** An object with a unique identity that persists across state changes. Two entities with the same attributes but different IDs are different.
- **Repository Interface:** Defines how aggregates are retrieved and persisted. Declared in the domain layer, implemented in infrastructure.
- **Domain Event:** Something that happened in the domain that other parts of the system care about. Expressed in past tense using ubiquitous language (e.g., `OrderPlaced`, `PaymentReceived`).
- **Bounded Context:** A boundary within which a particular domain model applies. The same real-world concept may have different representations in different contexts.

## Layers

- **Domain Layer:** Pure language constructs. Types and interfaces only. ZERO dependencies on other layers. Logic must be 100% unit-tested here.
- **Infrastructure Layer:** Implements domain interfaces. Handles databases, HTTP clients, and third-party integrations.
- **Presentation Layer:** The API entry point. Responsible for request parsing and calling domain/application services.
- **Application Layer:** Orchestrates use cases by coordinating domain objects and infrastructure. Contains DI wiring. No business logic — that belongs in domain.

## Procedure: Adding a New Domain Concept

1. Define the entity/value object in the domain layer (e.g., `domain/model/`)
2. Define the repository interface in the domain layer (e.g., `domain/storage/`)
3. Write failing unit tests for the domain logic (use TDD skill)
4. Implement domain logic to pass tests
5. Verify zero-import rule: search domain layer for imports from infrastructure or presentation — there should be none
6. Implement the infrastructure adapter
7. Wire up in the application layer (DI, use-case orchestration)
8. Expose through the presentation layer

## Procedure: Adding a New Feature to Existing Domain

1. Start from the domain layer — write failing tests for the new behavior (use TDD skill)
2. Implement minimal domain logic to pass
3. Extend infrastructure if new external dependencies are needed
4. Update application layer orchestration if needed
5. Update presentation layer last

## Gotchas

- Do NOT import infrastructure or presentation from domain — zero dependency rule.
- Do NOT put business logic in handlers, controllers, or infrastructure — it belongs in domain.
- Do NOT skip domain tests — "it's just a simple CRUD" is not an excuse.
- Repository interfaces live in domain, implementations live in infrastructure.
- Domain types must not embed infrastructure types (e.g., no ORM base classes, no framework annotations that leak infrastructure into the model).
- Application layer orchestrates but does not contain business rules. If you're writing an `if` that encodes a business decision, it belongs in domain.

## Validation

After any change touching the domain layer:

1. **Layer violation check:** Search the domain layer source for imports from infrastructure or presentation packages. Expected: no matches. Any match is a layer violation — fix before proceeding.
2. **Domain tests:** Run the project's test suite scoped to the domain layer. Expected: PASS. All domain tests green.
