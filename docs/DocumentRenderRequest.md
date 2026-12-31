# InvoicePDFs::DocumentRenderRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_type** | **String** | Which kind of document: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. Types differ in title and labels, not in the shape of &#x60;data&#x60;. | [optional][default to &#39;invoice&#39;] |
| **schema_version** | **String** | Accepted for compatibility and changes nothing: &#x60;1.0&#x60; is the only version. | [optional][default to &#39;1.0&#39;] |
| **data** | [**DocumentInvoiceDataInput**](DocumentInvoiceDataInput.md) |  |  |
| **template** | [**DocumentTemplateRef**](DocumentTemplateRef.md) |  |  |
| **output** | [**DocumentOutputOptions**](DocumentOutputOptions.md) |  | [optional] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::DocumentRenderRequest.new(
  document_type: null,
  schema_version: null,
  data: null,
  template: null,
  output: null
)
```

