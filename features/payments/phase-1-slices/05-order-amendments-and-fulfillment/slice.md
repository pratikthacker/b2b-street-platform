# Slice 5 — Order Amendments and Shipment Fulfillment

**Source:** [Phase 1 specification](../../phase-1-spec.md), especially FR-011, EP-PAY-06, ST-PAY-18–ST-PAY-21, and TASK-PAY-047–TASK-PAY-055.

## Outcome

Give suppliers, fulfillment staff, and customers one clear workflow for changing an order and fulfilling it through one or more shipments. Keep the agreed commercial order, each physical shipment, and the quantities actually shipped or delivered visible as separate facts.

This is an Order Management workflow. It applies to eligible customer-cart orders and supplier-created sales orders. Phase 1 gateway payment remains limited to customer cart checkout. A payment snapshot is optional; when it exists, every revision and shipment leaves it unchanged.

## Terms used in the product

- **Order** — the current commercial agreement between supplier and customer.
- **Shipment** — one physical movement of goods for that order. One shipment may cover the whole order or a portion of it.
- **Fulfillment staff** — supplier staff with permission to prepare, ship, or mark shipments delivered. The UI presents them with shipment work, not the full supplier order list.
- **Packing allocation** — the order-line quantities planned for one shipment. It is internal work and does not change the agreed order quantity.
- **Available to allocate** — current order quantity left after quantities in packing, in transit, and delivered have been accounted for. A returned shipment quantity becomes available again unless the supplier reduces or removes that remainder through an order amendment.
- **Current shipment quantity** — the quantity currently assigned to an undelivered shipment. It can be adjusted while the shipment is `PACKING` or `SHIPPED`; after delivery it is final.
- **Dispatch snapshot** — the quantities recorded when a shipment first becomes `SHIPPED`. Later pre-delivery edits preserve this snapshot and record the adjustment separately.
- **Delivered shipment** — a shipment an authorized supplier user marked as having reached the customer. Show the actor and time; this is supplier-reported, not customer acknowledgement.
- **Remaining quantity** — current revised order quantity minus quantities delivered and currently assigned to undelivered shipments. Adjusting an undelivered shipment changes how much remains available for another shipment.
- **Order status history** — one timeline entry for each actual change to the order's persisted status, showing previous status, new status, time, and who or what caused it.

Use these labels consistently on supplier, fulfillment, and customer screens. Do not call a shipment a batch.

## End-to-end workflow

1. A customer places an order through cart checkout, or the supplier creates a sales order through the existing supplier order flow.
2. From the order, the supplier owner or an authorized staff member selects **Create shipment**. The quick path allocates all quantities available to allocate to one shipment. The supplier can choose smaller quantities to create multiple shipments over time. Each shipment starts with a copy of the order's current shipping address and transport details; authorized users can set shipment-specific values while it is in `PACKING`.
3. Fulfillment staff use a separate **Shipments** tab and a shipment-only queue for shipments in `PACKING`. Each task shows the order reference, customer and delivery details, allocated lines and quantities, and shipment progress. Shipment links open the parent order's operational context without exposing order totals, item prices, charges, or payment amounts.
4. If staff short-pick an item, they reduce the packing allocation. The quantity goes back to the order as unallocated remainder for a later shipment. This does not reduce the customer’s agreed order quantity. A supplier-authorized user can separately amend that quantity or remove the item.
5. If an order reduction makes undelivered shipment allocations exceed the revised order quantity, the system trims those allocations in reverse shipment-number order in the same transaction, preserves each dispatch snapshot, and records the adjustment with the amendment reason. New or increased quantity may be assigned to an undelivered shipment by an owner or staff member with the required permission, or left available for a later shipment.
6. When goods leave the supplier, fulfillment staff confirm the dispatch quantities. If a shipment is still undelivered, its current item quantities may later be increased, reduced, or removed with the required permission. Reductions return quantity to the order's available-to-allocate amount. Preserve the original dispatch snapshot and record each post-dispatch change with actor and time; do not rewrite the dispatch event. The final shipment quantities become immutable when the shipment is marked `DELIVERED`.
7. An authorized supplier user marks each shipment delivered when it reaches the customer. A failed trip that returns before customer delivery is recorded as `RETURNED`; the quantity can be shipped again.
8. The order is `DELIVERED` only when delivered shipment quantities cover all current revised quantities. After full delivery, the order and its items are terminal for commercial changes.

