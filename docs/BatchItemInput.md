# InvoicePDFs::BatchItemInput

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **external_id** | **String** |  | [optional] |
| **document_type** | **String** |  | [optional][default to &#39;invoice&#39;] |
| **data** | **Hash&lt;String, Object&gt;** | The whole document inline, the same object &#x60;data&#x60; is when rendering one document: &#x60;invoice_number&#x60;, &#x60;issue_date&#x60;, &#x60;currency&#x60;, the &#x60;seller&#x60; and &#x60;buyer&#x60;, and &#x60;line_items&#x60;. Checked when the batch is submitted; an invalid item refuses the whole batch with 422. |  |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::BatchItemInput.new(
  external_id: null,
  document_type: null,
  data: null
)
```

