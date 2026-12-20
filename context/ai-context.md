# AI Context

## Repository Purpose

This repository is the spec-driven development and SDLC knowledge base for the B2B Street Platform.

It serves as the primary source of truth for product vision, verified architecture, domain invariants, engineering standards, AI agent specifications, and delivery workflows.

---

## Current Development Stage

Early-stage platform operating on a **single production server** (no separate dev/QA environment).

Architecture evolves incrementally while preserving simplicity, low infrastructure cost, and clean domain boundaries.

---

## Core Architectural Facts

- Dedicated supplier storefronts and the future B2B Street marketplace share a **single codebase**.
- **Tenant** is the branding/visibility boundary; **Company** is the business data boundary; **User** is globally unique (see [`architecture/decisions/multi-tenancy.md`](../architecture/decisions/multi-tenancy.md)).
- `easylyf-om` is the core backend service (containerized with Docker + GHCR + Docker Compose).
- `easylyf-gateway` is the reactive WebFlux entry point (currently JAR-based deployment; Docker migration planned).
- `b2b-street-client-ui` uses SolidJS 2.0 RC (static/SSR build via Vite + pnpm).
- `b2b-street-landing-ui` uses React 19 (static build via Vite).

---

## Engineering Principles

- Spec-driven, AI-assisted software delivery
- Living, verified documentation (accuracy over volume)
- Incremental architecture & simplicity over unnecessary complexity
- Domain-driven design
- Externalized configuration (no secrets in Git)
- Production-ready, cost-aware engineering

---

## Constraints

- Small team / founder-led backend with dedicated UI developer
- Single production AWS EC2 environment (cost-sensitive)
- Java 21, Spring Boot 3.5, Gradle, MySQL, Liquibase
- AWS Cloud (EC2, S3, CloudFront)

---

## AI Working Rules

- Inspect target source code before proposing changes or documenting behavior.
- Prefer updating existing documents over creating new ones.
- Record durable standards and invariants only — never one-time bug fixes or task logs.
- Explain architectural trade-offs before implementation.
- Keep solutions simple unless complexity is justified.
