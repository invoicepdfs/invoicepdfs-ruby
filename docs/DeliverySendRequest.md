# InvoicePDFs::DeliverySendRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **to** | **Array&lt;String&gt;** | Recipient email addresses. Not taken from the customer record, so pass the customer&#39;s email here. &#x60;to&#x60;, &#x60;cc&#x60; and &#x60;bcc&#x60; together hold at most 10 addresses. |  |
| **cc** | **Array&lt;String&gt;** | Addresses to copy. | [optional] |
| **bcc** | **Array&lt;String&gt;** | Addresses to copy unseen. | [optional] |
| **subject** | **String** |  | [optional] |
| **message** | **String** |  | [optional] |
| **attach_pdf** | **Boolean** | Attach the document&#39;s final PDF: the newest render since it was finalized, or one made now. false sends the email without it. Files attached to the document go with the email either way. | [optional][default to true] |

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

