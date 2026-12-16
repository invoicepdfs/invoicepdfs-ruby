# InvoicePDFs::LogsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**list_logs**](LogsApi.md#list_logs) | **GET** /api/v1/logs | List Logs |


## list_logs

> <ApiRequestLogsListResponse> list_logs(opts)

List Logs

Recent API requests made with your keys, newest first.  Method, path, status, duration and the request and response bodies, so you can see what an integration actually sent rather than what it meant to.  Filter to `success` or `error` with `status`. How long these are kept depends on the plan — `get_usage_limits` reports the retention.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::LogsApi.new
opts = {
  status: 'status_example', # String | `success` for requests answered below 400, `error` for 400 and above. Omit it for both.
  limit: 56 # Integer | How many items to return in this page. Fewer come back on the last page.
}

begin
  # List Logs
  result = api_instance.list_logs(opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling LogsApi->list_logs: #{e}"
end
```

#### Using the list_logs_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ApiRequestLogsListResponse>, Integer, Hash)> list_logs_with_http_info(opts)

```ruby
begin
  # List Logs
  data, status_code, headers = api_instance.list_logs_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ApiRequestLogsListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling LogsApi->list_logs_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **String** | &#x60;success&#x60; for requests answered below 400, &#x60;error&#x60; for 400 and above. Omit it for both. | [optional][default to &#39;&#39;] |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 100] |

### Return type

[**ApiRequestLogsListResponse**](ApiRequestLogsListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

