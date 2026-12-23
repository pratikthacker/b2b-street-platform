# Pricing Domain

## Core Concepts

- **GST modes**: Suppliers can have GST enabled or disabled. Pricing, price groups, orders, and batch imports must support both modes.
- **Price groups (`price_list` / `price_list_product`)**:
  - Company-scoped named sets of custom SKU prices for selected customers.
  - Managed under Owner-only permissions (`PRICE_LIST_VIEW`, `PRICE_LIST_MANAGE`).
  - An SKU appearing in multiple price groups with different prices is expected pricing strategy. Do not treat it as an error or warning.
- **Priority ordering**: Nullable legacy `priority` values sort last (`CASE WHEN p.priority IS NULL THEN 1 ELSE 0 END ASC, p.priority ASC, p.id ASC`).
- **Suggested selling price**:
  - Optional supplier-provided resale guidance. It is separate from MRP and the supplier's selling price.
  - Buyer margin follows the backend/storefront profit divided by cost convention: `(suggested selling price - purchase price) / purchase price × 100`.
- **Authoritative price and review**:
  - Each SKU and customer price-group entry stores one entered unit price and an explicit basis: `GST_INCLUSIVE`, `GST_EXCLUSIVE`, or `NON_GST`.
  - Derived inclusive and exclusive amounts are display values. Order calculation uses the entered amount and its basis.
  - Suppliers handle any required onboarding price review as a manual operational step. Do not persist a review flag on each price row.
  - GST registration or GST-group changes require affected prices to be recalculated by basis or corrected by the supplier.
  - Order lines retain the price basis and entered unit price so later catalog changes do not rewrite historical orders.
  - Cart checkout and supplier create/item-edit/charge-edit confirmation compare the reviewed quote with the recalculated result. Changed prices, offers, or order details require a fresh review.
  - Keep monetary calculations in `BigDecimal` on the backend. Entered inclusive/non-GST unit prices accept two decimal places; exclusive unit prices accept four. Extend by quantity before rounding line amounts to paise, then apply scheme and discount sequentially.
  - For GST-inclusive lines, extract CGST and SGST independently at their respective half-rates (or IGST at the full rate), round each component to paise, and assign the residual to taxable value. The discounted inclusive amount remains the payable line total. For GST-exclusive lines, calculate each component from the discounted taxable value.
  - Sum persisted line and charge amounts without automatic whole-rupee rounding. The final review uses backend amounts; local calculations are only editing previews.
  - Changing a price editor's display basis must not rewrite the original entered price or basis. Only an explicit price edit does that.
- **Applied price group metadata**: SKU pricing lookups expose `appliedPriceListId` / `appliedPriceListName` directly from the pricing query so order screens avoid extra fan-out calls.

## Calculation Ownership

Keep price resolution and order totals in the backend services, with calculation tests covering GST-enabled and GST-disabled suppliers, price groups, offers, and price changes.

- `CustomerPricingService` resolves customer-specific prices.
- `ProductService.updatePricingFields` validates and stores supplier-entered pricing.
- `CartService` prepares the cart quote and checks it again at checkout.
- `OrderService` calculates order lines, taxes, charges, and order round-off.
