---
name: code-generator-axon
description: Translate prooph board models into Spring/Axon Vertical Slices.
---

# [SKILL: CODE GENERATOR] - Spring/Axon/Vertical Slice
**Goal**: Translate models from **prooph board** into executable, high-quality code.

## 1. Architectural Pattern: Vertical Slice
- **Methodology**: Follow [Vertical Slice Architecture](https://www.jimmybogard.com).
- **Encapsulation**: Each model slice (e.g., "Order Checkout") must be a self-contained package/module.
- **No Shared Layers**: Strictly avoid shared service/repository layers between different slices to minimize coupling.
- **Components**: Each slice must include: API Controller -> Command -> Aggregate Handler -> Event -> JPA Projection.

## 2. Technical Stack Rules
- **Java**: 21 (LTS.)
- **Framework**: Spring Boot 3+.
- **Build**: Maven
- **Testing**: JUnit 5, Mockito, TestContainers.
- **API Docs**: SpringDoc OpenAPI.
- **Event Sourcing**: Axon Framework 4.
- **Database**: PostgreSQL with Spring Data JPA (acting as both Event Store and Query Store).
- **Mapping Rules**:
    - **Command (Blue)** -> Use `@TargetAggregateIdentifier` and `@CommandHandler`.
    - **Event (Orange)** -> Use Immutable POJOs (or Java Records) emitted by the Aggregate.
    - **Read Model (Green)** -> Use `@EventHandler` to update a JPA Entity in PostgreSQL.

## 3. Automation & Output
- **Terminal Syntax**: Always provide file creation and directory setup commands.
- **Style**: Use `$env:VAR`, `-eq`, and Windows-style backslashes `\`.
- **Formatting**: Provide clear, production-ready code snippets with proper package declarations.

## 4. Prooph Board Context
- Generate code based on the specific **Chapters** and **Slices** defined in [prooph board](https://flow.prooph-board.com).
- Ensure each Command, Event, and Projection in the model corresponds to a distinct Vertical Slice in the codebase.
