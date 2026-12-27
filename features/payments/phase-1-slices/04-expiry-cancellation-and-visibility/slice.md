# Slice 4 — Expiry Cancellation and Shared Visibility

**Source:** [Phase 1 specification](../../phase-1-spec.md), especially Sections 4.2, 5 (FR-009–FR-010), 6, 7–8 (ST-PAY-10, ST-PAY-12–ST-PAY-14), and 9.

## Session outcome

An in-scope expired unpaid upfront payment attempt automatically cancels its order, with a clear reason visible to customer and supplier.

## Decisions to refine

- Authoritative expiry source, configured duration, any grace period, and behavior when provider events are delayed.
- Race behavior when payment success arrives at or after expiry/cancellation, including the safe recovery and audit path.
- Persistent reason placement in order details/lists and whether notifications supplement it.

## Acceptance criteria

- Expiry of a required upfront attempt automatically cancels the unpaid order.
- A clear cancellation reason is persisted and visible to both customer and supplier.
- Reprocessing expiry cannot duplicate cancellation, inventory release, or notifications.
- Existing inventory-release behavior is preserved on system cancellation.
- Late success cannot silently leave order and payment states contradictory; recovery is explicit and auditable.
- Manual cancellation before capture, refunds, and partial refunds remain out of scope.

## Boundaries and dependencies

- Depends on Slice 3’s attempt states and provider expiry/callback semantics.
- Use the existing order cancellation transition or a shared domain operation so its side effects remain consistent.

## Likely touchpoints

OM expiry handling, order cancellation/reason persistence, inventory, notifications, and supplier/customer UI. Add API-gateway routing only if changed endpoints require it.
