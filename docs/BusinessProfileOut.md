# InvoicePDFs::BusinessProfileOut

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **legal_name** | **String** | Your registered company name. Printed as the seller&#39;s legal name, and as the name too unless &#x60;display_name&#x60; is set. |  |
| **display_name** | **String** |  | [optional] |
| **contact_name** | **String** |  | [optional] |
| **email** | **String** |  | [optional] |
| **phone** | **String** |  | [optional] |
| **website** | **String** |  | [optional] |
| **tax_id** | **String** |  | [optional] |
| **address** | [**StoredPostalAddress**](StoredPostalAddress.md) |  | [optional] |
| **bank_account** | [**InvoiceBankAccountInput**](InvoiceBankAccountInput.md) |  | [optional] |
| **electronic_address** | [**ElectronicAddress**](ElectronicAddress.md) |  | [optional] |
| **default_currency** | **String** |  | [optional] |
| **default_locale** | **String** |  | [optional] |
| **default_timezone** | **String** |  | [optional] |
| **logo_file_id** | **String** |  | [optional] |
| **id** | **String** |  |  |
| **created_at** | **String** |  |  |
| **updated_at** | **String** |  |  |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::BusinessProfileOut.new(
  legal_name: Acme Corp Inc.,
  display_name: null,
  contact_name: null,
  email: null,
  phone: null,
  website: null,
  tax_id: null,
  address: null,
  bank_account: null,
  electronic_address: null,
  default_currency: null,
  default_locale: null,
  default_timezone: null,
  logo_file_id: null,
  id: null,
  created_at: null,
  updated_at: null
)
```

