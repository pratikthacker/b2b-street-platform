# Repositories

## Overview

The platform consists of multiple independent repositories.

Each repository owns a specific responsibility while sharing common engineering standards defined in this repository.

---

## UI Landing

Purpose

Marketing website and landing pages.

Technology

* React (planned/current)

Status

Under development.

---

## UI Client

Purpose

Primary user-facing B2B web application.

Technology

* React (planned/current)

Status

Under development.

---

## API Gateway

Purpose

Single entry point for frontend applications.

Responsibilities

* Authentication
* Request routing
* API aggregation
* Cross-cutting concerns

Status

Under development.

---

## Order Management (OM)

Purpose

Core backend service responsible for order management and currently acting as the primary backend service.

Technology

* Java 21
* Spring Boot 3.5
* Gradle
* MySQL
* Liquibase
* Lucene
* Ehcache
* OpenFeign

Runtime

* Port: 8082
* Context Path: /om

External Dependencies

* MySQL
* AWS S3
* Google reCAPTCHA
* IRP APIs

Current State

Runs locally.

Containerization is the current engineering objective.

---

## Future Repositories

* Inventory
* Catalog
* Pricing
* Payments
* Notifications
* AI Services
