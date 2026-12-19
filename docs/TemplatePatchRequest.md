# InvoicePDFs::TemplatePatchRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | A name for the template, shown when templates are listed; it is not printed on documents. | [optional] |
| **description** | **String** |  | [optional] |
| **config** | [**TemplateConfig**](TemplateConfig.md) |  | [optional] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::TemplatePatchRequest.new(
  name: null,
  description: null,
  config: null
)
```

