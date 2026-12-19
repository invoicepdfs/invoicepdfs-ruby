# InvoicePDFs::WebhookEndpointCreatedOut

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **url** | **String** |  |  |
| **description** | **String** |  | [optional] |
| **events** | **Array&lt;String&gt;** |  |  |
| **is_active** | **Boolean** |  |  |
| **created_at** | **String** |  |  |
| **updated_at** | **String** |  |  |
| **secret** | **String** |  |  |
| **secret_delivery** | **String** | Where the signing secret is: &#x60;response&#x60; — in &#x60;secret&#x60;, above; &#x60;dashboard&#x60; — withheld from a connector sign-in, and shown by rotating the secret on the dashboard&#39;s Webhooks page; &#x60;api_key&#x60; — withheld, and obtained by rotating it with an API key. | [optional][default to &#39;response&#39;] |
| **secret_note** | **String** |  | [optional] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::WebhookEndpointCreatedOut.new(
  id: null,
  url: null,
  description: null,
  events: null,
  is_active: null,
  created_at: null,
  updated_at: null,
  secret: null,
  secret_delivery: null,
  secret_note: null
)
```

