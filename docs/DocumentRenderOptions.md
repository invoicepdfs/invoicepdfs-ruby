# InvoicePDFs::DocumentRenderOptions

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | Which design to print with: a built-in template such as &#x60;tpl_graphite&#x60; or &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template. One that does not exist prints with &#x60;tpl_graphite&#x60;, and &#x60;template_id&#x60; in the answer says so. | [optional][default to &#39;tpl_graphite&#39;] |
| **template_version** | **Integer** |  | [optional] |
| **page_size** | **String** | &#x60;LETTER&#x60; or &#x60;A4&#x60;. | [optional][default to &#39;LETTER&#39;] |
| **expires_in** | **Integer** | How long the render stays downloadable, in seconds (1 minute to 7 days). It is also the lifetime of the signature in &#x60;download_url&#x60;, which is why it is bounded: an unbounded value meant an unbounded grant. A value below the floor used to be accepted and produced a render that had already expired. | [optional][default to 3600] |
| **format** | **String** | &#x60;facturx_pdf&#x60; embeds the EN 16931 CII XML in a PDF/A-3, which is what a French or German counterparty means by Factur-X or ZUGFeRD. | [optional][default to &#39;pdf&#39;] |

## Example

```ruby
require 'invoicepdfs'

instance = InvoicePDFs::DocumentRenderOptions.new(
  template_id: null,
  template_version: null,
  page_size: null,
  expires_in: null,
  format: pdf
)
```

