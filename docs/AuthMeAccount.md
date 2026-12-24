# InvoicePDFs::AuthMeAccount

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  |  |
| **name** | **String** |  |  |
| **email** | **String** |  | [optional] |
| **email_verified** | **Boolean** | Whether a Google or password sign-in has shown this account&#39;s email verified. | [optional][default to false] |
| **created_at** | **String** |  |  |
| **plan_id** | **String** |  |  |
| **plan_name** | **String** |  |  |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::AuthMeAccount.new(
  id: null,
  name: null,
  email: null,
  email_verified: null,
  created_at: null,
  plan_id: null,
  plan_name: null
)
```