Most orders are expected to use one shipment, and some may use two or three based on current estimates. The system must support an unbounded number of shipments per order; the estimate is not a product limit.

## Order edits and shipment boundaries

- Supplier changes apply immediately, require a reason, and create an immutable revision visible to both parties. No in-app customer approval is required.
- Until the order is fully delivered, a supplier may increase or reduce order quantities, add items, remove items with no delivered quantity, or substitute an item. A line cannot be deleted or reduced below its delivered quantity. If an order reduction conflicts with packing or shipped allocations, the system trims affected undelivered allocations in reverse shipment-number order atomically with the revision and records each adjustment with the amendment reason. Added or increased order quantity stays available to allocate and can be assigned to an undelivered shipment from its detail page by an authorized supplier user. If the supplier will not deliver a remainder, reduce or remove it through the same audited order-amendment flow. The order details PDF does not block amendments.
- Shipment quantities can be adjusted while a shipment is `PACKING` or `SHIPPED`; only `DELIVERED` makes its quantities immutable. The supplier owner and fulfillment staff may reduce or remove quantities from an undelivered shipment. Adding items or increasing quantities from the order requires the owner or a staff member with that permission. Validate the resulting total across delivered and undelivered shipments against the current order revision.
- A post-dispatch adjustment does not erase the original dispatch quantities. Store an adjustment with before/after quantities, actor, time, and reason; use the current effective quantity for order allocation and delivery. A reduction returns that quantity to the order as available for a later shipment. If an order amendment increases quantity or adds an item, the new amount can be assigned to an undelivered shipment by an authorized user or left available for a later shipment.
- A short packing allocation leaves the commercial order unchanged. If the supplier later agrees to supply less, the supplier records that separately as an order amendment with a reason.
- Actual tax invoice generation, registration, and shipment-based invoicing are outside this slice. The current UI's “invoice” is an order details PDF, not a tax invoice; generating or viewing that PDF does not freeze the order. A regenerated PDF should reflect the current order revision.
- A remaining quantity can be shipped later or reduced/removed through an order amendment with a reason. There is no separate fulfillment-closure action or closed-short order state.
- A delivered shipment cannot be edited. Other undelivered order quantities may still be amended while the order is not fully delivered. Once the current revised order quantity has been delivered, all commercial changes are blocked.
- A returned shipment remains visible in the timeline as a failed pre-delivery trip, but its quantity does not count toward delivered progress or order completion. It can be replaced with a new shipment. Customer returns and quality claims after delivery are outside this slice.

## Inventory and payment behavior

The user selected one inventory rule for Phase 1: inventory is adjusted when a shipment is marked delivered to the customer, regardless of transport type.

- Order creation reserves inventory when the supplier has inventory enabled.
- Creating or editing an undelivered shipment quantity does not move inventory.
- Confirming `SHIPPED` or handing a shipment to a third-party carrier does not consume inventory. Quantities assigned to undelivered shipments remain reserved and unavailable for another order, even if their shipment allocation is adjusted.
- Marking a shipment `DELIVERED` consumes its final effective quantities from the existing reservation and on-hand stock exactly once. Aggregating the order to `DELIVERED` does not consume stock again.
- A shipment returned before customer delivery remains reserved, requires no stock reversal, and can be shipped again.
- When an order amendment reduces or removes an unfulfilled remainder, release the reservation for that remainder. Any already delivered quantities remain consumed.
- When a payment snapshot exists, preserve its checkout total, terms, required amount, and captured amount. Do not calculate a balance, refund, top-up, or final settlement. Supplier-created orders without a payment snapshot do not show a gateway advance.

