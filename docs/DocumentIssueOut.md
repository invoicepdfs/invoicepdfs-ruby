# InvoicePDFs::DocumentIssueOut

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document** | [**DocumentOut**](DocumentOut.md) |  |  |
| **render** | [**RenderOut**](RenderOut.md) |  |  |
| **delivery** | [**DeliveryOut**](DeliveryOut.md) |  | [optional] |
| **emailed** | **Boolean** | True only when an email was queued by this call. |  |
| **payee** | [**DocumentIssuePayee**](DocumentIssuePayee.md) |  | [optional] |
| **steps** | [**Array&lt;DocumentIssueStep&gt;**](DocumentIssueStep.md) |  |  |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::DocumentIssueOut.new(
  document: null,
  render: null,
  delivery: null,
  emailed: null,
  payee: null,
  steps: null
)
```

