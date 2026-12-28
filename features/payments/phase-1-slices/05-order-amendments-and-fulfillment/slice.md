# Slice 5 — Supplier Order Changes and Fulfillment Quantities

**Source:** [Phase 1 specification](../../phase-1-spec.md), especially Sections 2, 4.2, 5 (FR-008, FR-011), 6, and 7–8 (ST-PAY-18–ST-PAY-21).

## Session outcome

Suppliers can directly change eligible pre-invoice cart orders, and B2B Street records each applied change as a durable, versioned audit entry visible to both supplier and customer. Customer approval in B2B Street is not required. Suppliers can also record actual quantities for multiple dispatches without overwriting the accepted order quantities.

The original checkout amount and verified gateway amount received remain immutable. The gateway capture is shown as an advance received. B2B Street does not calculate or track later refunds, top-ups, offline collections, credits, or final settlement.

## FMCG cases covered

- Supplier discovers a short pick because stock is unavailable, damaged, or expired.
- Supplier changes an item or pack size to an available substitute before invoice issuance.
- Supplier has spare vehicle capacity and adds cases/items to the order before invoice issuance.
- Supplier records each partial delivery with per-line dispatched quantities.
- Actual dispatched quantity is lower than current order quantity. The short quantity stays visible and remains open until the supplier explicitly closes fulfillment.
- An invoice has already been issued. The invoice remains unchanged, commercial changes are blocked, and factual dispatch quantities can still be recorded against existing order lines. The supplier handles any statutory/accounting correction outside B2B Street.

## Recommended workflow

1. Commercial changes are available only after an order becomes fulfillable and before any invoice is issued. A PAYMENT_PENDING or cancelled order cannot be commercially changed or dispatched.
2. The supplier applies a change directly to the latest current revision, enters a reason, and saves. There is no pending proposal and no customer accept/reject step.
3. One transaction validates supplier ownership, order state, current revision, invoice absence, and inventory effects; recalculates through existing OM pricing/tax logic; writes the new current order state; and stores an immutable before/after audit record with supplier actor, reason, and timestamp.
4. If the revision changes quantities or items, update inventory reservations using existing domain rules. Reject stale concurrent updates rather than silently rebasing or overwriting them.
5. Both customer and supplier order views show the current revision and audit history, including before/after values, changed items/charges, reason, actor, and time. Customer visibility is for clarity; it is not an approval workflow.
6. After invoice issuance, block commercial edits. Suppliers may still record factual dispatch quantities against existing order lines; B2B Street does not mutate the invoice or create accounting adjustment documents.
7. Record each dispatch and its per-line shipped quantity. A short remainder stays open for a later dispatch until the supplier explicitly closes fulfillment. Do not infer that the customer waived the remaining quantity.
8. Reject dispatch quantities above the current order quantity. Before invoice issuance, the supplier can first apply and audit a revision that increases the quantity. After invoice issuance, extra goods follow the supplier's separate accounting/order process.
9. Show the original checkout total and gateway amount received as an advance, separately from current order revision totals and dispatch quantities. Do not show a computed balance, refund due, or final-settlement claim.

## Scope and exclusions

- In scope: supplier-applied pre-invoice changes, required reason and immutable before/after history, current revision persistence, customer/supplier audit visibility, existing pricing/tax recalculation, inventory consistency, multiple per-line dispatch records, partial fulfillment visibility, authorization, idempotency, and concurrency control.
- Out of scope: customer approval of supplier changes in B2B Street, all gateway refunds/top-ups/payment adjustments, recording offline refunds/collections/credits, final settlement calculation, customer post-payment cancellation, returns/quality claims, statutory invoice corrections, credit/debit note generation, and supplier-created add-on orders after invoice issuance.
- Preserve the gateway capture as evidence of the amount collected through B2B Street at checkout. It is not evidence of any later offline refund or settlement performed by the supplier.
- Never recalculate or replace the checkout payment snapshot when an order revision changes. Keep original checkout total, current commercial revision, and actual dispatch quantities distinct.
- Separate delivered quantity tracking is not introduced by this slice unless an existing authoritative customer/supplier delivery-confirmation workflow is verified. This slice records dispatched quantity.

## Acceptance criteria

- An authorized supplier can apply a pre-invoice change to an eligible cart-origin order with a required reason; it becomes current immediately without a customer approval step.
- Every applied change stores the prior/current revision, before/after line and charge values, recalculated total, supplier actor, reason, and timestamp.
- The customer and supplier can inspect the same immutable order-change history from their order views.
- A change does not mutate the original checkout total, payment terms, required amount, or confirmed gateway amount received.
- Concurrent edits cannot overwrite a newer revision. Duplicate/replayed requests cannot apply one change twice.
- An issued invoice prevents further commercial order changes in B2B Street. The invoice document is not mutated.
- Supplier can record multiple dispatches with per-line quantities. Prior dispatches and current order quantities remain preserved.
- A short-dispatched quantity stays visible and open until the supplier explicitly closes fulfillment.
- Dispatch quantity cannot exceed the current order quantity; an increase requires a supplier-applied pre-invoice order change before dispatch.
- Partial fulfillment and variance are visible without implying an accounting credit, online refund, balance, or final payment.
- Pricing/tax values for pre-invoice revisions use existing OM calculation paths. Do not modify protected pricing math without explicit approval.
- Supplier mutations and reads are company-scoped using PermissionService and tenant-derived ownership. Customers can only view the order and its audit history through their authorized customer relationship.

## Decisions carried into implementation

- Supplier changes take effect immediately and do not require customer approval in B2B Street.
- Every change requires a reason and leaves an immutable before/after audit entry visible to customer and supplier.
- Multiple partial dispatches are supported; short remainder stays open until supplier closure.
- Overship is rejected unless the supplier first applies a pre-invoice revision.
- Commercial changes stop at invoice issuance; factual dispatch records remain allowed.
- The initial active third payment attempt may complete within its own window, but no fourth attempt is allowed. A failed/cancelled third attempt closes the unpaid order.

## Likely repository touchpoints

- easylyf-om: order revision/change audit and Liquibase, order application/service concurrency, current order recalculation, invoice guard, inventory reservation effects, dispatch persistence, supplier/customer authorization, DTO records and explicit mappers, query projections, notifications if needed.
- b2b-street-client-ui: supplier order-edit flow, customer/supplier order change history, dispatch entry, partial fulfillment display, and checkout advance summary wording.
- easylyf-gateway: only if changed OM routes need coarse route rules; company authorization remains in OM.
- Refresh b2b-street-client-ui/docs/api/om-v3-api-docs.json from running local OM after API contract changes.

## Dependencies

- Slices 2–4 establish cart-order payment snapshot, PAYMENT_PENDING lifecycle, attempt retry cap/deadline behavior, provider capture status, and supplier expiry/cancellation.
- Existing order pricing/tax recalculation and inventory reservation rules must be reused; no independent GST math or reservation bypass.
- Existing invoice records must be checked before applying commercial changes. Issued invoices remain immutable.
- Do not start application coding until the user explicitly approves implementation.
