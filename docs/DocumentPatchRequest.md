# InvoicePDFs::DocumentPatchRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **number** | **String** |  | [optional] |
| **document_type** | **String** |  | [optional] |
| **issue_date** | **Date** |  | [optional] |
| **due_date** | **Date** |  | [optional] |
| **currency** | **String** |  | [optional] |
| **locale** | **String** |  | [optional] |
| **business_profile_id** | **String** |  | [optional] |
| **customer_id** | **String** |  | [optional] |
| **source_document_id** | **String** |  | [optional] |
| **reason** | **String** |  | [optional] |
| **ship_to** | [**PostalAddress**](PostalAddress.md) |  | [optional] |
| **buyer_reference** | **String** |  | [optional] |
| **tax_scheme** | **String** |  | [optional] |
| **delivery_date** | **Date** |  | [optional] |
| **line_items** | [**Array&lt;StandardLineItemInput&gt;**](StandardLineItemInput.md) |  | [optional] |
| **discounts** | [**Array&lt;LineItemDiscountInput&gt;**](LineItemDiscountInput.md) |  | [optional] |
| **shipping** | [**InvoiceShippingInput**](InvoiceShippingInput.md) |  | [optional] |
| **notes** | [**Array&lt;InvoiceNoteInput&gt;**](InvoiceNoteInput.md) |  | [optional] |
| **terms** | [**Array&lt;InvoiceTermInput&gt;**](InvoiceTermInput.md) |  | [optional] |
| **custom_fields** | [**Array&lt;InvoiceCustomFieldInput&gt;**](InvoiceCustomFieldInput.md) |  | [optional] |
| **payment** | [**InvoicePaymentInput**](InvoicePaymentInput.md) |  | [optional] |
| **branding** | [**InvoiceBrandingInput**](InvoiceBrandingInput.md) |  | [optional] |
| **template_id** | **String** |  | [optional] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::DocumentPatchRequest.new(
  number: null,
  document_type: null,
  issue_date: null,
  due_date: null,
  currency: null,
  locale: null,
  business_profile_id: null,
  customer_id: null,
  source_document_id: null,
  reason: null,
  ship_to: null,
  buyer_reference: null,
  tax_scheme: null,
  delivery_date: null,
  line_items: null,
  discounts: null,
  shipping: null,
  notes: null,
  terms: null,
  custom_fields: null,
  payment: null,
  branding: null,
  template_id: null
)
```

