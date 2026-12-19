# InvoicePDFs::RecurringInvoicesApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**cancel_recurring_invoice**](RecurringInvoicesApi.md#cancel_recurring_invoice) | **DELETE** /api/v1/recurring-invoices/{recurring_id} | Cancel Recurring Invoice |
| [**create_recurring_invoice**](RecurringInvoicesApi.md#create_recurring_invoice) | **POST** /api/v1/recurring-invoices | Create Recurring Invoice |
| [**get_recurring_invoice**](RecurringInvoicesApi.md#get_recurring_invoice) | **GET** /api/v1/recurring-invoices/{recurring_id} | Get Recurring Invoice |
| [**list_generated_invoices**](RecurringInvoicesApi.md#list_generated_invoices) | **GET** /api/v1/recurring-invoices/{recurring_id}/invoices | List Generated Invoices |
| [**list_recurring_invoices**](RecurringInvoicesApi.md#list_recurring_invoices) | **GET** /api/v1/recurring-invoices | List Recurring Invoices |
| [**pause_recurring_invoice**](RecurringInvoicesApi.md#pause_recurring_invoice) | **POST** /api/v1/recurring-invoices/{recurring_id}/pause | Pause Recurring Invoice |
| [**resume_recurring_invoice**](RecurringInvoicesApi.md#resume_recurring_invoice) | **POST** /api/v1/recurring-invoices/{recurring_id}/resume | Resume Recurring Invoice |
| [**update_recurring_invoice**](RecurringInvoicesApi.md#update_recurring_invoice) | **PATCH** /api/v1/recurring-invoices/{recurring_id} | Update Recurring Invoice |


## cancel_recurring_invoice

> <RecurringInvoiceResponse> cancel_recurring_invoice(recurring_id)

Cancel Recurring Invoice

End a schedule permanently.  Terminal: it cannot be resumed or edited afterwards, and cancelling twice is refused with 409. To stop issuing temporarily, use `pause_recurring_invoice` instead.  Invoices already issued are left alone.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::RecurringInvoicesApi.new
recurring_id = 'recurring_id_example' # String | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.

begin
  # Cancel Recurring Invoice
  result = api_instance.cancel_recurring_invoice(recurring_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->cancel_recurring_invoice: #{e}"
end
```

#### Using the cancel_recurring_invoice_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<RecurringInvoiceResponse>, Integer, Hash)> cancel_recurring_invoice_with_http_info(recurring_id)

```ruby
begin
  # Cancel Recurring Invoice
  data, status_code, headers = api_instance.cancel_recurring_invoice_with_http_info(recurring_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <RecurringInvoiceResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->cancel_recurring_invoice_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **recurring_id** | **String** | The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. |  |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## create_recurring_invoice

> <RecurringInvoiceResponse> create_recurring_invoice(recurring_invoice_create_request)

Create Recurring Invoice

Set up a schedule that issues an invoice on its own every period.  Use it for repeat billing — a monthly retainer, a yearly licence. It needs a `business_profile_id` and `customer_id`, and an `invoice_template` that every issued invoice copies. The schedule starts `active`: the first invoice is issued on `start_date` and then every `interval` periods of `frequency`, until `end_date` or `max_occurrences`. With `auto_finalize` each one is finalized as it is issued; otherwise it waits as a `draft`. Pause, resume or cancel it with `pause_recurring_invoice`, `resume_recurring_invoice` or `cancel_recurring_invoice`.  Returns `data`, the schedule with its `id` (starts `rinv_`) and `next_occurrence_date`. The invoices it issues are ordinary documents; read them with `list_generated_invoices`. An unknown profile or customer is a 404.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::RecurringInvoicesApi.new
recurring_invoice_create_request = InvoicePDFs::RecurringInvoiceCreateRequest.new({business_profile_id: 'business_profile_id_example', customer_id: 'customer_id_example', frequency: 'frequency_example', start_date: Date.today, invoice_template: InvoicePDFs::InvoiceDraftRequest.new({invoice_number: 'INV-2026-001', issue_date: Date.parse('Mon Jul 20 00:00:00 UTC 2026'), currency: 'USD', business_profile_id: 'bp_01ABC', customer_id: 'cus_01XYZ', line_items: [InvoicePDFs::InvoiceLineItemInput.new({name: 'Web Development', quantity: '2', unit_price: '150.00'})]})}) # RecurringInvoiceCreateRequest | 

begin
  # Create Recurring Invoice
  result = api_instance.create_recurring_invoice(recurring_invoice_create_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->create_recurring_invoice: #{e}"
end
```

#### Using the create_recurring_invoice_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<RecurringInvoiceResponse>, Integer, Hash)> create_recurring_invoice_with_http_info(recurring_invoice_create_request)

```ruby
begin
  # Create Recurring Invoice
  data, status_code, headers = api_instance.create_recurring_invoice_with_http_info(recurring_invoice_create_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <RecurringInvoiceResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->create_recurring_invoice_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **recurring_invoice_create_request** | [**RecurringInvoiceCreateRequest**](RecurringInvoiceCreateRequest.md) |  |  |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_recurring_invoice

> <RecurringInvoiceResponse> get_recurring_invoice(recurring_id)

Get Recurring Invoice

One recurring schedule by id.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::RecurringInvoicesApi.new
recurring_id = 'recurring_id_example' # String | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.

begin
  # Get Recurring Invoice
  result = api_instance.get_recurring_invoice(recurring_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->get_recurring_invoice: #{e}"
end
```

#### Using the get_recurring_invoice_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<RecurringInvoiceResponse>, Integer, Hash)> get_recurring_invoice_with_http_info(recurring_id)

```ruby
begin
  # Get Recurring Invoice
  data, status_code, headers = api_instance.get_recurring_invoice_with_http_info(recurring_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <RecurringInvoiceResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->get_recurring_invoice_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **recurring_id** | **String** | The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. |  |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_generated_invoices

> <DocumentsListResponse> list_generated_invoices(recurring_id, opts)

List Generated Invoices

List the invoices one schedule has actually issued, newest first.  Use it to see what a schedule has billed so far. These are the documents it produced; `list_recurring_invoices` lists the schedules themselves. Each item is a full document record, the same shape `get_document` returns — number, status, dates and totals — so there is no need to fetch them one by one.  Returns `data`, a page of documents, and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page. An unknown schedule id is a 404.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::RecurringInvoicesApi.new
recurring_id = 'recurring_id_example' # String | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.
opts = {
  limit: 56, # Integer | How many items to return in this page. Fewer come back on the last page.
  cursor: 'cursor_example' # String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
}

begin
  # List Generated Invoices
  result = api_instance.list_generated_invoices(recurring_id, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->list_generated_invoices: #{e}"
end
```

#### Using the list_generated_invoices_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentsListResponse>, Integer, Hash)> list_generated_invoices_with_http_info(recurring_id, opts)

```ruby
begin
  # List Generated Invoices
  data, status_code, headers = api_instance.list_generated_invoices_with_http_info(recurring_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentsListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->list_generated_invoices_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **recurring_id** | **String** | The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. |  |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 50] |
| **cursor** | **String** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |

### Return type

[**DocumentsListResponse**](DocumentsListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_recurring_invoices

> <RecurringInvoicesListResponse> list_recurring_invoices(opts)

List Recurring Invoices

List the recurring schedules on this account, newest first.  Use it to find a schedule's `id`, or to see which are `active`, `paused`, `cancelled` or `completed` (filter with `status`). These are the schedules, not the invoices they produce; for those, use `list_generated_invoices`.  Returns `data`, a page of schedules — each with its `frequency`, `next_occurrence_date`, `occurrences_created` and status — and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::RecurringInvoicesApi.new
opts = {
  limit: 56, # Integer | How many items to return in this page. Fewer come back on the last page.
  cursor: 'cursor_example', # String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
  status: 'status_example' # String | Only schedules in this state: `active`, `paused`, `cancelled` or `completed`.
}

begin
  # List Recurring Invoices
  result = api_instance.list_recurring_invoices(opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->list_recurring_invoices: #{e}"
end
```

#### Using the list_recurring_invoices_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<RecurringInvoicesListResponse>, Integer, Hash)> list_recurring_invoices_with_http_info(opts)

```ruby
begin
  # List Recurring Invoices
  data, status_code, headers = api_instance.list_recurring_invoices_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <RecurringInvoicesListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->list_recurring_invoices_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 50] |
| **cursor** | **String** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |
| **status** | **String** | Only schedules in this state: &#x60;active&#x60;, &#x60;paused&#x60;, &#x60;cancelled&#x60; or &#x60;completed&#x60;. | [optional] |

### Return type

[**RecurringInvoicesListResponse**](RecurringInvoicesListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## pause_recurring_invoice

> <RecurringInvoiceResponse> pause_recurring_invoice(recurring_id)

Pause Recurring Invoice

Stop a schedule issuing invoices, for now.  Only an `active` schedule can be paused; anything else is refused with 409. Nothing already issued changes. Restart it with `resume_recurring_invoice`.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::RecurringInvoicesApi.new
recurring_id = 'recurring_id_example' # String | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.

begin
  # Pause Recurring Invoice
  result = api_instance.pause_recurring_invoice(recurring_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->pause_recurring_invoice: #{e}"
end
```

#### Using the pause_recurring_invoice_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<RecurringInvoiceResponse>, Integer, Hash)> pause_recurring_invoice_with_http_info(recurring_id)

```ruby
begin
  # Pause Recurring Invoice
  data, status_code, headers = api_instance.pause_recurring_invoice_with_http_info(recurring_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <RecurringInvoiceResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->pause_recurring_invoice_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **recurring_id** | **String** | The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. |  |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## resume_recurring_invoice

> <RecurringInvoiceResponse> resume_recurring_invoice(recurring_id)

Resume Recurring Invoice

Start a paused schedule issuing again.  Only a `paused` schedule can be resumed; anything else is refused with 409. A cancelled schedule cannot be brought back — create a new one. Resuming clears `status_reason`; if the schedule was paused because its invoice could not be made, fix that first (with `update_recurring_invoice`), or the next attempt pauses it again.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::RecurringInvoicesApi.new
recurring_id = 'recurring_id_example' # String | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.

begin
  # Resume Recurring Invoice
  result = api_instance.resume_recurring_invoice(recurring_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->resume_recurring_invoice: #{e}"
end
```

#### Using the resume_recurring_invoice_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<RecurringInvoiceResponse>, Integer, Hash)> resume_recurring_invoice_with_http_info(recurring_id)

```ruby
begin
  # Resume Recurring Invoice
  data, status_code, headers = api_instance.resume_recurring_invoice_with_http_info(recurring_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <RecurringInvoiceResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->resume_recurring_invoice_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **recurring_id** | **String** | The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. |  |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_recurring_invoice

> <RecurringInvoiceResponse> update_recurring_invoice(recurring_id, recurring_invoice_patch_request)

Update Recurring Invoice

Change a recurring schedule.  Only the fields you send are changed. Refused with 409 once the schedule is cancelled, which is terminal. Invoices already issued are not revisited.  A new `frequency` or `interval` moves `next_occurrence_date`: it is counted from the last invoice issued, on the new rhythm, and never falls before today. An `end_date` before the scheduled occurrence, or a `max_occurrences` already reached, completes the schedule. A `numbering_sequence_id` must name one of your invoice sequences, or it is a 404 (unknown) or 422 (another document type).

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::RecurringInvoicesApi.new
recurring_id = 'recurring_id_example' # String | The recurring schedule's `id` (starts `rinv_`), as returned when it was created or listed.
recurring_invoice_patch_request = InvoicePDFs::RecurringInvoicePatchRequest.new # RecurringInvoicePatchRequest | 

begin
  # Update Recurring Invoice
  result = api_instance.update_recurring_invoice(recurring_id, recurring_invoice_patch_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->update_recurring_invoice: #{e}"
end
```

#### Using the update_recurring_invoice_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<RecurringInvoiceResponse>, Integer, Hash)> update_recurring_invoice_with_http_info(recurring_id, recurring_invoice_patch_request)

```ruby
begin
  # Update Recurring Invoice
  data, status_code, headers = api_instance.update_recurring_invoice_with_http_info(recurring_id, recurring_invoice_patch_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <RecurringInvoiceResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling RecurringInvoicesApi->update_recurring_invoice_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **recurring_id** | **String** | The recurring schedule&#39;s &#x60;id&#x60; (starts &#x60;rinv_&#x60;), as returned when it was created or listed. |  |
| **recurring_invoice_patch_request** | [**RecurringInvoicePatchRequest**](RecurringInvoicePatchRequest.md) |  |  |

### Return type

[**RecurringInvoiceResponse**](RecurringInvoiceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

