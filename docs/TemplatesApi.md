# InvoicePDFs::TemplatesApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_template**](TemplatesApi.md#create_template) | **POST** /api/v1/templates/custom | Create Template |
| [**delete_template**](TemplatesApi.md#delete_template) | **DELETE** /api/v1/templates/custom/{template_id} | Delete Template |
| [**duplicate_template**](TemplatesApi.md#duplicate_template) | **POST** /api/v1/templates/custom/{template_id}/duplicate | Duplicate Template |
| [**get_builtin_template**](TemplatesApi.md#get_builtin_template) | **GET** /api/v1/templates/builtin/{template_id} | Get Builtin Template |
| [**get_custom_template**](TemplatesApi.md#get_custom_template) | **GET** /api/v1/templates/custom/{template_id} | Get Custom Template |
| [**get_template**](TemplatesApi.md#get_template) | **GET** /api/v1/templates/{template_id} | Get Template |
| [**get_template_preview**](TemplatesApi.md#get_template_preview) | **GET** /api/v1/templates/{template_id}/preview | Get Template Preview |
| [**list_custom_templates**](TemplatesApi.md#list_custom_templates) | **GET** /api/v1/templates/custom | List Custom Templates |
| [**list_templates**](TemplatesApi.md#list_templates) | **GET** /api/v1/templates | List Templates |
| [**preview_template**](TemplatesApi.md#preview_template) | **POST** /api/v1/templates/{template_id}/preview | Preview Template |
| [**publish_template**](TemplatesApi.md#publish_template) | **POST** /api/v1/templates/custom/{template_id}/publish | Publish Template |
| [**update_template**](TemplatesApi.md#update_template) | **PATCH** /api/v1/templates/custom/{template_id} | Update Template |


## create_template

> <CustomTemplateResponse> create_template(template_create_request)

Create Template

Design a template of your own, starting as a `draft`.  A custom template is a built-in plus your own configuration — it does not replace the layout, it adjusts it. Drafts can be rendered while you iterate; publish it when you want a version pinned.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplatesApi.new
template_create_request = InvoicePDFs::TemplateCreateRequest.new({name: 'name_example'}) # TemplateCreateRequest | 

begin
  # Create Template
  result = api_instance.create_template(template_create_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->create_template: #{e}"
end
```

#### Using the create_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomTemplateResponse>, Integer, Hash)> create_template_with_http_info(template_create_request)

```ruby
begin
  # Create Template
  data, status_code, headers = api_instance.create_template_with_http_info(template_create_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomTemplateResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->create_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_create_request** | [**TemplateCreateRequest**](TemplateCreateRequest.md) |  |  |

### Return type

[**CustomTemplateResponse**](CustomTemplateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_template

> delete_template(template_id)

Delete Template

Remove a custom template.  `409` while a document already issued prints with it, so that document keeps its look. Drafts that use it change to the default template, and so does whatever a recurring schedule or batch that names it creates next.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplatesApi.new
template_id = 'template_id_example' # String | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.

begin
  # Delete Template
  api_instance.delete_template(template_id)
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->delete_template: #{e}"
end
```

#### Using the delete_template_with_http_info variant

This returns an Array which contains the response data (`nil` in this case), status code and headers.

> <Array(nil, Integer, Hash)> delete_template_with_http_info(template_id)

```ruby
begin
  # Delete Template
  data, status_code, headers = api_instance.delete_template_with_http_info(template_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => nil
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->delete_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. |  |

### Return type

nil (empty response body)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## duplicate_template

> <CustomTemplateResponse> duplicate_template(template_id)

Duplicate Template

Copy a custom template into a new `draft`, to change without affecting the original.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplatesApi.new
template_id = 'template_id_example' # String | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.

begin
  # Duplicate Template
  result = api_instance.duplicate_template(template_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->duplicate_template: #{e}"
end
```

#### Using the duplicate_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomTemplateResponse>, Integer, Hash)> duplicate_template_with_http_info(template_id)

```ruby
begin
  # Duplicate Template
  data, status_code, headers = api_instance.duplicate_template_with_http_info(template_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomTemplateResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->duplicate_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. |  |

### Return type

[**CustomTemplateResponse**](CustomTemplateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_builtin_template

> <TemplateDetailResponse> get_builtin_template(template_id)

Get Builtin Template

One built-in template: what it looks like and every setting it uses.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplatesApi.new
template_id = 'template_id_example' # String | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.

begin
  # Get Builtin Template
  result = api_instance.get_builtin_template(template_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->get_builtin_template: #{e}"
end
```

#### Using the get_builtin_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TemplateDetailResponse>, Integer, Hash)> get_builtin_template_with_http_info(template_id)

```ruby
begin
  # Get Builtin Template
  data, status_code, headers = api_instance.get_builtin_template_with_http_info(template_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TemplateDetailResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->get_builtin_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. |  |

### Return type

[**TemplateDetailResponse**](TemplateDetailResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_custom_template

> <CustomTemplateResponse> get_custom_template(template_id)

Get Custom Template

One of this account's templates.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplatesApi.new
template_id = 'template_id_example' # String | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.

begin
  # Get Custom Template
  result = api_instance.get_custom_template(template_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->get_custom_template: #{e}"
end
```

#### Using the get_custom_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomTemplateResponse>, Integer, Hash)> get_custom_template_with_http_info(template_id)

```ruby
begin
  # Get Custom Template
  data, status_code, headers = api_instance.get_custom_template_with_http_info(template_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomTemplateResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->get_custom_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. |  |

### Return type

[**CustomTemplateResponse**](CustomTemplateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_template

> <TemplateDetailResponse> get_template(template_id)

Get Template

One built-in template: what it looks like and every setting it uses.  `data.config` holds the settings. To make a design of your own from it, call `create_template` with this `template_id` as `base_template_id` and only the settings to change in `config`.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplatesApi.new
template_id = 'template_id_example' # String | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.

begin
  # Get Template
  result = api_instance.get_template(template_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->get_template: #{e}"
end
```

#### Using the get_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TemplateDetailResponse>, Integer, Hash)> get_template_with_http_info(template_id)

```ruby
begin
  # Get Template
  data, status_code, headers = api_instance.get_template_with_http_info(template_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TemplateDetailResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->get_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. |  |

### Return type

[**TemplateDetailResponse**](TemplateDetailResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_template_preview

> File get_template_preview(template_id)

Get Template Preview

See a template, built-in or your own: a picture of a sample invoice printed in it.  This is free: it uses no render. Look at a template of your own after creating or changing it, to check the result. To see a design with your own data, use `preview_template`, which does use a render.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplatesApi.new
template_id = 'template_id_example' # String | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.

begin
  # Get Template Preview
  result = api_instance.get_template_preview(template_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->get_template_preview: #{e}"
end
```

#### Using the get_template_preview_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> get_template_preview_with_http_info(template_id)

```ruby
begin
  # Get Template Preview
  data, status_code, headers = api_instance.get_template_preview_with_http_info(template_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->get_template_preview_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. |  |

### Return type

**File**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: image/webp, application/json


## list_custom_templates

> <CustomTemplatesListResponse> list_custom_templates(opts)

List Custom Templates

Templates this account has designed, newest first. Cursor-paginated.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplatesApi.new
opts = {
  limit: 56, # Integer | How many items to return in this page. Fewer come back on the last page.
  cursor: 'cursor_example' # String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
}

begin
  # List Custom Templates
  result = api_instance.list_custom_templates(opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->list_custom_templates: #{e}"
end
```

#### Using the list_custom_templates_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomTemplatesListResponse>, Integer, Hash)> list_custom_templates_with_http_info(opts)

```ruby
begin
  # List Custom Templates
  data, status_code, headers = api_instance.list_custom_templates_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomTemplatesListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->list_custom_templates_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 50] |
| **cursor** | **String** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |

### Return type

[**CustomTemplatesListResponse**](CustomTemplatesListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_templates

> <TemplatesListResponse> list_templates(opts)

List Templates

List the built-in designs every account can render with.  Use it to find a valid template id before rendering — the `template_id` of `create_document_render` or `template.id` of `render_document`. There are almost 200, so narrow them with `search`, `category` or `color`, and offer the user a few. `get_template_preview` shows what one looks like. Your own designs are listed separately by `list_custom_templates`.  Returns `data`, each design with its `template_id` (such as `tpl_graphite`), `name`, a one-line `description`, `colors`, `tags` and a public `preview_url` to show the user. `pagination.has_more` says whether `limit` left some out.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplatesApi.new
opts = {
  search: 'search_example', # String | Words the design must match, all of them, in its name, description, colours or tags, such as `navy serif` or `striped rows`.
  category: 'basic', # String | `basic` (plain, on white paper) or `colorful`.
  color: 'black', # String | A colour the design shows.
  limit: 56 # Integer | The most to return. All of them by default.
}

begin
  # List Templates
  result = api_instance.list_templates(opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->list_templates: #{e}"
end
```

#### Using the list_templates_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TemplatesListResponse>, Integer, Hash)> list_templates_with_http_info(opts)

```ruby
begin
  # List Templates
  data, status_code, headers = api_instance.list_templates_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TemplatesListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->list_templates_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **search** | **String** | Words the design must match, all of them, in its name, description, colours or tags, such as &#x60;navy serif&#x60; or &#x60;striped rows&#x60;. | [optional] |
| **category** | **String** | &#x60;basic&#x60; (plain, on white paper) or &#x60;colorful&#x60;. | [optional] |
| **color** | **String** | A colour the design shows. | [optional] |
| **limit** | **Integer** | The most to return. All of them by default. | [optional] |

### Return type

[**TemplatesListResponse**](TemplatesListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## preview_template

> <RenderResponse> preview_template(template_id, document_render_request, opts)

Preview Template

Render a template against sample data to see how it looks.  **This is a real render**: it counts against the monthly quota and is metered like any other, because it does the same work. Use it to check a design, not as a way to render documents.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplatesApi.new
template_id = 'template_id_example' # String | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.
document_render_request = InvoicePDFs::DocumentRenderRequest.new({data: InvoicePDFs::DocumentInvoiceDataInput.new({invoice_number: 'INV-2026-001', issue_date: Date.parse('Mon Jul 20 00:00:00 UTC 2026'), currency: 'USD', seller: InvoicePDFs::DocumentPartyInput.new({name: 'Acme Corp'}), buyer: InvoicePDFs::DocumentPartyInput.new({name: 'Acme Corp'}), line_items: [InvoicePDFs::DocumentLineItemInput.new({name: 'Web Development', quantity: '2', unit_price: '150.00'})]}), template: InvoicePDFs::DocumentTemplateRef.new({id: 'tpl_graphite'})}) # DocumentRenderRequest | 
opts = {
  version: 56, # Integer | Preview the config this version recorded rather than the template's current config. Only a custom (`ctpl_`) template has versions.
  idempotency_key: 'idempotency_key_example' # String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
}

begin
  # Preview Template
  result = api_instance.preview_template(template_id, document_render_request, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->preview_template: #{e}"
end
```

#### Using the preview_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<RenderResponse>, Integer, Hash)> preview_template_with_http_info(template_id, document_render_request, opts)

```ruby
begin
  # Preview Template
  data, status_code, headers = api_instance.preview_template_with_http_info(template_id, document_render_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <RenderResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->preview_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. |  |
| **document_render_request** | [**DocumentRenderRequest**](DocumentRenderRequest.md) |  |  |
| **version** | **Integer** | Preview the config this version recorded rather than the template&#39;s current config. Only a custom (&#x60;ctpl_&#x60;) template has versions. | [optional] |
| **idempotency_key** | **String** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**RenderResponse**](RenderResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/pdf


## publish_template

> <CustomTemplateResponse> publish_template(template_id)

Publish Template

Mark a custom template `published`.  `409` if it is published already. Publishing is what makes a version pinnable, so a document rendered months from now can still be reproduced.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplatesApi.new
template_id = 'template_id_example' # String | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.

begin
  # Publish Template
  result = api_instance.publish_template(template_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->publish_template: #{e}"
end
```

#### Using the publish_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomTemplateResponse>, Integer, Hash)> publish_template_with_http_info(template_id)

```ruby
begin
  # Publish Template
  data, status_code, headers = api_instance.publish_template_with_http_info(template_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomTemplateResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->publish_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. |  |

### Return type

[**CustomTemplateResponse**](CustomTemplateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_template

> <CustomTemplateResponse> update_template(template_id, template_patch_request)

Update Template

Change a custom template. Only the fields you send are changed.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplatesApi.new
template_id = 'template_id_example' # String | The template's `id`: a built-in one such as `tpl_orbit`, or the `id` of a custom template you created.
template_patch_request = InvoicePDFs::TemplatePatchRequest.new # TemplatePatchRequest | 

begin
  # Update Template
  result = api_instance.update_template(template_id, template_patch_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->update_template: #{e}"
end
```

#### Using the update_template_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomTemplateResponse>, Integer, Hash)> update_template_with_http_info(template_id, template_patch_request)

```ruby
begin
  # Update Template
  data, status_code, headers = api_instance.update_template_with_http_info(template_id, template_patch_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomTemplateResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplatesApi->update_template_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_orbit&#x60;, or the &#x60;id&#x60; of a custom template you created. |  |
| **template_patch_request** | [**TemplatePatchRequest**](TemplatePatchRequest.md) |  |  |

### Return type

[**CustomTemplateResponse**](CustomTemplateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

