# InvoicePDFs::DeliverySendRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **to** | **Array&lt;String&gt;** | Recipient email addresses. Not taken from the customer record, so pass the customer&#39;s email here. |  |
| **cc** | **Array&lt;String&gt;** | Addresses to copy. | [optional] |
| **bcc** | **Array&lt;String&gt;** | Addresses to copy unseen. | [optional] |
| **subject** | **String** |  | [optional] |
| **message** | **String** |  | [optional] |
| **attach_pdf** | **Boolean** | Attach the document&#39;s most recent render as a PDF. True needs a render to exist already; false sends the email without one. | [optional][default to true] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::DeliverySendRequest.new(
  to: [&quot;client@example.com&quot;],
  cc: [],
  bcc: [],
  subject: null,
  message: null,
  attach_pdf: null
)
```

