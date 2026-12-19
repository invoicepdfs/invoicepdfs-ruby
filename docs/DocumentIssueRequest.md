# InvoicePDFs::DocumentIssueRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **email** | [**DeliveryEmail**](DeliveryEmail.md) |  |  |
| **render** | [**DocumentRenderOptions**](DocumentRenderOptions.md) |  | [optional] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::DocumentIssueRequest.new(
  email: null,
  render: null
)
```

