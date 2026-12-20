# Coding Standards

## Objective

Maintain consistency, clarity, and safety across services and AI-generated code.

---

## Backend (`easylyf-om`, `easylyf-gateway`)

- **Language & Framework**: Java 21, Spring Boot 3.5.x, Gradle.
- **Package Structure**: Feature/domain-oriented packages (e.g., `com.easylyf.om.pricelist`, `com.easylyf.om.order`, `com.easylyf.om.company`).
- **Naming**: `PascalCase` classes, `camelCase` methods/variables, `UPPER_SNAKE_CASE` constants.
- **Persistence**:
  - **MySQL** with Liquibase migrations (`hibernate.ddl-auto: validate`).
  - `spring.jpa.open-in-view: false`; avoid unnecessary eager loading (`default_batch_fetch_size: 20`).
  - Keep migration SQL column types/lengths strictly aligned with JPA entities.
  - Sort nullable priority columns with `NULL`s last (`CASE WHEN p.priority IS NULL THEN 1 ELSE 0 END ASC, p.priority ASC, p.id ASC`).
- **DTOs & Serialization**: See [`api-standards.md`](./api-standards.md) (prefer Java `record` DTOs + explicit mappers; do not introduce new `@JsonView` usages).
- **Logging**: Structured logging; never log secrets, tokens, or sensitive credentials.

## Frontend (`b2b-street-client-ui`)

- Follow repository-local rules in `b2b-street-client-ui/AGENTS.md` (SolidJS 2.0 RC conventions, formatting, imports, i18n keys).
- Keep UI coding standards and component patterns aligned with the UI developer's conventions during conflict resolution.

## AI-Generated Code Rules

- Compile/typecheck cleanly before finishing.
- Follow existing package/module structure and naming conventions.
- Prefer minimal, targeted edits; do not introduce unnecessary frameworks or dependencies.
- Keep pricing, order, and authorization logic easy to trace and troubleshoot.
- Include unit/slice tests for new business rules or authorization boundaries.
