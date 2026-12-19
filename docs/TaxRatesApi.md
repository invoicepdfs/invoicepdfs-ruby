# InvoicePDFs::TaxRatesApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_tax_rate**](TaxRatesApi.md#create_tax_rate) | **POST** /api/v1/tax-rates | Create Tax Rate |
| [**delete_tax_rate**](TaxRatesApi.md#delete_tax_rate) | **DELETE** /api/v1/tax-rates/{tax_rate_id} | Delete Tax Rate |
| [**get_tax_rate**](TaxRatesApi.md#get_tax_rate) | **GET** /api/v1/tax-rates/{tax_rate_id} | Get Tax Rate |
| [**list_tax_rates**](TaxRatesApi.md#list_tax_rates) | **GET** /api/v1/tax-rates | List Tax Rates |
| [**update_tax_rate**](TaxRatesApi.md#update_tax_rate) | **PATCH** /api/v1/tax-rates/{tax_rate_id} | Update Tax Rate |


## create_tax_rate

> <TaxRateResponse> create_tax_rate(tax_rate_create_request)

Create Tax Rate

Store a reusable tax rate.  `inclusive` decides whether the rate is already inside the unit price or added to it — the difference is the total, so it is worth being sure. The tax `category` travels with the rate into e-invoicing XML.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TaxRatesApi.new
tax_rate_create_request = InvoicePDFs::TaxRateCreateRequest.new({name: 'California sales tax', rate: '8.375'}) # TaxRateCreateRequest | 

begin
  # Create Tax Rate
  result = api_instance.create_tax_rate(tax_rate_create_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TaxRatesApi->create_tax_rate: #{e}"
end
```

#### Using the create_tax_rate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxRateResponse>, Integer, Hash)> create_tax_rate_with_http_info(tax_rate_create_request)

```ruby
begin
  # Create Tax Rate
  data, status_code, headers = api_instance.create_tax_rate_with_http_info(tax_rate_create_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxRateResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TaxRatesApi->create_tax_rate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tax_rate_create_request** | [**TaxRateCreateRequest**](TaxRateCreateRequest.md) |  |  |

### Return type

[**TaxRateResponse**](TaxRateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_tax_rate

> <SimpleBoolResponse> delete_tax_rate(tax_rate_id)

Delete Tax Rate

Remove a stored tax rate. Documents already issued are unaffected.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TaxRatesApi.new
tax_rate_id = 'tax_rate_id_example' # String | The tax rate's `id`, as returned when it was created or listed.

begin
  # Delete Tax Rate
  result = api_instance.delete_tax_rate(tax_rate_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TaxRatesApi->delete_tax_rate: #{e}"
end
```

#### Using the delete_tax_rate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SimpleBoolResponse>, Integer, Hash)> delete_tax_rate_with_http_info(tax_rate_id)

```ruby
begin
  # Delete Tax Rate
  data, status_code, headers = api_instance.delete_tax_rate_with_http_info(tax_rate_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SimpleBoolResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TaxRatesApi->delete_tax_rate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tax_rate_id** | **String** | The tax rate&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**SimpleBoolResponse**](SimpleBoolResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_tax_rate

> <TaxRateResponse> get_tax_rate(tax_rate_id)

Get Tax Rate

One stored tax rate.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TaxRatesApi.new
tax_rate_id = 'tax_rate_id_example' # String | The tax rate's `id`, as returned when it was created or listed.

begin
  # Get Tax Rate
  result = api_instance.get_tax_rate(tax_rate_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TaxRatesApi->get_tax_rate: #{e}"
end
```

#### Using the get_tax_rate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxRateResponse>, Integer, Hash)> get_tax_rate_with_http_info(tax_rate_id)

```ruby
begin
  # Get Tax Rate
  data, status_code, headers = api_instance.get_tax_rate_with_http_info(tax_rate_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxRateResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TaxRatesApi->get_tax_rate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tax_rate_id** | **String** | The tax rate&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**TaxRateResponse**](TaxRateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_tax_rates

> <TaxRatesListResponse> list_tax_rates(opts)

List Tax Rates

Named tax rates you can apply by reference, newest first.  A convenience, not a requirement: a line item can state its rate inline instead. Storing one means a rate change is made in a single place.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TaxRatesApi.new
opts = {
  limit: 56, # Integer | How many items to return in this page. Fewer come back on the last page.
  cursor: 'cursor_example', # String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
  search: 'search_example' # String | Only tax rates whose name or jurisdiction contains this text, ignoring case — `vat` finds `UK VAT 20%`. Omit it to list every rate.
}

begin
  # List Tax Rates
  result = api_instance.list_tax_rates(opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TaxRatesApi->list_tax_rates: #{e}"
end
```

#### Using the list_tax_rates_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxRatesListResponse>, Integer, Hash)> list_tax_rates_with_http_info(opts)

```ruby
begin
  # List Tax Rates
  data, status_code, headers = api_instance.list_tax_rates_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxRatesListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TaxRatesApi->list_tax_rates_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 50] |
| **cursor** | **String** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |
| **search** | **String** | Only tax rates whose name or jurisdiction contains this text, ignoring case — &#x60;vat&#x60; finds &#x60;UK VAT 20%&#x60;. Omit it to list every rate. | [optional] |

### Return type

[**TaxRatesListResponse**](TaxRatesListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_tax_rate

> <TaxRateResponse> update_tax_rate(tax_rate_id, tax_rate_patch_request)

Update Tax Rate

Change a stored tax rate.  Documents already issued keep the rate they were calculated with. This affects future documents only.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::TaxRatesApi.new
tax_rate_id = 'tax_rate_id_example' # String | The tax rate's `id`, as returned when it was created or listed.
tax_rate_patch_request = InvoicePDFs::TaxRatePatchRequest.new # TaxRatePatchRequest | 

begin
  # Update Tax Rate
  result = api_instance.update_tax_rate(tax_rate_id, tax_rate_patch_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TaxRatesApi->update_tax_rate: #{e}"
end
```

#### Using the update_tax_rate_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TaxRateResponse>, Integer, Hash)> update_tax_rate_with_http_info(tax_rate_id, tax_rate_patch_request)

```ruby
begin
  # Update Tax Rate
  data, status_code, headers = api_instance.update_tax_rate_with_http_info(tax_rate_id, tax_rate_patch_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TaxRateResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling TaxRatesApi->update_tax_rate_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **tax_rate_id** | **String** | The tax rate&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **tax_rate_patch_request** | [**TaxRatePatchRequest**](TaxRatePatchRequest.md) |  |  |

### Return type

[**TaxRateResponse**](TaxRateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

