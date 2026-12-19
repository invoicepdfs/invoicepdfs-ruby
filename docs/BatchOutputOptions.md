# InvoicePDFs::BatchOutputOptions

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **format** | **String** |  | [optional][default to &#39;pdf&#39;] |
| **combine** | **Boolean** | Must be false: combining the PDFs into one file is not supported, and true is refused with 422. Each item is its own PDF in the batch&#39;s ZIP. | [optional][default to false] |
| **archive_format** | **String** |  | [optional][default to &#39;zip&#39;] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::BatchOutputOptions.new(
  format: null,
  combine: null,
  archive_format: null
)
```

