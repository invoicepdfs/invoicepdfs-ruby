# InvoicePDFs::CustomerOut

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | The customer&#39;s name as it prints on documents: a person or a company. |  |
| **contact_name** | **String** |  | [optional] |
| **email** | **String** |  | [optional] |
| **phone** | **String** |  | [optional] |
| **tax_id** | **String** |  | [optional] |
| **billing_address** | [**StoredPostalAddress**](StoredPostalAddress.md) |  | [optional] |
| **shipping_address** | [**StoredPostalAddress**](StoredPostalAddress.md) |  | [optional] |
| **electronic_address** | [**ElectronicAddress**](ElectronicAddress.md) |  | [optional] |
| **metadata** | **Hash&lt;String, Object&gt;** |  | [optional] |
| **id** | **String** |  |  |
| **created_at** | **String** |  |  |
| **updated_at** | **String** |  |  |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::CustomerOut.new(
  name: Jane Smith,
  contact_name: null,
  email: null,
  phone: null,
  tax_id: null,
  billing_address: null,
  shipping_address: null,
  electronic_address: null,
  metadata: null,
  id: null,
  created_at: null,
  updated_at: null
)
```