The decision keeps available inventory safe during transit because the quantity remains reserved. For third-party shipments, the on-hand total can temporarily include goods that have physically left the supplier; that is accepted for Phase 1.

## Status and customer presentation

Shipment state progresses through `PACKING` → `SHIPPED` → `DELIVERED`, or `PACKING` → `CANCELLED`, or `SHIPPED` → `RETURNED` for a failed trip that returns before delivery. An authorized adjustment that leaves any undelivered shipment with no positive line quantities automatically marks it CANCELLED; reserve RETURNED for a failed trip explicitly recorded as physically returned.

Supplier-created sales orders default to `PLACED`; customer-cart orders enter `PLACED` when their payment terms allow fulfillment. Suppliers can create the first shipment directly from `PLACED`. Creating its first `PACKING` shipment automatically advances the order to `PROCESSING`, so no separate Accept or Start packing action is needed. If every shipment for an order is `CANCELLED`, return the aggregate order to `PLACED` so the supplier can prepare a replacement shipment. A `RETURNED` shipment records an actual failed trip and keeps the order in `PROCESSING` for reassignment. Keep `ACCEPTED` in the backend enum for compatibility and possible future review workflows, hide it from current UI labels/actions, and migrate existing orders currently in `ACCEPTED` to `PLACED`.

Keep partial order progress in the fulfillment summary instead of adding persisted `PARTIALLY_SHIPPED` or `PARTIALLY_DELIVERED` order statuses. Examples:

- “Partially shipped · 6 of 10 cases”
- “2 of 3 shipments delivered”
- “4 cases remaining”
- “Order revised · 4 cases removed from the current order”

The existing order status `SHIPPED` means all quantities in the current order revision are in shipments marked `SHIPPED` or `DELIVERED`, with no quantity left in `PACKING` or available to allocate. `DELIVERED` means delivered shipment quantities cover all current revised quantities and no undelivered shipment quantity remains. If an amendment or undelivered shipment adjustment returns quantity to the order, recompute the aggregate fulfillment summary and status; the order may move from `SHIPPED` back to its appropriate pre-shipment status until the returned quantity is shipped again. If an amendment reduces current quantity to the quantity already delivered and no undelivered shipment quantity remains, set the order to `DELIVERED` as part of the same amendment. Keep shipment adjustment history so users can see why progress changed.

Show order status history in the order's activity/timeline view as `previous status → new status`, actor (or system), and timestamp. Use one timeline record per actual order-status transition. An idempotent replay or a save that does not change status must not add another status-history row. Show order amendments and shipment activity alongside status history by linking to their own revision/shipment records rather than copying their full details into every status row. For legacy orders, do not invent past actors or timestamps; clearly show that detailed status history begins with the new workflow.

For each order line, supplier users see the current revised quantity, quantity in packing, current quantity in transit, delivered quantity across shipments, and quantity available to allocate to another shipment. The Create shipment picker hides items with zero pending quantity, shows each SKU image and Pending count, and uses the SKU orderStepQuantity for +/- actions (default 1); selected quantities start at the full pending amount. Its subtitle is “Select pending items and quantities for this shipment.” A remove button sets a selected quantity to zero; the resulting Add to shipment button restores the full pending quantity. Keep these controls responsive on narrow screens. Show the same totals for the whole order. Order detail lines show packing, shipped, delivered, and pending quantities when the Shipment progress toggle beside Tax Details is enabled; hide that toggle until at least one non-cancelled shipment is visible to the user. Do not repeat the ordered quantity or per-item progress in shipment summary cards; preserve the original dispatch snapshot and adjustment history so a post-dispatch quantity change is explainable. Each shipment keeps its own address and transport snapshot. Owners and authorized supplier users can navigate between the Orders and Shipments tabs and from an order to any shipment or a shipment back to its order. Fulfillment staff get shipment-focused APIs and screens that show only the shipment and operational order context needed to complete it; do not return order totals, item prices, charges, gateway or payment amounts. Customers see the current order revision and amendment history, current shipment quantities and relevant post-dispatch adjustments, each shipment's address and transport details, supplier-reported delivery state, and remaining quantity; internal packing allocations remain hidden.

