# AI Context

## Repository Purpose

This repository is the AI-assisted SDLC knowledge base for the B2B Street Platform.

It serves as the primary source of truth for product vision, architecture, engineering standards, AI agent specifications and software delivery workflows.

---

## Current Development Stage

Platform Foundation

The platform is under active development and architecture is expected to evolve continuously.

---

## Current Objective

Establish an AI-driven software delivery process capable of producing production-ready engineering artifacts.

Order Management (OM) is containerized and deployed to production. Focus now is on:
1. Standardizing deployment approach across all services
2. Extending containerization pattern to remaining services
3. Advancing domain capabilities (catalog, inventory, pricing)

---

## Current Priorities

1. ✅ Containerize Order Management (COMPLETE)
2. ✅ Deploy Order Management to AWS EC2 (COMPLETE)
3. → Migrate API Gateway to Docker containerization (IN PROGRESS)
4. → Configure UI services for static deployment
5. → Replace Lucene with Qdrant for semantic search
6. → Build AI-powered product search
7. → Develop remaining B2B platform capabilities

---

## Engineering Principles

* AI-first software delivery
* Living documentation
* Incremental architecture
* Domain-driven design
* Externalized configuration
* Production-ready engineering
* Simplicity over unnecessary complexity

---

## Constraints

* Single developer project
* Java 21
* Spring Boot 3.5
* Gradle
* MySQL
* AWS Cloud
* Docker-first deployment

---

## AI Working Rules

When assisting development:

* Prefer modifying existing documents over creating new ones.
* Keep architecture and documentation synchronized with implementation.
* Avoid duplicating information.
* Produce production-quality engineering artifacts.
* Explain architectural trade-offs before implementation.
* Keep solutions simple unless complexity is justified.
