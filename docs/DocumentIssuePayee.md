# InvoicePDFs::DocumentIssuePayee

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **account_name** | **String** |  | [optional] |
| **bank_name** | **String** |  | [optional] |
| **iban** | **String** |  | [optional] |
| **account_number** | **String** |  | [optional] |
| **routing_number** | **String** |  | [optional] |
| **swift** | **String** |  | [optional] |
| **payment_url** | **String** |  | [optional] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::DocumentIssuePayee.new(
  account_name: null,
  bank_name: null,
  iban: null,
  account_number: null,
  routing_number: null,
  swift: null,
  payment_url: null
)
```