Shipment address and transport defaults come from the persisted order values at shipment creation. Today the order shipping address may equal the customer's billing address; the shipment stores a copy so later order/address changes do not rewrite shipment history. Authorized supplier users may update a shipment's address and transport details while it is in `PACKING`. Once the shipment is `SHIPPED`, its destination and transport choice are immutable; tracking/LR metadata may be completed separately without changing those facts. A changed order address or transport default applies to new shipments and is not silently copied into existing shipment records.

On shipment detail, quantity changes use the same stepper as shipment creation, with +/- increments based on the SKU's configured `orderStepQuantity` or 1 by default. Reason entry keeps the label, optional voice button, and textarea aligned; the shared voice dialog offers English, Hindi, and Gujarati and appends recognized text to typed notes. Destination and transport editing opens as a responsive modal at the top level, so staff see it immediately without scrolling past shipment items. Shipment item images open a larger preview, and item names link to read-only SKU details.

The shipment item list shows only items with a positive effective quantity and labels that value **Quantity**. Keep zero-quantity shipment lines and their adjustments in storage/API for auditability and possible restoration from the edit modal. Show quantity-adjustment history in its own section below the current shipment items, newest change first with its timestamp heading and the affected item named in the change summary.

The shipment summary uses a business icon on the ship-to party/address line and a truck icon on the transporter/method/tracking line.

Show shipment item quantities read-only by default. An **Edit quantities** action opens the same responsive modal and item/quantity row components used by Create shipment, with Cancel. The modal backdrop keeps status actions behind it inaccessible. Show the reason field and Save quantities only when a proposed quantity differs from the saved shipment.

## Quick actions by role

- **Supplier owner or authorized order staff:** from the order, **Create shipment** uses all available quantities by default; **Split shipment** opens quantity selection for a partial shipment; **Amend order** opens a focused add/remove/increase/reduce flow with a review of resulting order quantities and prices; after save, the shipment summary reflects any allocation trims and any new remainder. From an order row, open its Shipments tab; from a shipment, return to its order.
- **Fulfillment staff:** from the Shipments tab, **Open next packing task**, **Short-pick**, **Adjust shipment**, **Confirm shipped**, **Mark delivered**, and **Record returned trip** are available only in valid states and with the required permission. A shipment adjustment returns a reduced quantity to the order's available-to-allocate total. Shipping/delivery actions show the shipment lines and destination for a quick final check.
- **Customer:** from the order, open each shipment's detail to see its quantities, current state, shipping address, transport/tracking information, and supplier-reported delivery time. Customer controls remain read-only for supplier fulfillment actions.
- Put the most likely action first for the current state, keep buttons reachable on mobile, use clear labels and accessible focus/target sizes, and show a short confirmation before a meaningful state or commercial change. Hide invalid actions instead of showing controls that fail after submission.

## Acceptance criteria

