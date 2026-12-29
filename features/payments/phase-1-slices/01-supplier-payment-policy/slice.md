# Slice 1 — Supplier Payment Policy Management

**Source:** [Phase 1 specification](../../phase-1-spec.md), especially Sections 2, 4.1, 5 (FR-001, FR-002, FR-005, FR-007, FR-010), and 7–8 (ST-PAY-01, ST-PAY-02, ST-PAY-15).

**Superseding decision:** The previously implemented supplier-wide gateway fee responsibility setting is no longer part of the target product behavior. Gateway-charge allocation is controlled by provider account configuration. B2B Street must not expose a fee-bearer setting or calculate gateway fees. Slice 3 must remove/deprecate the merged supplier-facing setting and its checkout contract references; only add an adapter-level input if the provider API explicitly requires it.

## Status

Product behavior, coding design, and source implementation are complete. The local OM OpenAPI snapshot is refreshed. The browser pass verified the gateway-not-configured state, customer filter, customer policy tab, and mobile layout; the ready-gateway editing path remains unavailable until an admin-managed gateway capability is configured. No backend Gradle build was run, per the user's instruction to skip it.

## Outcome

When the supplier's B2B Street admin-configured gateway is ready, supplier owners can set broad default terms, create reusable named payment policies, and assign one policy directly to selected customers. Suppliers can find and filter customers by policy and see policy customer counts. Customer checkout uses an internal effective-policy result without exposing supplier configuration details.

## Accepted decisions

- Call the reusable term record a **payment policy**, stored in `payment_policy`. It is not a group and does not imply group membership.
- A policy can be assigned directly to one or more customers. Each supplier-customer relationship has at most one direct policy assignment; assigning another replaces the previous one.
- Suppliers set a separate broad default for customers without a direct policy assignment. A direct assignment takes precedence over the supplier default.
- Phase 1 policy terms are `PAY_LATER` and `REQUIRED_UPFRONT`. Required upfront percentage is a whole number from 1 through 100 and defaults to 100. Lower values are minimum booking payments; 100 means full order value.
- Gateway readiness is checked first. While B2B Street has not configured and enabled usable gateway information for the supplier, payment configuration is unavailable and checkout uses today's direct `PAY_LATER` order flow. Saved policies and defaults remain dormant.
- When the gateway is ready, resolution is direct customer policy, explicit supplier default, then implicit system default `REQUIRED_UPFRONT` at 100%. No per-customer setup is needed to make full prepayment the supplier's default.
- Supplier can explicitly set the broad default to `PAY_LATER` or `REQUIRED_UPFRONT` at a percentage. Named payment policies are for customer-specific exceptions such as pay later or a partial booking payment.
- The supplier UI has one Payment Policies configuration screen, not a separate group-management tab. Customer assignment happens in the existing customer menu/detail. Policy counts link to a filtered customer list; the customer list also has a policy filter.
- Supplier-facing policy APIs may return configuration, assignment source, readiness, and counts. Customer-facing checkout APIs return only the action and amount needed to complete checkout; they do not reveal gateway readiness, policy identifiers/names, whether terms are default or directly assigned, or other supplier settings.
- Gateway readiness comes from B2B Street system-admin-managed gateway configuration. Do not add a supplier-editable gateway-enabled flag to `CompanySettings`.
- Gateway-charge allocation is provider-account-managed. No supplier policy setting or B2B Street fee calculation is part of the target behavior.
- Optional customer-elected online payment is deferred to a future phase and must be a distinct policy term.

## Acceptance criteria

- When the gateway is not ready, supplier policy edits/assignments are unavailable and checkout uses `PAY_LATER`, even if saved policy settings exist.
- When the gateway is ready and no broad default or direct customer policy exists, the effective policy is `REQUIRED_UPFRONT` at 100% for every customer.
- Supplier can explicitly configure the broad default without creating a policy or assigning customers. Clearing the explicit default restores the system default.
- A direct customer policy takes precedence over the broad supplier default. Clearing it makes that customer inherit the broad supplier default or system default.
- Supplier owners can create, read, update, deactivate, and assign payment policies within their own supplier company.
- Policy names are unique per supplier. `PAY_LATER` has no percentage; `REQUIRED_UPFRONT` defaults an omitted percentage to 100 and accepts 1–100.
- A policy cannot be deactivated while any customer is directly assigned to it.
- Supplier can see each policy's directly assigned customer count and navigate to a customer list filtered by that policy. The list also identifies customers with no direct policy; those customers inherit the supplier default only while the gateway is ready.
- Supplier A cannot read or modify Supplier B's policies, settings, or customers, even when IDs are known.
- Customer checkout responses expose only checkout action/amount, not supplier gateway status or policy source/details.
- New supplier-facing API DTOs use Java records and explicit mappers; no new `@JsonView` is introduced.
- Gateway charge allocation is not selected by supplier policy. Provider-hosted checkout/account configuration determines it; a required fee-bearer API field is adapter-only.
- Policy edits affect future checkout resolution only. Slice 2 owns immutable order snapshots.
- Focused implementation tests cover readiness-first resolution, direct assignment replacement, supplier-default precedence, policy counts/filtering, deactivation safety, and company-scope authorization.

## Boundaries and dependencies

- Slice 1 owns supplier policy configuration, customer assignment, policy counts/filtering, and deterministic effective-policy resolution.
- Slice 2 owns customer-facing checkout behavior and the order snapshot. It must not expose supplier policy configuration or its source.
- Slice 1 does not add optional payment, provider calls, order lifecycle changes, or payment-attempt records.
- The gateway readiness and fee-capability query must be a provider-neutral safe interface. Easebuzz-specific capability implementation is delivered with the provider flow.
- API gateway changes are required for supplier policy routes because unmatched routes currently fall through to the admin role. Keep it a coarse supplier-role guard; OM `PermissionService` remains the company-scoped authorization boundary.
- Any OM API contract change requires refreshing `b2b-street-client-ui/docs/api/om-v3-api-docs.json` from the running local OM OpenAPI endpoint as required by the workspace rules.

## Implementation notes

Read [implementation design](implementation-design.md) before changing this slice. It records persistence, supplier and customer API boundaries, filtering/count queries, UI behavior, authorization, migration, and verification details. Current source implementation and environment-dependent verification status are tracked there.

## Repositories and likely touchpoints

- `easylyf-om`: payment-policy domain package, entities, repositories, service, controller, permission enum, Liquibase migration, and focused tests.
- `easylyf-gateway`: supplier-role coarse route guard for payment-policy endpoints.
- `b2b-street-client-ui`: one payment-policy configuration screen, customer-menu assignment, customer policy filter, API types/hooks, and localization.
- `b2b-street-client-ui/docs/api/om-v3-api-docs.json`: refresh after the local OM API contract is changed.
