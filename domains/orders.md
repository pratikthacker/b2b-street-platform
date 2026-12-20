# Orders Domain

## Core Principles

- **Calculation Parity**: Cart checkout and supplier create/edit order flows must use consistent tax, discount, scheme, and rounding rules aligned with standard Indian accounting / Tally practices.
- **GST Modes**: Support both GST-enabled and GST-disabled suppliers cleanly.
- **Partial Updates**: `PATCH` operations on orders/items must preserve omitted fields rather than resetting them to defaults.

## Freight & Charges

Defined in `easylyf-om`:

### `FreightTerm` (`com.easylyf.om.order.entity.FreightTerm`)
- `TO_PAY` — Buyer pays transporter directly on delivery; billed freight is `0`.
- `PAID_ON_BILL` — Seller arranges transport and bills `transportCharges` on the order/invoice.
- `SELF_PICKUP` — Buyer collects directly from seller; billed freight is `0`.
- `FREE` — Seller absorbs transport cost; billed freight is `0`.

### `FreightTaxMode` (`com.easylyf.om.company.entity.FreightTaxMode`)
- `COMPOSITE_MAX_ITEM_RATE` — Indian GST Composite Supply (CGST Sec. 8 / 15(2)(c)): transport & labour charges are pre-tax and taxed at the highest GST rate among order items.
- `NONE_POST_TAX` — Non-GST / pure-agent reimbursement: charges are added post-tax after item GST.

## Invoicing & Compliance

- Do **not** label generated PDFs as `TAX INVOICE` until GST portal / e-invoice integration is live in production.
- Keep freight and additional charges separated from product line items on invoices, aligned with standard invoice conventions.
- Only populate HSN codes when 100% certain; leave uncertain items blank for the supplier to maintain.
