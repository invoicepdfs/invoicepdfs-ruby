# InvoicePDFs::TemplateCreateRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | A name for the template, shown when templates are listed; it is not printed on documents. |  |
| **description** | **String** |  | [optional] |
| **base_template_id** | **String** | The built-in design this template adjusts: &#x60;tpl_modern&#x60; (the default), &#x60;tpl_classic&#x60;, &#x60;tpl_minimal&#x60;, &#x60;tpl_bold&#x60;, &#x60;tpl_compact&#x60; or &#x60;tpl_refined&#x60;. Any other id is refused, and it cannot be changed later. | [optional][default to &#39;tpl_modern&#39;] |
| **config** | [**TemplateConfig**](TemplateConfig.md) |  | [optional] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::TemplateCreateRequest.new(
  name: null,
  description: null,
  base_template_id: null,
  config: null
)
```

