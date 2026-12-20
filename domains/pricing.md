# Pricing Domain

## Core Concepts

- **GST Modes**: Suppliers operate with either `gstEnabled = true` or `gstEnabled = false`. All pricing, price group, order, and batch-import flows must support both modes cleanly.
- **Price Groups (`price_list` / `price_list_product`)**:
  - Company-scoped named sets of custom SKU prices for selected customers.
  - Managed under Owner-only permissions (`PRICE_LIST_VIEW`, `PRICE_LIST_MANAGE`).
  - An SKU appearing in multiple price groups with different prices is expected pricing strategy — do not treat it as an error or warning.
- **Priority Ordering**:
  - Nullable legacy `priority` values must sort **last** (`CASE WHEN p.priority IS NULL THEN 1 ELSE 0 END ASC, p.priority ASC, p.id ASC`), not first.
- **Buyer Margin / Further Selling Price (FSP)**:
  - Follows the backend/storefront profit ÷ cost convention:
    `(resale - price) / price × 100`.
- **Applied Price Group Metadata**:
  - SKU pricing lookups expose `appliedPriceListId` / `appliedPriceListName` directly from the pricing query so order screens avoid extra fan-out calls.

## Sensitive Code Boundary

Do **not** modify tax/pricing calculation math in the following services without explicit approval and calculation test verification:
- `CustomerPricingService`
- `ProductService.updatePricingFields`
- `CartService`
- `OrderService`
