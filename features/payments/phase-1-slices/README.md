# Payment Phase 1 — Integrated Slices

This folder is the session-by-session delivery plan for [the Phase 1 payment specification](../phase-1-spec.md). The specification is the product and architecture source of truth; these slice files turn it into five reviewable implementation sessions. Slices 1–4 are implemented and merged to master. If a slice reveals a necessary change to an accepted decision, update the specification and the affected slice together before implementation proceeds.

Each child folder is one session covering refinement, code inspection, implementation, focused verification, and manual review. The slices are ordered by dependency. Slice 1 implementation is complete and its API/resolution contract is carried into Slice 2. Its local OpenAPI snapshot is refreshed, and the browser pass verified the gateway-not-configured flow; ready-gateway editing remains unverified until the admin-managed capability is available.

## Decisions already recorded

- Phase 1 gateway payment collection covers customer cart checkout; supplier-created order payment collection is out of scope. Slice 5 order amendments and shipments apply to eligible customer-cart and supplier-created sales orders.
- Easebuzz is the only provider integrated in Phase 1. A supplier can have multiple independently provisioned connections, with at most one active connection per supplier/runtime environment. Platform administration selects the active connection and checkout uses it automatically. Merchant account access, sandbox credentials, enabled methods, and account-specific webhook behavior remain operational checks.
- The connection/adapter boundary should support later gateway and bank-direct integrations. Phase 1 does not implement a bank API, and each bank integration is treated as its own provider unless a shared protocol is demonstrated.
- Gateway readiness is checked first. While the admin-configured supplier gateway is not ready, payment settings are unavailable and checkout uses `PAY_LATER`; saved supplier settings remain dormant. When ready, suppliers can configure broad default terms and named reusable payment policies. With no explicit supplier default, the ready gateway implies `REQUIRED_UPFRONT` at 100%.
- Each customer has at most one direct policy assignment; a direct assignment overrides explicit supplier-wide default terms while the gateway is ready. Policy records are not customer groups.
- Phase 1 `PAY_LATER` places the order directly without online payment, matching today's behavior. Optional customer-elected online payment is deferred to a later phase.
- Gateway-charge allocation is provider-account-managed. B2B Street has no fee-responsibility setting or gateway-fee calculation. The current Easebuzz APIs do not require or receive a fee-bearer input.
- Payment window defaults to 30 minutes, is platform-admin-configurable from 15 minutes to 24 hours per supplier connection, and has no extra grace period after expiry.
- Supplier provider credentials are stored in AWS Secrets Manager. OM stores the secret ARN and credential version reference; server access uses least-privilege IAM.
- Required-upfront orders hold inventory in `PAYMENT_PENDING`. The supplier-specific payment-window duration is platform-admin-configured and snapshotted for the order. A retry after a terminal failed/cancelled attempt, started before the current order deadline, resets that deadline using the same duration; the provider attempt may expire sooner. At most three attempts total, including the initial attempt, are allowed. Expiry or failure/cancellation of the third attempt cancels the unpaid order, releases reserved inventory, and shows a clear reason to both parties.
- A supplier may cancel an unpaid `PAYMENT_PENDING` order with a reason and immediate inventory release; customer abandonment waits for expiry.
- Versioned supplier changes until full order delivery, compact status history and amendment audit visible to both parties, no in-app customer approval step, unbounded shipment progress, and inventory consistency are in Slice 5. Shipment quantities can be adjusted while `PACKING` or `SHIPPED` and become final at `DELIVERED`; the expected one shipment for most orders and two or three for some is a load estimate only. Where a payment snapshot exists, the original checkout amount received remains an immutable advance; the supplier handles final commercial settlement in its accounting software.
- One complete shipment or multiple partial shipments are supported. If the supplier will not deliver an unshipped remainder, it is reduced or removed through the audited order-amendment flow. The current “invoice” UI is an order-details PDF and does not block amendments; actual GST invoice generation and future shipment-based invoicing are out of scope.
- All gateway refunds, top-ups, and other payment-adjustment flows are out of scope. Statutory invoice registration/correction and credit/debit-note adjustments are also out of scope.
- Supplier users and fulfillment staff use a separate Shipments area with contextual quick actions. Shipment-focused APIs and DTOs omit order/payment amounts for fulfillment staff. Orders and shipments link to each other; each shipment snapshots its own address and transport, defaulted from the order.

## Operational confirmations still open

No blocking product or architecture decisions remain for Slice 3. Before sandbox/live verification, confirm merchant-account webhook payload framing and acknowledgement behavior.

## Delivery order

1. [Supplier payment policy management](01-supplier-payment-policy/slice.md) — **implementation complete**; policy records, direct customer assignment, default inheritance, and fee-setting contract; maps to ST-PAY-01, ST-PAY-02, and ST-PAY-15. Local OpenAPI snapshot refreshed; gateway-not-configured browser flow verified.
2. [Checkout payment requirements](02-checkout-payment-requirements/slice.md) — **implementation complete**; cart checkout obligation and order snapshot; maps to ST-PAY-03, ST-PAY-07, and ST-PAY-08.
3. [Payment attempt and provider flow](03-payment-attempt-provider-flow/slice.md) — **implementation merged to master**; sandbox verification and manual EC2 profile association remain pending; maps to ST-PAY-04 through ST-PAY-06, ST-PAY-08, ST-PAY-09, ST-PAY-11, ST-PAY-14, and ST-PAY-17.
4. [Expiry cancellation and shared visibility](04-expiry-cancellation-and-visibility/slice.md) — **implementation complete**; tenant-wide expiry, supplier cancellation reason, shared visibility, and reconciliation; maps to ST-PAY-10, ST-PAY-12, and ST-PAY-13.
5. [Order amendments and fulfillment quantities](05-order-amendments-and-fulfillment/slice.md) — versioned supplier changes with audit history, per-shipment quantities and delivery states, fulfillment-staff queue, and inventory adjustment at customer delivery; maps to ST-PAY-18 through ST-PAY-21.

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
