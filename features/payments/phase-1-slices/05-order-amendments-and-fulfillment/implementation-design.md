# Slice 5 — Implementation Design Notes

This document translates the Phase 1 supplier-change and fulfillment decisions into implementation guidance for coding agents. This refinement is documentation-only; do not begin application changes until the user explicitly approves coding.

## 1. Current OM seams observed

- Cart checkout creates the order through CartService.checkoutCartInternal and OrderService.createOrder; order totals are recalculated through the existing order calculation path before persistence.
- Orders.totalOrderValue is the current commercial total and is used by the existing invoice snapshot path. Preserve the original checkout total in the payment snapshot; do not let later supplier edits rewrite payment evidence.
- Current order status is shared across OM APIs and UI views. Slice 2 adds PAYMENT_PENDING; only verified payment moves required-upfront orders to PLACED.
- OrderShipment currently models one shipment per order and transporter details, while OrderItem stores ordered quantity without per-dispatch history. This cannot represent multiple partial dispatches safely.
- InvoiceService creates a separate invoice snapshot from an order. Treat an issued invoice as immutable and check for an existing invoice before applying commercial changes.
- New API contracts use Java record DTOs with explicit mappers; do not add @JsonView.

## 2. Recommended persistence shape

Keep Orders as the operational current order view, with immutable revision/audit and dispatch facts stored separately.

### Supplier-applied order changes

- Add an immutable order revision/change record for each supplier-applied commercial edit. Include order ID, source revision number, resulting revision number, supplier actor, reason, timestamp, before/after line and charge snapshots, recalculated revision total/currency, and idempotency key.
- Use normalized child rows or a durable structured snapshot for line and charge values. Include product identity, ordered quantity, price, discounts, tax values, and charge values needed to render history and explain the result.
- Persist the first captured checkout version as the initial revision, then increment revision numbers monotonically. Enforce uniqueness on order ID plus revision number.
- Add current revision and optimistic-lock/concurrency support to the order or revision head. A change request must identify the revision it edits; reject if that is no longer current.
- Do not create proposal, pending-customer, accept, reject, approval, refund-due, top-up-due, offline-paid, or balance-due state.
- Keep the payment snapshot order_total_snapshot, amount_due_now, and confirmed amount received tied to checkout and immutable. A current commercial revision total is separate from those values.
- Store an actor and reason for each edit. Audit is a durable domain record, not only a log message.

Exact table names and normalized shape should follow OM conventions. History must remain queryable without reconstructing it from logs or only from mutable OrderItem rows.

### Dispatch and fulfillment facts

- Extend/migrate the current shipment model or introduce order_dispatch with one row per delivery and order_dispatch_item with one row per order line and quantity in that dispatch.
- Preserve existing transporter fields and legacy shipment data during migration.
- Store supplier actor, dispatch time, creation time, and idempotency key. Use quantity precision compatible with current order items.
- Keep current ordered/revised quantity and dispatched quantity by dispatch distinct. This slice does not add a delivered-quantity source unless the existing workflow provides an authoritative source and actor.
- Reject a dispatch quantity above current order quantity. Supplier must apply a pre-invoice order revision first if it intends to ship more.
- Keep short quantities open for another dispatch until the supplier explicitly closes fulfillment. Preserve every dispatch event and the final unfulfilled variance.

## 3. Supplier change lifecycle and transaction boundary

1. Supplier submits a direct order edit against the latest current revision, including a reason. Derive supplier and tenant scope from the authenticated principal; verify company ownership through PermissionService.
2. Validate that the order is a cart-origin order in an eligible active fulfillment state, is not PAYMENT_PENDING or cancelled, has no issued invoice, and the submitted source revision is still current.
3. In one transaction with a pessimistic lock or optimistic version check, validate item/charge ownership, apply allowed edits, invoke existing order pricing/tax recalculation, and handle inventory reservation effects through the existing domain rules.
4. Persist the new current order state plus immutable before/after change record with supplier actor, reason, and timestamp. The change is effective immediately; do not create a pending proposal or wait for customer approval.
5. Emit customer/supplier visibility notifications after commit if the existing notification system supports the event. The order view must show the audit history even if notifications are not enabled.
6. Reject stale concurrent edits with a conflict response. Never silently rebase an old edit against different order contents.
7. Duplicate/replayed requests return the stored change outcome. Two concurrent edits cannot create the same revision number or lose either update.
8. Prevent alternate order-edit endpoints from bypassing the invoice, state, inventory, or audit guards. Inspect current supplier edit APIs and route all in-scope mutations through the same domain operation.

The implementation must inspect whether and how current order edits release/reserve inventory. A revision that decreases or increases quantity must preserve existing stock correctness without double release/reservation or allowing cross-company stock changes.

## 4. Invoice and GST boundary

