# InvoicePDFs::InvoiceTotalsOut

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **gross_subtotal** | [**MoneyOut**](MoneyOut.md) |  | [optional] |
| **subtotal** | [**MoneyOut**](MoneyOut.md) |  |  |
| **discount_total** | [**MoneyOut**](MoneyOut.md) |  |  |
| **document_discount_total** | [**MoneyOut**](MoneyOut.md) |  | [optional] |
| **tax_total** | [**MoneyOut**](MoneyOut.md) |  |  |
| **shipping_total** | [**MoneyOut**](MoneyOut.md) |  |  |
| **total** | [**MoneyOut**](MoneyOut.md) |  |  |
| **recomputed_total** | [**MoneyOut**](MoneyOut.md) |  | [optional] |
| **totals_drift** | [**MoneyOut**](MoneyOut.md) |  | [optional] |
| **printed_discount_total** | [**MoneyOut**](MoneyOut.md) |  | [optional] |
| **exclusive_tax_total** | [**MoneyOut**](MoneyOut.md) |  | [optional] |
| **inclusive_tax_total** | [**MoneyOut**](MoneyOut.md) |  | [optional] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::InvoiceTotalsOut.new(
  gross_subtotal: null,
  subtotal: null,
  discount_total: null,
  document_discount_total: null,
  tax_total: null,
  shipping_total: null,
  total: null,
  recomputed_total: null,
  totals_drift: null,
  printed_discount_total: null,
  exclusive_tax_total: null,
  inclusive_tax_total: null
)
```

