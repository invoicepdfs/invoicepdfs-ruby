# InvoicePDFs::CalculationBreakdown

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **subtotal** | [**Money**](Money.md) |  |  |
| **discount_total** | [**Money**](Money.md) |  |  |
| **document_discount_total** | [**Money**](Money.md) |  | [optional] |
| **tax_total** | [**Money**](Money.md) |  |  |
| **shipping_total** | [**Money**](Money.md) |  |  |
| **total** | [**Money**](Money.md) |  |  |
| **gross_subtotal** | [**Money**](Money.md) |  | [optional] |
| **printed_discount_total** | [**Money**](Money.md) |  | [optional] |
| **exclusive_tax_total** | [**Money**](Money.md) |  | [optional] |
| **inclusive_tax_total** | [**Money**](Money.md) |  | [optional] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::CalculationBreakdown.new(
  subtotal: null,
  discount_total: null,
  document_discount_total: null,
  tax_total: null,
  shipping_total: null,
  total: null,
  gross_subtotal: null,
  printed_discount_total: null,
  exclusive_tax_total: null,
  inclusive_tax_total: null
)
```

