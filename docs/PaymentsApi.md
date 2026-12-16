# InvoicePDFs::PaymentsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_document_payment**](PaymentsApi.md#create_document_payment) | **POST** /api/v1/documents/{document_id}/payments | Create Document Payment |
| [**delete_payment**](PaymentsApi.md#delete_payment) | **DELETE** /api/v1/payments/{payment_id} | Delete Payment |
| [**get_payment**](PaymentsApi.md#get_payment) | **GET** /api/v1/payments/{payment_id} | Get Payment |
| [**list_document_payments**](PaymentsApi.md#list_document_payments) | **GET** /api/v1/documents/{document_id}/payments | List Document Payments |
| [**update_payment**](PaymentsApi.md#update_payment) | **PATCH** /api/v1/payments/{payment_id} | Update Payment |


## create_document_payment

> <PaymentResponse> create_document_payment(document_id, payment_create_request)

Create Document Payment

Record a payment received against an invoice.  The currency is taken from the invoice rather than from the request, so a payment can never disagree with what was billed.  Refused with 409 while the invoice is still a draft. Recording a payment does not move the invoice to `paid` — use `mark_paid` for that.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::PaymentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.
payment_create_request = InvoicePDFs::PaymentCreateRequest.new({amount: '53.10', paid_at: Time.parse('2026-07-17T18:30Z')}) # PaymentCreateRequest | 

begin
  # Create Document Payment
  result = api_instance.create_document_payment(document_id, payment_create_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling PaymentsApi->create_document_payment: #{e}"
end
```

#### Using the create_document_payment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PaymentResponse>, Integer, Hash)> create_document_payment_with_http_info(document_id, payment_create_request)

```ruby
begin
  # Create Document Payment
  data, status_code, headers = api_instance.create_document_payment_with_http_info(document_id, payment_create_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PaymentResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling PaymentsApi->create_document_payment_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **payment_create_request** | [**PaymentCreateRequest**](PaymentCreateRequest.md) |  |  |

### Return type

[**PaymentResponse**](PaymentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_payment

> <SimpleBoolResponse> delete_payment(payment_id)

Delete Payment

Remove a recorded payment.  The payment is deleted outright rather than reversed, and the invoice's status is left alone. The deletion is kept in the audit log.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::PaymentsApi.new
payment_id = 'payment_id_example' # String | The payment's `id`, as returned when it was recorded.

begin
  # Delete Payment
  result = api_instance.delete_payment(payment_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling PaymentsApi->delete_payment: #{e}"
end
```

#### Using the delete_payment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SimpleBoolResponse>, Integer, Hash)> delete_payment_with_http_info(payment_id)

```ruby
begin
  # Delete Payment
  data, status_code, headers = api_instance.delete_payment_with_http_info(payment_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SimpleBoolResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling PaymentsApi->delete_payment_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **payment_id** | **String** | The payment&#39;s &#x60;id&#x60;, as returned when it was recorded. |  |

### Return type

[**SimpleBoolResponse**](SimpleBoolResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_payment

> <PaymentResponse> get_payment(payment_id)

Get Payment

One recorded payment by id.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::PaymentsApi.new
payment_id = 'payment_id_example' # String | The payment's `id`, as returned when it was recorded.

begin
  # Get Payment
  result = api_instance.get_payment(payment_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling PaymentsApi->get_payment: #{e}"
end
```

#### Using the get_payment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PaymentResponse>, Integer, Hash)> get_payment_with_http_info(payment_id)

```ruby
begin
  # Get Payment
  data, status_code, headers = api_instance.get_payment_with_http_info(payment_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PaymentResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling PaymentsApi->get_payment_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **payment_id** | **String** | The payment&#39;s &#x60;id&#x60;, as returned when it was recorded. |  |

### Return type

[**PaymentResponse**](PaymentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_document_payments

> <PaymentsListResponse> list_document_payments(document_id, opts)

List Document Payments

Payments recorded against one document, newest first.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::PaymentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.
opts = {
  limit: 56, # Integer | How many items to return in this page. Fewer come back on the last page.
  cursor: 'cursor_example' # String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
}

begin
  # List Document Payments
  result = api_instance.list_document_payments(document_id, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling PaymentsApi->list_document_payments: #{e}"
end
```

#### Using the list_document_payments_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PaymentsListResponse>, Integer, Hash)> list_document_payments_with_http_info(document_id, opts)

```ruby
begin
  # List Document Payments
  data, status_code, headers = api_instance.list_document_payments_with_http_info(document_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PaymentsListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling PaymentsApi->list_document_payments_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 50] |
| **cursor** | **String** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |

### Return type

[**PaymentsListResponse**](PaymentsListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_payment

> <PaymentResponse> update_payment(payment_id, payment_patch_request)

Update Payment

Correct a payment that was already recorded.  Only the fields you send are changed. The invoice's status and totals are left alone.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::PaymentsApi.new
payment_id = 'payment_id_example' # String | The payment's `id`, as returned when it was recorded.
payment_patch_request = InvoicePDFs::PaymentPatchRequest.new # PaymentPatchRequest | 

begin
  # Update Payment
  result = api_instance.update_payment(payment_id, payment_patch_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling PaymentsApi->update_payment: #{e}"
end
```

#### Using the update_payment_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<PaymentResponse>, Integer, Hash)> update_payment_with_http_info(payment_id, payment_patch_request)

```ruby
begin
  # Update Payment
  data, status_code, headers = api_instance.update_payment_with_http_info(payment_id, payment_patch_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <PaymentResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling PaymentsApi->update_payment_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **payment_id** | **String** | The payment&#39;s &#x60;id&#x60;, as returned when it was recorded. |  |
| **payment_patch_request** | [**PaymentPatchRequest**](PaymentPatchRequest.md) |  |  |

### Return type

[**PaymentResponse**](PaymentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

