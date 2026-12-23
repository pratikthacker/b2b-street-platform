# Multi Tenancy Architecture

**Status:** Accepted

**Last Updated:** July 2026

---

# Background

B2B Street started as an order management platform focused on helping individual wholesalers digitize their sales process.

As the platform evolves, it should support two business models without maintaining separate codebases.

1. Dedicated supplier storefronts with supplier specific branding.
2. A shared B2B Street marketplace where multiple suppliers participate.

The architecture should allow suppliers to start with their own branded experience and later join the marketplace without major data migration or application redesign.

---

# Design Goals

The multi tenancy architecture should satisfy the following goals.

- Single codebase for all deployments.
- Support supplier specific branding.
- Support dedicated supplier domains.
- Support the common B2B Street marketplace.
- Avoid duplication of business data.
- Allow gradual migration from private storefront to marketplace.
- Keep implementation simple and maintainable.
- Preserve future flexibility.

---

# Core Principles

## Tenant is the branding and visibility boundary

A Tenant represents a branded business experience.

Examples include:

- B2B Street Marketplace
- ABC Foods
- XYZ Traders

A Tenant owns application level concerns such as:

- Domain name
- Branding
- Theme
- Logo
- Landing pages
- Mobile application branding

A Tenant does not own products, inventory or orders.

---

## Company is the business boundary

A Company represents an actual business.

A Company owns business data including:

- Products
- Inventory
- Orders
- Pricing
- Schemes
- Discounts
- Customers

A Company should never be duplicated simply because it participates in multiple Tenants.

---

## User is globally unique

A user represents a person.

Identity is global across the platform.

Authentication is based on OTP.

A User should never belong to a single Tenant.

Instead, the active Tenant is determined from the current request.

This keeps user identity independent from branding.

---

# Tenant Company Relationship

A Company may participate in one or more Tenants.

Instead of storing Tenant directly on Company, the platform uses a relationship table.

```
Tenant
    │
    │
TenantCompany
    │
    │
Company
```

Initially a supplier may participate only in its own Tenant.

Example

```
ABC Foods Tenant

↓

ABC Foods Company
```

Later, if the supplier joins the marketplace, only one additional relationship is required.

```
ABC Foods Tenant

↓

ABC Foods Company


B2B Street Tenant

↓

ABC Foods Company
```

No products, orders, inventory or customers are duplicated.

---

# Marketplace Participation

Marketplace participation is a business decision.

There are two modes.

## Private Supplier

The supplier receives:

- Dedicated branding
- Dedicated domain
- Dedicated customer experience

The supplier does not participate in the marketplace.

---

## Marketplace Supplier

The supplier becomes part of the B2B Street marketplace.

The supplier's catalog becomes discoverable through the marketplace.

Marketplace participation is represented by adding the supplier to the B2B Street Tenant.

No additional migration should be required.

---

# Long Term Business Strategy

Dedicated storefronts are intended as an onboarding strategy.

Suppliers who prefer complete independence may continue operating independently.

Suppliers who wish to participate in the marketplace can gradually transition by joining the B2B Street Tenant.

The long term objective is to build a commerce network while preserving supplier branding.

---

# Responsibilities

## Tenant

Responsible for:

- Branding
- Theme
- Domain
- Application identity
- Visibility boundary

Not responsible for:

- Products
- Orders
- Inventory
- Pricing

---

## Company

Responsible for:

- Catalog
- Inventory
- Orders
- Pricing
- Customers
- Business rules

Not responsible for:

- Branding
- Domain
- Themes

---

## User

Responsible for:

- Identity
- Authentication

Not responsible for:

- Branding
- Marketplace participation

---

# Future Evolution

This document intentionally focuses only on the architectural foundation.

The following topics are outside the scope of this document and will be documented separately.

- Authentication flow
- JWT tenant resolution
- Nginx domain mapping
- Theme customization
- Company settings
- Marketplace discovery
- Authorization model
- API implementation

These implementation details should follow the principles defined in this document.

---

# Design Decisions

| Decision | Reason |
|----------|--------|
| Tenant represents branding instead of business data | Keeps branding independent from business logic |
| Company owns all business data | Prevents duplication |
| User is globally unique | Supports OTP based identity |
| Company may participate in multiple Tenants | Enables future marketplace onboarding |
| Marketplace participation is represented through TenantCompany | Simple migration path |
| Dedicated storefront and marketplace share the same codebase | Reduces maintenance cost |

---

# Summary

The platform separates branding from business data.

Tenant represents the branded application experience.

Company represents the business.

User represents a global identity.

A Company may participate in multiple Tenants without duplicating business data.

This architecture allows suppliers to begin with dedicated branded storefronts and later join the B2B Street marketplace with minimal technical changes while preserving a single codebase.