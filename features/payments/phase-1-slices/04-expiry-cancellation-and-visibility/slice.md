# Slice 4 — Expiry, Cancellation, and Shared Visibility

**Status:** Implementation complete. OM `compileJava`, UI typecheck, targeted Oxlint/Prettier, and UI build pass. The API snapshot was refreshed and validated from local OM. No test task was run.

**Source:** [Phase 1 specification](../../phase-1-spec.md), Sections 4.2, 5 (FR-009–FR-010), 6–8 (ST-PAY-10, ST-PAY-12–ST-PAY-14), and 9.

## Goal

Complete the lifecycle of an unpaid required-upfront cart order after Slice 3 creates payment attempts: expire the order on its current order-level deadline, let the supplier cancel it when unable to fulfill, release reserved inventory exactly once, and show both parties why it was cancelled. Keep cancellation and late-capture outcomes durable and safe under callback, scheduler, and supplier-action races.

Slice 3 owns creating attempts and verifying provider results. Slice 4 owns local order expiry, supplier cancellation, payment-obligation expiry/cancellation, and read visibility for cancellation/reconciliation facts. It must use the existing order cancellation side effects rather than introduce a second inventory path.

## Accepted behavior

- The order payment window defaults to 30 minutes, is configured per supplier connection by a platform administrator from 15 minutes through 24 hours, and has no grace period. Checkout snapshots the selected duration on the order payment record.
- Initial checkout starts the order deadline. A permitted retry starts a new deadline using the same snapshotted duration. The attempt stores that deadline and may also store a shorter provider deadline.
- A terminal failed/cancelled attempt can be retried only before the current order deadline and while fewer than three total attempts exist. Failure or cancellation of attempt three cancels the unpaid order immediately. Attempt three may still succeed while active, up to the applicable deadline.
- Reaching the current order deadline while still unpaid cancels the order, regardless of provider attempt status, and releases reserved inventory. A late provider success does not reopen it or reserve stock again; retain the capture as `LATE_SUCCESS_REVIEW` for platform-admin reconciliation.
- Supplier cancellation is allowed only while the order is `PAYMENT_PENDING` and the payment obligation is awaiting payment. It requires a reason, cancels the obligation, and releases stock immediately. Customer abandonment is handled by expiry; customer cancellation of a pending order is out of scope.
- Expiry, supplier cancellation, verified payment success, and late success must serialize against one another. Exactly one of payment success or cancellation wins the order transition. A callback received after cancellation is recorded as late success and cannot change the order from `CANCELLED`.
- Cancellation reason is part of durable order detail visible to supplier and customer. The existing status-change notification may supplement that order visibility; notifications must not be the only place the reason is stored.
- Use one shared expiry scheduler in the OM process for all tenants. It discovers only tenants with due obligations, then processes each tenant inside the existing tenant context. Do not create one scheduled worker per tenant.
- Avoid scheduled work when there are no due payment obligations by making the cross-tenant discovery query return only tenant IDs with expired pending obligations. Do not gate expiry on current gateway configuration: a gateway may be disabled after an order became payment-pending, and that order must still expire.

## Accepted cancellation reason contract

Supplier cancellation requires free text from 10 through 500 characters after trimming whitespace. Persist the supplier's explanation for customer and supplier order-detail visibility. Store a separate machine-readable reason code so reporting and system transitions do not depend on message text: `SUPPLIER_UNABLE_TO_FULFILL`, `PAYMENT_WINDOW_EXPIRED`, or `PAYMENT_ATTEMPTS_EXHAUSTED`. System cancellation uses its reason code and a localized/display message; supplier free text applies only to supplier cancellation. No further product decision currently blocks the implementation design.

## Acceptance criteria

1. An expiry worker finds due, unpaid payment obligations and cancels each through one shared domain operation. Re-running or concurrently running the worker cannot duplicate order cancellation, inventory release, or a terminal payment event.
2. A worker batch is bounded and uses indexed due-time selection. It does not call the provider while holding an order/payment database lock.
3. The expiry boundary is consistent: at `now >= paymentDeadlineAt`, expiry may win; a verified success wins only if it commits while the order is still pending and obligation awaiting payment. Database locking/transaction order determines the winner, and every loser records the correct late/terminal outcome.
4. Payment-window expiry sets obligation state to `EXPIRED`. Supplier cancellation and attempt exhaustion set it to `CANCELLED`. All retain the immutable deadline and payment snapshot. The order becomes `CANCELLED` with a persistent source/code, optional supplier detail, cancellation actor, and timestamp.
5. Attempt three ending in definitive `FAILED` or `CANCELLED` cancels immediately with `PAYMENT_ATTEMPTS_EXHAUSTED`. `INITIATION_UNKNOWN`, `AWAITING_CUSTOMER`, and `RECONCILIATION_REQUIRED` are not treated as definite failure. A provider deadline shorter than the order deadline makes that attempt terminal and may permit a retry; it does not itself cancel the order while retry time remains, except when it is attempt three and terminal.
6. An authenticated supplier user with the existing supplier order-update permission can request supplier cancellation only for an order in their supplier company scope. A customer, another supplier, or a user lacking permission cannot use this operation.
7. Supplier cancellation races safely with checkout payment callback and expiry. If verified payment commits first, supplier cancellation is rejected because the order is no longer `PAYMENT_PENDING`; if cancellation commits first, a later successful capture is recorded for reconciliation and the order remains cancelled.
8. Customer and supplier order detail responses expose cancellation metadata and the payment status/deadline/attempt summary using safe DTO fields. Existing order lists continue to show the cancelled status; the persistent reason is available in order detail without per-order API fan-out or a new `@JsonView` contract.
9. Notifications are emitted once through the existing order status notification path after a committed transition. They identify the cancellation and should include the safe display reason when the existing payload supports it. An outbox retry cannot cause duplicate inventory effects.
10. Existing inventory cancellation processing remains authoritative, including suppliers without inventory tracking. No inventory movement happens for an already placed order via this Slice 4 operation.
11. Platform-admin reconciliation reads the late capture/provider reference and event history from existing Slice 3 records. It does not expose raw provider payloads or credentials and does not start refund, reopening, or adjustment workflows.

## Scope exclusions

- Customer cancellation of `PAYMENT_PENDING` orders.
- Refunds, top-ups, credits, manual payments, or other payment adjustments.
- Automatic order reopening after a late capture or automatic provider refund.
- Changes to pricing, payment amount, supplier policy, provider adapter, or checkout initiation behavior owned by earlier slices.
- A general-purpose notification preference system or new notification channel.

## Dependencies and touchpoints

- Slice 3's `OrderPaymentSnapshot.paymentDeadlineAt`, `paymentWindowSeconds`, payment status values, attempt states, payment event records, and provider reconciliation service.
- `OrderService.updateOrderStatus` and `orderInventoryProcessor.prepareCancelInventoryOperations` / `inventoryOperationService.process` for the existing cancellation and stock-release behavior.
- `Orders` entity and Liquibase migrations for cancellation metadata; order detail/list DTO mapping and relevant customer/supplier screens.
- Existing `OrderStatusChangedMetadata` and `OrderStatusChangedNotificationHandler` for cancellation notification.
- `easylyf-gateway` only if a new route is needed; do not put payment expiry/provider orchestration in the gateway.

## Implementation handoff

See [implementation design](implementation-design.md) for the proposed state transitions, lock order, worker, API, schema, visibility, tests, and repository touchpoints. See [agent implementation notes](agent-implementation-notes.md) for code-reading findings and a step-by-step coding checklist. Do not begin those code changes until the user explicitly approves implementation after resolving the open product decision.