- The same revision and shipment workflow supports customer-cart and supplier-created sales orders. Payment snapshots are optional. Actual tax invoice and shipment-based invoice generation are outside this slice; an order details PDF is not an invoice-issued boundary.
- An authorized supplier user can create one shipment for all remaining unallocated order quantities or create smaller shipments.
- Fulfillment staff can work from a separate Shipments tab and shipment-only APIs, with the parent order and delivery context. Their DTOs do not expose order totals, item prices, charges, gateway or payment amounts.
- Customer and supplier order details show per-item packing, shipped, delivered, and pending quantities behind a Shipment progress toggle beside Tax Details; the toggle appears only when at least one non-cancelled shipment is visible to the user. Shipment summary cards do not repeat per-item progress. Owners and authorized users can navigate from each order to its shipments and from each shipment back to its order.
- Each shipment snapshots the order address and transport defaults at creation, permits authorized changes while packing, and retains its unique values after shipping.
- A short-pick reduces the packing allocation and returns the quantity to the order’s unallocated remainder without changing commercial order quantity.
- Order reductions automatically trim conflicting undelivered shipment quantities in reverse shipment-number order, preserving dispatch snapshots and recording reasoned adjustments. Order increases remain unallocated until a supplier user assigns them from shipment detail or creates another shipment. A shipment can be quantity-adjusted in `PACKING` or `SHIPPED` and becomes quantity-immutable at `DELIVERED`.
- Each shipment preserves its dispatch snapshot and records post-dispatch quantity adjustments with actor/time/reason. The final effective delivered quantities, delivery actor/time, and a failed-trip return when applicable are retained. Duplicate requests cannot apply an event twice.
- Cumulative delivered plus current undelivered shipment quantities cannot exceed the current revised order quantities.
- When the supplier reduces the current order quantity to the quantity that will be delivered, shipment completion is evaluated against that revised quantity. The order automatically becomes `DELIVERED` when delivered shipment quantities cover the current revision and no undelivered shipment quantity remains.
- If an amendment reduces current quantity to quantities already delivered, then the order becomes `DELIVERED` in that amendment transaction if no undelivered shipment quantity remains.
- Inventory remains reserved through packing and transit and is consumed at customer delivery, regardless of transport type. A returned pre-delivery shipment causes no inventory reversal.
- Commercial order changes remain available until full order delivery. The current order details PDF does not block a change; actual tax invoice and shipment-based invoice behavior are deferred.
- If a payment snapshot exists, revisions and shipment events do not alter it or imply a final payment settlement.
- Each actual order-status transition is recorded once with old status, new status, timestamp, and actor/system source, and is visible in order history without duplicating full order or shipment snapshots.
- Supplier mutations are company-scoped through `PermissionService`; customer reads are authorized through the persisted order/customer relationship.
- Order revision, shipment, and inventory transitions are serialized to prevent stale edits, over-shipping, and duplicate inventory movement.
- Contextual quick actions make the common complete-shipment path one action, while split shipment, order amendment, short-pick, shipment state changes, and cross-navigation stay easy to reach from their relevant context.

## Current product decisions

1. Order changes remain available after shipment activity and can update the unshipped remainder until full order delivery. A current order details PDF is not a tax invoice and does not lock the order.
2. Replace the one-to-one `OrderShipment` model with order-level transport defaults and one-to-many shipment records. Migrate its transporter values into order-level defaults, update all active code paths, and drop the old `order_shipment` table after the migration copy. Its test data does not need to remain queryable. Backfill existing orders already marked `SHIPPED` or `DELIVERED` as one inferred shipment using persisted current order quantities and available transport details; preserve the aggregate status as the inferred shipment status. Mark these records `LEGACY_INFERRED`, leave unavailable historical event times and actors unknown, and do not replay inventory consumption. Do not infer shipment allocations for other active legacy statuses from transporter or LR data alone, and do not invent pre-migration order-status history.
3. Fulfillment staff use `PACKING` allocations and can adjust shipment quantities before delivery with the required permission. Customers see current shipment quantities, relevant post-dispatch adjustments, and supplier-reported delivery.
4. Supplier reason text is visible to both parties and is an audit statement, not proof of an offline agreement.
5. Order reductions that conflict with undelivered allocations trim those allocations in reverse shipment-number order in the amendment transaction. Order increases remain available to allocate and can be assigned from shipment detail. Shipment quantities remain adjustable through `SHIPPED` and become immutable at `DELIVERED`; post-dispatch changes preserve the original dispatch snapshot and record actor/time/reason.
6. Inventory is consumed only when a shipment is marked delivered to the customer, irrespective of transport type.

