# InvoicePDFs::DocumentOut

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **document_type** | **String** |  |  |
| **number** | **String** |  |  |
| **status** | [**DocumentStatus**](DocumentStatus.md) |  |  |
| **issue_date** | **Date** |  |  |
| **due_date** | **Date** |  | [optional] |
| **currency** | **String** |  |  |
| **locale** | **String** |  | [optional] |
| **business_profile_id** | **String** |  |  |
| **customer_id** | **String** |  |  |
| **source_document_id** | **String** |  | [optional] |
| **reason** | **String** |  | [optional] |
| **template_id** | **String** | The design it prints with. |  |
| **template_version** | **Integer** |  | [optional] |
| **data** | **Hash&lt;String, Object&gt;** | The document&#39;s content, in the shape &#x60;data&#x60; takes on the stateless endpoints such as &#x60;POST /documents/calculate&#x60; and &#x60;POST /documents/validate-compliance&#x60;, so it can be sent to them as is. Its state is on the document itself: &#x60;status&#x60;, &#x60;locale&#x60;, &#x60;source_document_id&#x60;. |  |
| **totals** | [**InvoiceTotalsOut**](InvoiceTotalsOut.md) |  |  |
| **created_at** | **String** |  |  |
| **updated_at** | **String** |  |  |
| **finalized_at** | **String** |  | [optional] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::DocumentOut.new(
  id: null,
  document_type: null,
  number: null,
  status: null,
  issue_date: null,
  due_date: null,
  currency: null,
  locale: null,
  business_profile_id: null,
  customer_id: null,
  source_document_id: null,
  reason: null,
  template_id: null,
  template_version: null,
  data: null,
  totals: null,
  created_at: null,
  updated_at: null,
  finalized_at: null
)
```

