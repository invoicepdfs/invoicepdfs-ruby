# InvoicePDFs::InvoiceAttachmentCreateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **file_id** | **String** | The &#x60;id&#x60; of a file already uploaded to this account (starts &#x60;fil_&#x60;). The attachment is a record kept with the document; the file is not added to its PDF or to emails. |  |
| **label** | **String** |  | [optional] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::InvoiceAttachmentCreateRequest.new(
  file_id: fil_01ABC,
  label: null
)
```

