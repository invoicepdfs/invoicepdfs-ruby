# InvoicePDFs::JobsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**cancel_job**](JobsApi.md#cancel_job) | **POST** /api/v1/jobs/{job_id}/cancel | Cancel Job |
| [**get_job**](JobsApi.md#get_job) | **GET** /api/v1/jobs/{job_id} | Get Job |
| [**list_jobs**](JobsApi.md#list_jobs) | **GET** /api/v1/jobs | List Jobs |
| [**retry_job**](JobsApi.md#retry_job) | **POST** /api/v1/jobs/{job_id}/retry | Retry Job |


## cancel_job

> <JobResponse> cancel_job(job_id)

Cancel Job

Stop a job that has not finished, and the work it tracks.  For a batch job this cancels the batch: items not yet started are cancelled, and an item already rendering completes. `409` once the job has finished.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::JobsApi.new
job_id = 'job_id_example' # String | The job's `id`, as returned when the job was started.

begin
  # Cancel Job
  result = api_instance.cancel_job(job_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling JobsApi->cancel_job: #{e}"
end
```

#### Using the cancel_job_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<JobResponse>, Integer, Hash)> cancel_job_with_http_info(job_id)

```ruby
begin
  # Cancel Job
  data, status_code, headers = api_instance.cancel_job_with_http_info(job_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <JobResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling JobsApi->cancel_job_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **job_id** | **String** | The job&#39;s &#x60;id&#x60;, as returned when the job was started. |  |

### Return type

[**JobResponse**](JobResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_job

> <JobResponse> get_job(job_id)

Get Job

One job's status and progress.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::JobsApi.new
job_id = 'job_id_example' # String | The job's `id`, as returned when the job was started.

begin
  # Get Job
  result = api_instance.get_job(job_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling JobsApi->get_job: #{e}"
end
```

#### Using the get_job_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<JobResponse>, Integer, Hash)> get_job_with_http_info(job_id)

```ruby
begin
  # Get Job
  data, status_code, headers = api_instance.get_job_with_http_info(job_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <JobResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling JobsApi->get_job_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **job_id** | **String** | The job&#39;s &#x60;id&#x60;, as returned when the job was started. |  |

### Return type

[**JobResponse**](JobResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_jobs

> <JobsListResponse> list_jobs(opts)

List Jobs

This account's jobs, newest first.  Without it the other three routes here were unreachable: a job id was never returned by anything, so there was no way to arrive at one.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::JobsApi.new
opts = {
  limit: 56, # Integer | How many items to return in this page. Fewer come back on the last page.
  cursor: 'cursor_example' # String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
}

begin
  # List Jobs
  result = api_instance.list_jobs(opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling JobsApi->list_jobs: #{e}"
end
```

#### Using the list_jobs_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<JobsListResponse>, Integer, Hash)> list_jobs_with_http_info(opts)

```ruby
begin
  # List Jobs
  data, status_code, headers = api_instance.list_jobs_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <JobsListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling JobsApi->list_jobs_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 50] |
| **cursor** | **String** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |

### Return type

[**JobsListResponse**](JobsListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## retry_job

> <JobResponse> retry_job(job_id)

Retry Job

Run again the items of a batch job that did not complete.  Items that completed keep their render and are not charged again; failed and cancelled items return to the queue, and the job to `queued`. Works on a `failed`, `cancelled` or `completed` job with failed items, and is admitted against the monthly quota like a new batch of that size (`429` if it does not fit).  `409` while the batch is still queued or running, while a cancelled batch is still finishing its current item, when every item completed, or for a job with no batch behind it (an import), which has nothing of its own to rerun.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::JobsApi.new
job_id = 'job_id_example' # String | The job's `id`, as returned when the job was started.

begin
  # Retry Job
  result = api_instance.retry_job(job_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling JobsApi->retry_job: #{e}"
end
```

#### Using the retry_job_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<JobResponse>, Integer, Hash)> retry_job_with_http_info(job_id)

```ruby
begin
  # Retry Job
  data, status_code, headers = api_instance.retry_job_with_http_info(job_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <JobResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling JobsApi->retry_job_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **job_id** | **String** | The job&#39;s &#x60;id&#x60;, as returned when the job was started. |  |

### Return type

[**JobResponse**](JobResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

