# Coding Standards

## Objective

Ensure consistency across all services and AI-generated code.

---

## Language

Java 21

---

## Framework

Spring Boot

---

## Design Principles

- SOLID
- Clean Code
- Domain Driven Design
- Separation of Concerns

---

## Package Structure

Prefer feature/domain-oriented organization over technical-layer organization.

Example:

com.company.inventory

    domain

    application

    infrastructure

    api

---

## APIs

- REST First
- OpenAPI Documentation
- Consistent Error Responses

---

## Persistence

- PostgreSQL
- JPA/Hibernate

Guidelines:

- Explicit column definitions
- Avoid unnecessary eager loading
- Use optimistic locking where appropriate

---

## Logging

- Structured logging
- No sensitive data in logs

---

## Testing

Minimum expectations:

- Unit Tests
- Integration Tests

Prefer:

- Testcontainers
- JUnit 5

---

## Naming

Classes:
PascalCase

Methods:
camelCase

Variables:
camelCase

Constants:
UPPER_SNAKE_CASE

---

## AI Generated Code Rules

Generated code must:

- Compile successfully
- Follow package structure
- Follow naming conventions
- Include tests where applicable
- Avoid introducing unnecessary frameworks

---

## Status

Living standard.

Refine continuously as the platform evolves.