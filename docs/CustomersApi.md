# InvoicePDFs::CustomersApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_customer**](CustomersApi.md#create_customer) | **POST** /api/v1/customers | Create Customer |
| [**delete_customer**](CustomersApi.md#delete_customer) | **DELETE** /api/v1/customers/{customer_id} | Delete Customer |
| [**get_customer**](CustomersApi.md#get_customer) | **GET** /api/v1/customers/{customer_id} | Get Customer |
| [**list_customers**](CustomersApi.md#list_customers) | **GET** /api/v1/customers | List Customers |
| [**update_customer**](CustomersApi.md#update_customer) | **PATCH** /api/v1/customers/{customer_id} | Update Customer |


## create_customer

> <CustomerResponse> create_customer(customer_create, opts)

Create Customer

Store a new customer you can bill repeatedly, and return it with its `id`.  Use it before creating a stored document or a recurring schedule, which take a `customer_id`. Stateless rendering does not need one — it takes the buyer inline. Every call creates a new customer; nothing is matched on name or email, so check `list_customers` first, and send an `Idempotency-Key` to make a retry safe. To change a customer use `update_customer`.  Only `name` is required. `tax_id` and `electronic_address` are what e-invoicing needs — a buyer VAT number and the Peppol identifier a receiver is addressed by — and neither is needed for a plain PDF.  Returns `data`, the stored customer, whose `id` (starts `cus_`) is the `customer_id` to pass on.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::CustomersApi.new
customer_create = InvoicePDFs::CustomerCreate.new({name: 'Jane Smith'}) # CustomerCreate | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
}

begin
  # Create Customer
  result = api_instance.create_customer(customer_create, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling CustomersApi->create_customer: #{e}"
end
```

#### Using the create_customer_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomerResponse>, Integer, Hash)> create_customer_with_http_info(customer_create, opts)

```ruby
begin
  # Create Customer
  data, status_code, headers = api_instance.create_customer_with_http_info(customer_create, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomerResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling CustomersApi->create_customer_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **customer_create** | [**CustomerCreate**](CustomerCreate.md) |  |  |
| **idempotency_key** | **String** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**CustomerResponse**](CustomerResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_customer

> <SimpleBoolResponse> delete_customer(customer_id)

Delete Customer

Remove a customer.  `409` if any document still references them, naming what does. History is kept rather than rewritten.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::CustomersApi.new
customer_id = 'customer_id_example' # String | The customer's `id` (starts `cus_`), as returned when it was created or listed.

begin
  # Delete Customer
  result = api_instance.delete_customer(customer_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling CustomersApi->delete_customer: #{e}"
end
```

#### Using the delete_customer_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SimpleBoolResponse>, Integer, Hash)> delete_customer_with_http_info(customer_id)

```ruby
begin
  # Delete Customer
  data, status_code, headers = api_instance.delete_customer_with_http_info(customer_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SimpleBoolResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling CustomersApi->delete_customer_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **customer_id** | **String** | The customer&#39;s &#x60;id&#x60; (starts &#x60;cus_&#x60;), as returned when it was created or listed. |  |

### Return type

[**SimpleBoolResponse**](SimpleBoolResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_customer

> <CustomerResponse> get_customer(customer_id)

Get Customer

Fetch one stored customer by its id.  Use it to read a customer's current details — for example the email to send a document to. To find an id, use `list_customers`; to change a customer, use `update_customer`.  Returns `data`, the customer as stored: `name`, `contact_name`, `email`, `phone`, `tax_id`, `billing_address`, `shipping_address`, `electronic_address` and `metadata`, with its `id`, `created_at` and `updated_at`. An id that does not exist, or belongs to another account, is a 404 `not_found`.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::CustomersApi.new
customer_id = 'customer_id_example' # String | The customer's `id` (starts `cus_`), as returned when it was created or listed.

begin
  # Get Customer
  result = api_instance.get_customer(customer_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling CustomersApi->get_customer: #{e}"
end
```

#### Using the get_customer_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomerResponse>, Integer, Hash)> get_customer_with_http_info(customer_id)

```ruby
begin
  # Get Customer
  data, status_code, headers = api_instance.get_customer_with_http_info(customer_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomerResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling CustomersApi->get_customer_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **customer_id** | **String** | The customer&#39;s &#x60;id&#x60; (starts &#x60;cus_&#x60;), as returned when it was created or listed. |  |

### Return type

[**CustomerResponse**](CustomerResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_customers

> <CustomersListResponse> list_customers(opts)

List Customers

List the people and companies you bill, newest first.  Use it to find a customer's `id` before creating a document or schedule for them, or to check whether a customer already exists before creating one — pass `search` with their name or email rather than paging through them all. For a single customer whose id you know, `get_customer` is cheaper.  Returns `data`, a page of full customer records — the same shape `get_customer` returns — and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::CustomersApi.new
opts = {
  limit: 56, # Integer | How many items to return in this page. Fewer come back on the last page.
  cursor: 'cursor_example', # String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
  search: 'search_example' # String | Only customers whose name, contact name, email or tax id contains this text, ignoring case — `acme` finds `Acme Corp` and `billing@acme.com`. Use it to check whether a customer exists before creating one. Omit it to list every customer.
}

begin
  # List Customers
  result = api_instance.list_customers(opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling CustomersApi->list_customers: #{e}"
end
```

#### Using the list_customers_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomersListResponse>, Integer, Hash)> list_customers_with_http_info(opts)

```ruby
begin
  # List Customers
  data, status_code, headers = api_instance.list_customers_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomersListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling CustomersApi->list_customers_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 50] |
| **cursor** | **String** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |
| **search** | **String** | Only customers whose name, contact name, email or tax id contains this text, ignoring case — &#x60;acme&#x60; finds &#x60;Acme Corp&#x60; and &#x60;billing@acme.com&#x60;. Use it to check whether a customer exists before creating one. Omit it to list every customer. | [optional] |

### Return type

[**CustomersListResponse**](CustomersListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_customer

> <CustomerResponse> update_customer(customer_id, customer_patch, opts)

Update Customer

Change the details of a stored customer.  Use it to correct or complete a customer — an address, a VAT number, a Peppol address — rather than creating a second one. Only the fields you send change: omit one to leave it alone, send `null` to clear it. An address or other object you send replaces the stored one whole. Documents already created keep the details they were issued with; this does not rewrite them.  Returns `data`, the customer as it now stands. An unknown id is a 404 `not_found`. Send an `Idempotency-Key` to make a retry safe.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::CustomersApi.new
customer_id = 'customer_id_example' # String | The customer's `id` (starts `cus_`), as returned when it was created or listed.
customer_patch = InvoicePDFs::CustomerPatch.new # CustomerPatch | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
}

begin
  # Update Customer
  result = api_instance.update_customer(customer_id, customer_patch, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling CustomersApi->update_customer: #{e}"
end
```

#### Using the update_customer_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CustomerResponse>, Integer, Hash)> update_customer_with_http_info(customer_id, customer_patch, opts)

```ruby
begin
  # Update Customer
  data, status_code, headers = api_instance.update_customer_with_http_info(customer_id, customer_patch, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CustomerResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling CustomersApi->update_customer_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **customer_id** | **String** | The customer&#39;s &#x60;id&#x60; (starts &#x60;cus_&#x60;), as returned when it was created or listed. |  |
| **customer_patch** | [**CustomerPatch**](CustomerPatch.md) |  |  |
| **idempotency_key** | **String** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**CustomerResponse**](CustomerResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

