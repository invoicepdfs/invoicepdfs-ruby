# InvoicePDFs::PaymentPatchRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **amount** | **String** | The amount received, as a decimal string in major units such as &#x60;53.10&#x60;. Its currency is always the invoice&#39;s, so none is sent. | [optional] |
| **paid_at** | **Time** | When the payment was received, as an ISO 8601 date-time. Send it in UTC: a UTC offset is dropped rather than converted. | [optional] |
| **method** | **String** |  | [optional] |
| **reference** | **String** |  | [optional] |
| **notes** | **String** |  | [optional] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::PaymentPatchRequest.new(
  amount: null,
  paid_at: null,
  method: null,
  reference: null,
  notes: null
)
```

