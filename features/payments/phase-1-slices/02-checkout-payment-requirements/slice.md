# Slice 2 — Checkout Payment Requirements

**Source:** [Phase 1 specification](../../phase-1-spec.md), especially Sections 2, 4.2, 5 (FR-003–FR-004), 6, and 7–8 (ST-PAY-03, ST-PAY-07–ST-PAY-10).

## Session outcome

Customer cart checkout applies the effective supplier-customer policy and creates an order with a stable, understandable payment requirement. Supplier-created order payment is not part of Phase 1.

## Carry-forward from Slice 1

- Read supplier gateway readiness first. If it is not ready, payment settings are not applicable and checkout follows the current direct `PAY_LATER` order path.
- With a ready gateway, resolve direct customer policy, explicit supplier default, then implicit `REQUIRED_UPFRONT` at 100%.
- Reuse the Slice 1 OM `EffectivePaymentPolicyResolver` and `ResolvedPaymentPolicy`; do not reimplement precedence in checkout. The resolver's current capability adapter safely reports `NOT_CONFIGURED` until the admin-managed supplier gateway capability is integrated.
- Keep checkout responses limited to the customer action and amount; do not expose gateway readiness, policy identity, or whether the effective terms came from a direct policy or default.

## Decisions to refine

- What the agreed “booking amount” includes: GST, discounts, freight, labour, or other charges. Preserve existing pricing and tax behavior unless explicitly approved.
- Percentage calculation and currency rounding rules.
- Order/payment states while required payment is pending and what each party can see.
- How the selected policy is snapshotted on the order.

## Acceptance criteria

- Customer cart checkout resolves the effective supplier/customer terms consistently.
- With a ready gateway and no explicit supplier default or direct customer policy, checkout resolves `REQUIRED_UPFRONT` at 100% for every customer.
- With a non-ready gateway, checkout uses `PAY_LATER` and does not create a payment attempt, even if saved payment settings exist.
- Required amount is calculated from the agreed booking amount, validated, and snapshotted on the order.
- When the gateway is ready, required payment cannot be silently bypassed. If the gateway is not ready, payment settings are not applicable and `PAY_LATER` keeps today's direct order placement behavior with no gateway attempt.
- Customer and supplier views explain the requirement and pending state.
- Existing order pricing/tax calculations remain consistent; focused tests cover pay-later, required, percentage, and policy changes after order creation.

## Boundaries and dependencies

- Depends on Slice 1’s policy and assignment contract.
- Provider integration and payment-attempt creation belong to Slice 3.
- Do not alter protected pricing calculations without explicit approval.

## Likely touchpoints

OM cart/order creation and DTOs, customer checkout UI, supplier order views, and the UI OM contract snapshot when the API contract changes.
