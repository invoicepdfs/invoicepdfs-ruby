# InvoicePDFs::TemplateVersionsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_template_version**](TemplateVersionsApi.md#create_template_version) | **POST** /api/v1/templates/{template_id}/versions | Create Template Version |
| [**get_template_version**](TemplateVersionsApi.md#get_template_version) | **GET** /api/v1/templates/{template_id}/versions/{version} | Get Template Version |
| [**list_template_versions**](TemplateVersionsApi.md#list_template_versions) | **GET** /api/v1/templates/{template_id}/versions | List Template Versions |
| [**restore_template_version**](TemplateVersionsApi.md#restore_template_version) | **POST** /api/v1/templates/{template_id}/versions/{version}/restore | Restore Template Version |


## create_template_version

> <TemplateVersionResponse> create_template_version(template_id, template_version_create_request)

Create Template Version

Snapshot a template's current configuration as a new version.  A document can pin a version, so a render months later reproduces the design that was live when it was issued rather than today's.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplateVersionsApi.new
template_id = 'template_id_example' # String | The template's `id`: a built-in one such as `tpl_classic`, or the `id` of a custom template you created.
template_version_create_request = InvoicePDFs::TemplateVersionCreateRequest.new # TemplateVersionCreateRequest | 

begin
  # Create Template Version
  result = api_instance.create_template_version(template_id, template_version_create_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplateVersionsApi->create_template_version: #{e}"
end
```

#### Using the create_template_version_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TemplateVersionResponse>, Integer, Hash)> create_template_version_with_http_info(template_id, template_version_create_request)

```ruby
begin
  # Create Template Version
  data, status_code, headers = api_instance.create_template_version_with_http_info(template_id, template_version_create_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TemplateVersionResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplateVersionsApi->create_template_version_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_classic&#x60;, or the &#x60;id&#x60; of a custom template you created. |  |
| **template_version_create_request** | [**TemplateVersionCreateRequest**](TemplateVersionCreateRequest.md) |  |  |

### Return type

[**TemplateVersionResponse**](TemplateVersionResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_template_version

> <TemplateVersionResponse> get_template_version(template_id, version)

Get Template Version

One version's stored configuration.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplateVersionsApi.new
template_id = 'template_id_example' # String | The template's `id`: a built-in one such as `tpl_classic`, or the `id` of a custom template you created.
version = 56 # Integer | The template version's number, from the template's version list.

begin
  # Get Template Version
  result = api_instance.get_template_version(template_id, version)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplateVersionsApi->get_template_version: #{e}"
end
```

#### Using the get_template_version_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TemplateVersionResponse>, Integer, Hash)> get_template_version_with_http_info(template_id, version)

```ruby
begin
  # Get Template Version
  data, status_code, headers = api_instance.get_template_version_with_http_info(template_id, version)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TemplateVersionResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplateVersionsApi->get_template_version_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_classic&#x60;, or the &#x60;id&#x60; of a custom template you created. |  |
| **version** | **Integer** | The template version&#39;s number, from the template&#39;s version list. |  |

### Return type

[**TemplateVersionResponse**](TemplateVersionResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_template_versions

> <TemplateVersionsListResponse> list_template_versions(template_id)

List Template Versions

Every published version of a custom template, newest first.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplateVersionsApi.new
template_id = 'template_id_example' # String | The template's `id`: a built-in one such as `tpl_classic`, or the `id` of a custom template you created.

begin
  # List Template Versions
  result = api_instance.list_template_versions(template_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplateVersionsApi->list_template_versions: #{e}"
end
```

#### Using the list_template_versions_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TemplateVersionsListResponse>, Integer, Hash)> list_template_versions_with_http_info(template_id)

```ruby
begin
  # List Template Versions
  data, status_code, headers = api_instance.list_template_versions_with_http_info(template_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TemplateVersionsListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplateVersionsApi->list_template_versions_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_classic&#x60;, or the &#x60;id&#x60; of a custom template you created. |  |

### Return type

[**TemplateVersionsListResponse**](TemplateVersionsListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## restore_template_version

> <TemplateVersionResponse> restore_template_version(template_id, version)

Restore Template Version

Put a template back to the config a version recorded.  The template moves; the version does not. Restoring v1 over v3's config does not delete v3 or renumber anything — the next snapshot is v4, and the history stays a record of what happened rather than a record of the last decision. Take a version first if the config being replaced is worth keeping.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TemplateVersionsApi.new
template_id = 'template_id_example' # String | The template's `id`: a built-in one such as `tpl_classic`, or the `id` of a custom template you created.
version = 56 # Integer | The template version's number, from the template's version list.

begin
  # Restore Template Version
  result = api_instance.restore_template_version(template_id, version)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplateVersionsApi->restore_template_version: #{e}"
end
```

#### Using the restore_template_version_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TemplateVersionResponse>, Integer, Hash)> restore_template_version_with_http_info(template_id, version)

```ruby
begin
  # Restore Template Version
  data, status_code, headers = api_instance.restore_template_version_with_http_info(template_id, version)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TemplateVersionResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TemplateVersionsApi->restore_template_version_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **template_id** | **String** | The template&#39;s &#x60;id&#x60;: a built-in one such as &#x60;tpl_classic&#x60;, or the &#x60;id&#x60; of a custom template you created. |  |
| **version** | **Integer** | The template version&#39;s number, from the template&#39;s version list. |  |

### Return type

[**TemplateVersionResponse**](TemplateVersionResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

