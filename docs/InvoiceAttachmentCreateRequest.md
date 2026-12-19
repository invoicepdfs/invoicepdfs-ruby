# InvoicePDFs::InvoiceAttachmentCreateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **file_id** | **String** | The &#x60;id&#x60; of a file already uploaded to this account (starts &#x60;fil_&#x60;). The file is attached to every email the document is sent in, after the PDF, as it is when the email goes out. It is not added to the PDF itself. A document&#39;s attachments may total at most 20 MB, or sending it is refused with 422. |  |
| **label** | **String** |  | [optional] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::InvoiceAttachmentCreateRequest.new(
  file_id: fil_01ABC,
  label: null
)
```

