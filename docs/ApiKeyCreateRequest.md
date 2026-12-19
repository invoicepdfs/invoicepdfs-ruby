# InvoicePDFs::ApiKeyCreateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | A label to tell keys apart in lists, up to 128 characters; it grants nothing. Defaults to &#x60;default&#x60;. | [optional][default to &#39;default&#39;] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::ApiKeyCreateRequest.new(
  name: production
)
```

