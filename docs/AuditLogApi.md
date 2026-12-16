# InvoicePDFs::AuditLogApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**get_audit_event**](AuditLogApi.md#get_audit_event) | **GET** /api/v1/audit-events/{audit_event_id} | Get Audit Event |
| [**list_audit_events**](AuditLogApi.md#list_audit_events) | **GET** /api/v1/audit-events | List Audit Events |


## get_audit_event

> <AuditEventResponse> get_audit_event(audit_event_id)

Get Audit Event

One audit event by id.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::AuditLogApi.new
audit_event_id = 'audit_event_id_example' # String | The audit event's `id`, from the audit event list.

begin
  # Get Audit Event
  result = api_instance.get_audit_event(audit_event_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling AuditLogApi->get_audit_event: #{e}"
end
```

#### Using the get_audit_event_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AuditEventResponse>, Integer, Hash)> get_audit_event_with_http_info(audit_event_id)

```ruby
begin
  # Get Audit Event
  data, status_code, headers = api_instance.get_audit_event_with_http_info(audit_event_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AuditEventResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling AuditLogApi->get_audit_event_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **audit_event_id** | **String** | The audit event&#39;s &#x60;id&#x60;, from the audit event list. |  |

### Return type

[**AuditEventResponse**](AuditEventResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_audit_events

> <AuditEventsListResponse> list_audit_events(opts)

List Audit Events

Who changed what on this account, newest first.  Filter by `action`, `resource_type` and `resource_id` to follow a single object's history.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::AuditLogApi.new
opts = {
  limit: 56, # Integer | How many items to return in this page. Fewer come back on the last page.
  cursor: 'cursor_example', # String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
  action: 'action_example', # String | Only events with this action, such as `customer.created` or `api_key.revoked`.
  resource_type: 'resource_type_example', # String | Only events about this kind of object, such as `customer`.
  resource_id: 'resource_id_example' # String | Only events about the object with this `id`.
}

begin
  # List Audit Events
  result = api_instance.list_audit_events(opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling AuditLogApi->list_audit_events: #{e}"
end
```

#### Using the list_audit_events_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AuditEventsListResponse>, Integer, Hash)> list_audit_events_with_http_info(opts)

```ruby
begin
  # List Audit Events
  data, status_code, headers = api_instance.list_audit_events_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AuditEventsListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling AuditLogApi->list_audit_events_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 50] |
| **cursor** | **String** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |
| **action** | **String** | Only events with this action, such as &#x60;customer.created&#x60; or &#x60;api_key.revoked&#x60;. | [optional] |
| **resource_type** | **String** | Only events about this kind of object, such as &#x60;customer&#x60;. | [optional] |
| **resource_id** | **String** | Only events about the object with this &#x60;id&#x60;. | [optional] |

### Return type

[**AuditEventsListResponse**](AuditEventsListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

