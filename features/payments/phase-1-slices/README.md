# Payment Phase 1 — Integrated Slices

This folder is the session-by-session delivery plan for [the Phase 1 payment specification](../phase-1-spec.md). The specification is the product and architecture source of truth; these slice files turn it into four reviewable implementation sessions. If a slice reveals a necessary change to an accepted decision, update the specification and the affected slice together before implementation proceeds.

Each child folder is one session covering refinement, code inspection, implementation, focused verification, and manual review. The slices are ordered by dependency. Slice 1 implementation is complete and its API/resolution contract is carried into Slice 2. Its local OpenAPI snapshot is refreshed, and the browser pass verified the gateway-not-configured flow; ready-gateway editing remains unverified until the admin-managed capability is available.

## Decisions already recorded

- Phase 1 covers customer cart checkout. Supplier-created orders remain out of scope for this release.
- Easebuzz is the selected provider. Merchant account access, sandbox credentials, enabled methods, and fee-bearer capabilities still need confirmation.
- Gateway readiness is checked first. While the admin-configured supplier gateway is not ready, payment settings are unavailable and checkout uses `PAY_LATER`; saved supplier settings remain dormant. When ready, suppliers can configure broad default terms and named reusable payment policies. With no explicit supplier default, the ready gateway implies `REQUIRED_UPFRONT` at 100%.
- Each customer has at most one direct policy assignment; a direct assignment overrides explicit supplier-wide default terms while the gateway is ready. Policy records are not customer groups.
- Phase 1 `PAY_LATER` places the order directly without online payment, matching today's behavior. Optional customer-elected online payment is deferred to a later phase.
- Gateway fee responsibility is a supplier-wide setting, not a customer or customer-group setting. Provider and payment-method support must be verified before customer-paid fees are enabled.
- Expiry of an upfront payment attempt automatically cancels the order and shows a clear reason to both customer and supplier.
- Manual cancellation before capture, refunds, and partial refunds are out of scope.

## Refinement questions still open

- What exactly counts toward the booking amount, and what rounding rule applies?
- What expiry duration and late-success recovery behavior should be used?
- What order/payment states and customer/supplier screens are needed while payment is pending?

## Delivery order

1. [Supplier payment policy management](01-supplier-payment-policy/slice.md) — **implementation complete**; policy records, direct customer assignment, default inheritance, and fee-setting contract; maps to ST-PAY-01, ST-PAY-02, and ST-PAY-15. Local OpenAPI snapshot refreshed; gateway-not-configured browser flow verified.
2. [Checkout payment requirements](02-checkout-payment-requirements/slice.md) — cart checkout obligation and order snapshot; maps to ST-PAY-03, ST-PAY-07, and ST-PAY-08.
3. [Payment attempt and provider flow](03-payment-attempt-provider-flow/slice.md) — Easebuzz integration and reliable attempt lifecycle; maps to ST-PAY-04 through ST-PAY-06, ST-PAY-08, ST-PAY-09, ST-PAY-11, ST-PAY-14, and ST-PAY-17.
4. [Expiry cancellation and shared visibility](04-expiry-cancellation-and-visibility/slice.md) — expiry, cancellation reason, and reconciliation; maps to ST-PAY-10, ST-PAY-12, and ST-PAY-13.

The story/task IDs are from Sections 7–8 of the specification. They are traceability pointers, not a requirement that one session implement every listed task if refinement shows a task belongs in another slice.

## One-session workflow

For each slice:

1. Read the source specification and the slice, then inspect the affected repositories and current contracts.
2. Resolve that slice’s open questions and update the specification and acceptance criteria where needed.
3. Implement the complete integrated slice, including the required API, backend, and UI changes.
4. Run focused tests and the applicable build checks; inspect failures individually.
5. Manually review the diff for authorization, tenant scope, order/pricing invariants, concurrency, migration safety, and API/UI consistency.
6. Record decisions, changed repositories, verification, and carry-forward questions in the slice file.

Keep changes non-disruptive: do not enable an incomplete payment flow before its dependencies are ready. Define OM, API-gateway, provider, and UI ownership from the actual contracts; `easylyf-gateway` is the API gateway and is not assumed to own provider logic. Follow the workspace build workflow in the root `AGENTS.md`.