- Check invoice issuance inside the transaction applying a supplier change, not only in the UI.
- If any relevant invoice is issued, block commercial order changes in Phase 1. Preserve the issued invoice snapshot unchanged.
- Allow factual dispatch quantity entry against existing order lines after invoice issuance. Show the difference between invoiced/current order quantity and actual dispatch facts; do not mutate invoice totals or automatically issue credit/debit notes.
- Supplier handles statutory adjustments in its accounting software. CBIC Section 34 describes credit notes for cases such as invoiced value/tax exceeding actual supply or deficient/returned goods; this project does not automate that document in Phase 1. [CGST Act, Section 34](https://cbic-gst.gov.in/hindi/CGST-bill-e.html), [CBIC tax invoice rules](https://cbic-gst.gov.in/gst-invoice-rules.html).
- Extra goods after invoice issuance cannot be added to that B2B Street order in Phase 1. Supplier-created linked add-on orders remain out of scope; the supplier handles the separate order/accounting process.

## 5. Payment and customer/supplier presentation

- Show the successful gateway capture as Advance received through B2B Street, with currency INR and the historical checkout amount.
- Do not label the capture paid in full, final settlement, or net amount after supplier accounting. Do not display refund due, balance due, top-up required, or remaining payable after amendments/fulfillment.
- Keep original checkout total, current revision total, current ordered quantity, dispatched quantities, and gateway amount received visually distinct.
- Customer and supplier order pages show the same supplier change audit: reason, actor, timestamp, and before/after values. Customer has read-only visibility; there is no accept/reject action.
- An order change is not an authorization to collect more online. Supplier handles any extra collection, refund, credit, or final invoice reconciliation in its accounting software.

## 6. Status and partial fulfillment recommendation

Avoid another persisted order status until current supplier/customer status semantics have been inspected. Represent partial dispatch progress with derived quantities and dispatch history.

- PLACED / ACCEPTED / PROCESSING remains active while the supplier is fulfilling; zero or some dispatches may exist.
- Show a derived partially dispatched progress label when dispatched quantity is above zero and the supplier has not closed fulfillment.
- Keep the unshipped remainder open for later dispatch until the supplier explicitly closes fulfillment. On close, retain the quantity variance and closure actor/time/reason.
- Use existing terminal fulfillment status only after the supplier closes fulfillment; do not infer that a short quantity was waived by the buyer.
- Do not invent a delivery-confirmation source. Delivered quantity tracking is out of this slice unless existing OM workflow supplies it.

## 7. API and authorization guidance

- Candidate operations: supplier direct order edit; supplier create/list dispatch; customer and supplier read order revision/change history and fulfillment summary.
- Use explicit Java record request/response DTOs and explicit mappers. Do not reuse a generic legacy DTO or add @JsonView.
- Supplier mutation/read paths are company-scoped through PermissionService; gateway role rules are coarse guards only.
- Customer reads derive order/customer authorization from authenticated relationship. Do not trust order, customer, or supplier association values from request bodies.
- Tenant ID and supplier scope are derived server-side. Validate all line IDs belong to the order.
- Use an idempotency key for supplier edits and dispatch creation. Add uniqueness constraints and order-level concurrency controls so edits cannot share a source revision or overwrite a newer revision.
- The customer API returns audit values needed for clarity without gateway configuration, credentials, policy identity, or unsupported settlement claims.

## 8. Payment attempt window and retry integration

- Snapshot the supplier-specific duration when the order enters PAYMENT_PENDING.
- Each provider attempt stores initiated-at, the order-level deadline derived from the snapshotted duration, and any shorter provider-specific deadline. The effective attempt deadline is the earlier one.
- A retry is allowed after the previous attempt becomes terminal failed/cancelled, while the current order-level deadline remains open and fewer than three attempts total have been created. The initial attempt counts as attempt one.
- Starting a permitted retry creates a new provider attempt and resets the current order-level payment deadline to retry time plus the snapshotted duration. Preserve prior attempt deadlines for audit. Duplicate/replayed initiation requests reuse the same attempt and do not consume another attempt.
- If the current order-level deadline expires unpaid, cancel the order and release reserved inventory. If the third attempt is still in progress, allow it to finish until its effective deadline; if it becomes terminal failed/cancelled, cancel immediately and do not allow a fourth attempt.
- Race provider success, supplier cancellation, retry creation, and expiry using a locked/atomic order-payment transition. Late success after cancellation remains auditable and follows Slice 3/4 recovery rules.

## 9. Implementation checks after coding is approved

- Supplier edits require a reason, apply immediately, recalculate through existing pricing/tax logic, update inventory consistently, and create one immutable before/after revision record.
- Customer and supplier can read the same change history; only authorized supplier users can mutate it.
- Customer approval endpoints/states are absent. Stale and replayed edits cannot create duplicate revisions.
- Commercial edit is blocked while PAYMENT_PENDING, after invoice issuance, and on cancelled order.
- Concurrent edits cannot lose updates or create duplicate revision numbers.
- Multiple dispatches preserve each line quantity. An overship is rejected until the supplier applies a current pre-invoice revision that increases quantity.
- Short shipment remains visible and open until explicit supplier closure; variance is preserved after closure.
- Invoice content never changes. Post-invoice dispatch facts may show a quantity variance without creating accounting or payment adjustments.
- Customer and supplier UI show original gateway capture as advance, not final settlement after edits or partial supply.
- The supplier-configured payment duration is snapshotted. A retry restarts the attempt window; a maximum of three attempts total is enforced; each attempt deadline and expiry/cancellation race is idempotent.
- Liquibase matches JPA with hibernate.ddl-auto validate; legacy OrderShipment data remains queryable after migration.
- Refresh and validate the UI OM OpenAPI contract snapshot from the running local OM API.

No application code or tests are part of this refinement pass.