## Shipment quantity adjustment boundary

Shipment quantities can be edited in both `PACKING` and `SHIPPED`; `DELIVERED` is the boundary that freezes their final quantities. A post-dispatch change is recorded as an adjustment rather than rewriting the original dispatch snapshot. Reduced quantity returns to the order's available-to-allocate total. Adjustment permissions follow the role rules above: the owner and fulfillment staff may reduce/remove; the owner or specifically permissioned staff may add/increase from available order quantity. A delivered shipment is immutable.

If a `PACKING` shipment is adjusted to no positive quantities, automatically mark it CANCELLED and release its allocations. If a `SHIPPED` shipment is adjusted to zero quantity, automatically mark it CANCELLED and return its allocation; reserve RETURNED for an actual failed trip. A partially reduced `SHIPPED` shipment remains in transit for its remaining current quantities.

For order edits, the revised quantity must cover delivered quantity plus the current effective quantity in undelivered shipments. If the order quantity is reduced below an active shipment's current quantity, the review step must show and apply the corresponding shipment reduction atomically; the released amount then becomes available or is released from inventory if the order itself was also reduced. This keeps the order, shipments, and reserved inventory aligned without consuming inventory before delivery.

## Implementation boundaries

- `easylyf-om`: order revision snapshots, Liquibase, order locking, current order recalculation, inventory reservation changes, shipment/return and per-shipment address/transport persistence, company/customer authorization, and explicit DTOs/mappers.
- `b2b-street-client-ui`: supplier order editing, shipment creation/progress, fulfillment-staff shipment queue, customer/supplier revision history, and conditional payment advance presentation.
- `easylyf-gateway`: only if new OM routes need coarse route rules. Company-level authorization remains in OM.
- Refresh `b2b-street-client-ui/docs/api/om-v3-api-docs.json` from the running local OM API if the API contract changes.

## View Shipment SKU identification

- Show each shipment item's SKU image beside its name. Clicking the image opens a larger responsive preview with clear close and backdrop actions.
- Clicking the shipment item name opens a read-only SKU details view scoped to that shipment line. Load it through the permission-checked shipment detail API so supplier, delivery, and customer users only see shipments they may access.
- Include useful descriptive fields (display/accounting name, variant, packaging, product name/description, manufacturer, brand, and image URLs). Do not expose pricing, GST, payment, or supplier editor controls on this view.
- Return the SKU descriptors and images through batched projections on shipment detail reads; avoid per-item UI requests. Verify each SKU belongs to the persisted shipment order's supplier before including its details. Do not add a database migration for this read-only enhancement.
- Keep the thumbnail, preview, link, and detail layout responsive on narrow screens and provide an image placeholder when a SKU has no current image.

Coding is approved for this slice. Manual testing can use the local `PAY_LATER` path without gateway credentials; a nonzero captured amount requires a captured-payment fixture or provider sandbox success to verify.

## Shipment queue experience

The supplier Shipments tab and delivery-staff shipment view use the Sales Orders page structure: status tabs with counts, a search/date/filter toolbar, and a Compact table / Extended cards toggle. Compact is the default. On entry, fetch grouped counts for each status and the current filters; the date range defaults to anytime. Open the Packing tab by default and fetch its shipment rows. Selecting another tab fetches that tab's rows with infinite scroll. Order tabs Packing, Shipped, Returned, Delivered, Cancelled, All. Users can filter by transporter, search text (order, ship-to party/location, transporter, or tracking reference), and creation-date range. The All tab shows newest shipments first; each individual status tab shows oldest shipments first. Users can override either order, and changing tabs returns to that tab's default. Filters, sort, and layout are reflected in the URL; filtering and sorting are applied by the API before pagination. Supplier and delivery staff only see shipments allowed by their existing company scope. Shipment rows/cards show shipment/order references, status, destination, transporter/tracking, and created time without order amounts or repeated item progress.
