# Slice 4 — Expiry Cancellation and Shared Visibility

**Source:** [Phase 1 specification](../../phase-1-spec.md), especially Sections 4.2, 5 (FR-009–FR-010), 6, 7–8 (ST-PAY-10, ST-PAY-12–ST-PAY-14), and 9.

## Session outcome

An in-scope required-upfront order that reaches its current order-level payment deadline unpaid is automatically cancelled, reserved inventory is released, and the clear reason is visible to customer and supplier. A retry after terminal failure/cancellation, started before that deadline, resets it using the snapshotted configured duration. A provider-specific attempt deadline may be shorter.

This slice also handles supplier-initiated cancellation of an unpaid `PAYMENT_PENDING` order when the supplier cannot fulfill it. Supplier cancellation requires a reason and releases reserved inventory immediately. Customer abandonment remains pending until expiry.

## Decisions to refine

- Supplier-specific platform-admin-configured payment-window duration/default/range, whether any grace period applies, and behavior when provider events are delayed. Each permitted retry restarts the current order-level window; a provider deadline may be shorter. The order allows at most three total attempts, including the initial attempt.
- Persistent reason placement in order details/lists and whether notifications supplement it.
- Authorization and race rules for supplier cancellation against a concurrent verified payment or expiry.

## Acceptance criteria

- Expiry of the current order-level payment deadline automatically cancels the unpaid `PAYMENT_PENDING` order. A shorter provider attempt deadline can expire an attempt while the order window remains open and retries remain.
- Expiry of the current order-level deadline cancels the unpaid order. If the third attempt fails or is cancelled, the order is cancelled without another retry. If it is still in progress, it may succeed until its provider/order deadline; expiry then cancels the unpaid order.
- A clear cancellation reason is persisted and visible to both customer and supplier.
- Reprocessing expiry cannot duplicate cancellation, inventory release, or notifications.
- Existing inventory-release behavior is preserved on system cancellation.
- An authorized supplier can cancel its unpaid pending order with a required reason; cancellation and inventory release are applied once.
- Late success cannot silently leave order and payment states contradictory; recovery is explicit and auditable.
- A provider success reported after local expiry/cancellation leaves the order cancelled and stock released, and is recorded for platform-admin reconciliation without automatically reopening the order.
- Customer cancellation before capture, refunds, top-ups, and all other payment adjustments remain out of scope.

## Boundaries and dependencies

- Depends on Slice 3’s attempt states and provider expiry/callback semantics.
- Use the existing order cancellation transition or a shared domain operation so its side effects remain consistent.

## Likely touchpoints

OM expiry handling, order cancellation/reason persistence, inventory, notifications, and supplier/customer UI. Add API-gateway routing only if changed endpoints require it.
