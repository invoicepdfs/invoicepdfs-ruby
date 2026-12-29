# InvoicePDFs::TemplateDetail

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** |  |  |
| **name** | **String** |  |  |
| **description** | **String** | What the design looks like, in one line. |  |
| **category** | **String** | &#x60;basic&#x60; is plain on white paper; &#x60;colorful&#x60; has tinted paper or filled areas. |  |
| **colors** | **Array&lt;String&gt;** | The colours it shows, the main one first. |  |
| **tags** | **Array&lt;String&gt;** | Its typeface and layout, such as &#x60;serif&#x60;, &#x60;striped rows&#x60; or &#x60;side column&#x60;. |  |
| **preview_url** | **String** | A picture of a sample invoice in this design (WebP, 1000 pixels wide). Public. |  |
| **thumbnail_url** | **String** | The same picture, 400 pixels wide. Public. |  |
| **document_type** | **String** |  | [optional][default to &#39;invoice&#39;] |
| **engine** | **String** |  | [optional][default to &#39;html-css&#39;] |
| **config** | [**TemplateConfig**](TemplateConfig.md) |  |  |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::TemplateDetail.new(
  template_id: null,
  name: null,
  description: null,
  category: null,
  colors: null,
  tags: null,
  preview_url: null,
  thumbnail_url: null,
  document_type: null,
  engine: null,
  config: null
)
```

