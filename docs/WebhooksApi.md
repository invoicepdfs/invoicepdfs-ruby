# InvoicePDFs::WebhooksApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_webhook_endpoint**](WebhooksApi.md#create_webhook_endpoint) | **POST** /api/v1/webhook-endpoints | Create Webhook Endpoint |
| [**delete_webhook_endpoint**](WebhooksApi.md#delete_webhook_endpoint) | **DELETE** /api/v1/webhook-endpoints/{endpoint_id} | Delete Webhook Endpoint |
| [**get_webhook_delivery**](WebhooksApi.md#get_webhook_delivery) | **GET** /api/v1/webhook-deliveries/{delivery_id} | Get Webhook Delivery |
| [**get_webhook_endpoint**](WebhooksApi.md#get_webhook_endpoint) | **GET** /api/v1/webhook-endpoints/{endpoint_id} | Get Webhook Endpoint |
| [**list_webhook_deliveries**](WebhooksApi.md#list_webhook_deliveries) | **GET** /api/v1/webhook-deliveries | List Webhook Deliveries |
| [**list_webhook_endpoints**](WebhooksApi.md#list_webhook_endpoints) | **GET** /api/v1/webhook-endpoints | List Webhook Endpoints |
| [**retry_webhook_delivery**](WebhooksApi.md#retry_webhook_delivery) | **POST** /api/v1/webhook-deliveries/{delivery_id}/retry | Retry Webhook Delivery |
| [**rotate_webhook_secret**](WebhooksApi.md#rotate_webhook_secret) | **POST** /api/v1/webhook-endpoints/{endpoint_id}/rotate-secret | Rotate Webhook Secret |
| [**test_webhook_endpoint**](WebhooksApi.md#test_webhook_endpoint) | **POST** /api/v1/webhook-endpoints/{endpoint_id}/test | Test Webhook Endpoint |
| [**update_webhook_endpoint**](WebhooksApi.md#update_webhook_endpoint) | **PATCH** /api/v1/webhook-endpoints/{endpoint_id} | Update Webhook Endpoint |


## create_webhook_endpoint

> <WebhookEndpointCreatedResponse> create_webhook_endpoint(webhook_endpoint_create_request)

Create Webhook Endpoint

Register a URL to receive events.  The endpoint starts active and begins receiving the events you list.  The response carries the signing secret, and is the only one that ever will — store it now. Reading or listing endpoints never returns it, and the only way to get another is `rotate_webhook_secret`, which stops this one working. Through a connector sign-in the endpoint is created but the secret is withheld: `secret` is null and `secret_note` says where to get it.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WebhooksApi.new
webhook_endpoint_create_request = InvoicePDFs::WebhookEndpointCreateRequest.new({url: 'https://example.com/webhooks', events: ["document.created", "document.paid"]}) # WebhookEndpointCreateRequest | 

begin
  # Create Webhook Endpoint
  result = api_instance.create_webhook_endpoint(webhook_endpoint_create_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->create_webhook_endpoint: #{e}"
end
```

#### Using the create_webhook_endpoint_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookEndpointCreatedResponse>, Integer, Hash)> create_webhook_endpoint_with_http_info(webhook_endpoint_create_request)

```ruby
begin
  # Create Webhook Endpoint
  data, status_code, headers = api_instance.create_webhook_endpoint_with_http_info(webhook_endpoint_create_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookEndpointCreatedResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->create_webhook_endpoint_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **webhook_endpoint_create_request** | [**WebhookEndpointCreateRequest**](WebhookEndpointCreateRequest.md) |  |  |

### Return type

[**WebhookEndpointCreatedResponse**](WebhookEndpointCreatedResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_webhook_endpoint

> <SimpleBoolResponse> delete_webhook_endpoint(endpoint_id)

Delete Webhook Endpoint

Remove an endpoint and its delivery history.  The endpoint's delivery records are deleted with it, including any still waiting to be retried. To stop deliveries without losing the history, set `is_active` to false instead.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WebhooksApi.new
endpoint_id = 'endpoint_id_example' # String | The webhook endpoint's `id`, as returned when it was created or listed.

begin
  # Delete Webhook Endpoint
  result = api_instance.delete_webhook_endpoint(endpoint_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->delete_webhook_endpoint: #{e}"
end
```

#### Using the delete_webhook_endpoint_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SimpleBoolResponse>, Integer, Hash)> delete_webhook_endpoint_with_http_info(endpoint_id)

```ruby
begin
  # Delete Webhook Endpoint
  data, status_code, headers = api_instance.delete_webhook_endpoint_with_http_info(endpoint_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SimpleBoolResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->delete_webhook_endpoint_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **endpoint_id** | **String** | The webhook endpoint&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**SimpleBoolResponse**](SimpleBoolResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_webhook_delivery

> <WebhookDeliveryResponse> get_webhook_delivery(delivery_id)

Get Webhook Delivery

One webhook delivery by id — an HTTP POST to one of your endpoints.  Not to be confused with `get_delivery`, which is an email sent to a customer.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WebhooksApi.new
delivery_id = 'delivery_id_example' # String | The delivery's `id`, from the list of deliveries.

begin
  # Get Webhook Delivery
  result = api_instance.get_webhook_delivery(delivery_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->get_webhook_delivery: #{e}"
end
```

#### Using the get_webhook_delivery_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDeliveryResponse>, Integer, Hash)> get_webhook_delivery_with_http_info(delivery_id)

```ruby
begin
  # Get Webhook Delivery
  data, status_code, headers = api_instance.get_webhook_delivery_with_http_info(delivery_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDeliveryResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->get_webhook_delivery_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **delivery_id** | **String** | The delivery&#39;s &#x60;id&#x60;, from the list of deliveries. |  |

### Return type

[**WebhookDeliveryResponse**](WebhookDeliveryResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_webhook_endpoint

> <WebhookEndpointResponse> get_webhook_endpoint(endpoint_id)

Get Webhook Endpoint

One webhook endpoint by id.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WebhooksApi.new
endpoint_id = 'endpoint_id_example' # String | The webhook endpoint's `id`, as returned when it was created or listed.

begin
  # Get Webhook Endpoint
  result = api_instance.get_webhook_endpoint(endpoint_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->get_webhook_endpoint: #{e}"
end
```

#### Using the get_webhook_endpoint_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookEndpointResponse>, Integer, Hash)> get_webhook_endpoint_with_http_info(endpoint_id)

```ruby
begin
  # Get Webhook Endpoint
  data, status_code, headers = api_instance.get_webhook_endpoint_with_http_info(endpoint_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookEndpointResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->get_webhook_endpoint_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **endpoint_id** | **String** | The webhook endpoint&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**WebhookEndpointResponse**](WebhookEndpointResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_webhook_deliveries

> <WebhookDeliveriesListResponse> list_webhook_deliveries(opts)

List Webhook Deliveries

Every webhook delivery attempt on the account, newest first.  One row per attempt to POST an event to one of your endpoints, with the HTTP status and attempt count. For emails sent to your customers, see `get_delivery`.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WebhooksApi.new
opts = {
  limit: 56, # Integer | How many items to return in this page. Fewer come back on the last page.
  cursor: 'cursor_example' # String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
}

begin
  # List Webhook Deliveries
  result = api_instance.list_webhook_deliveries(opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->list_webhook_deliveries: #{e}"
end
```

#### Using the list_webhook_deliveries_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDeliveriesListResponse>, Integer, Hash)> list_webhook_deliveries_with_http_info(opts)

```ruby
begin
  # List Webhook Deliveries
  data, status_code, headers = api_instance.list_webhook_deliveries_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDeliveriesListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->list_webhook_deliveries_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 50] |
| **cursor** | **String** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |

### Return type

[**WebhookDeliveriesListResponse**](WebhookDeliveriesListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_webhook_endpoints

> <WebhookEndpointsListResponse> list_webhook_endpoints(opts)

List Webhook Endpoints

Every webhook endpoint registered on the account, newest first.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WebhooksApi.new
opts = {
  limit: 56, # Integer | How many items to return in this page. Fewer come back on the last page.
  cursor: 'cursor_example' # String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
}

begin
  # List Webhook Endpoints
  result = api_instance.list_webhook_endpoints(opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->list_webhook_endpoints: #{e}"
end
```

#### Using the list_webhook_endpoints_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookEndpointsListResponse>, Integer, Hash)> list_webhook_endpoints_with_http_info(opts)

```ruby
begin
  # List Webhook Endpoints
  data, status_code, headers = api_instance.list_webhook_endpoints_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookEndpointsListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->list_webhook_endpoints_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 50] |
| **cursor** | **String** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |

### Return type

[**WebhookEndpointsListResponse**](WebhookEndpointsListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## retry_webhook_delivery

> <WebhookDeliveryResponse> retry_webhook_delivery(delivery_id)

Retry Webhook Delivery

Send a pending, retrying or failed webhook delivery again, immediately.  Includes a delivery created by `test_webhook_endpoint`. Resets the attempt counter on the same delivery and dispatches it now: a `retrying` delivery is sent at once instead of waiting for its next scheduled attempt, and if this attempt fails the retry schedule starts again from the beginning.  Refused with 409 when the delivery is already `delivered`, when its endpoint is disabled (`is_active` false; enable it first), or while another attempt at the same delivery is in progress. To re-send an email, use `retry_delivery`.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WebhooksApi.new
delivery_id = 'delivery_id_example' # String | The delivery's `id`, from the list of deliveries.

begin
  # Retry Webhook Delivery
  result = api_instance.retry_webhook_delivery(delivery_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->retry_webhook_delivery: #{e}"
end
```

#### Using the retry_webhook_delivery_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDeliveryResponse>, Integer, Hash)> retry_webhook_delivery_with_http_info(delivery_id)

```ruby
begin
  # Retry Webhook Delivery
  data, status_code, headers = api_instance.retry_webhook_delivery_with_http_info(delivery_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDeliveryResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->retry_webhook_delivery_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **delivery_id** | **String** | The delivery&#39;s &#x60;id&#x60;, from the list of deliveries. |  |

### Return type

[**WebhookDeliveryResponse**](WebhookDeliveryResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## rotate_webhook_secret

> <WebhookSecretResponse> rotate_webhook_secret(endpoint_id)

Rotate Webhook Secret

Issue a new signing secret and return it.  This is the only response that contains the secret, so it is also how you obtain the first one after creating an endpoint. The previous secret stops being accepted immediately: signatures computed with it will not verify.  Refused with 403 for a connector sign-in: it would never be shown the new secret, and the old one stops working at once.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WebhooksApi.new
endpoint_id = 'endpoint_id_example' # String | The webhook endpoint's `id`, as returned when it was created or listed.

begin
  # Rotate Webhook Secret
  result = api_instance.rotate_webhook_secret(endpoint_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->rotate_webhook_secret: #{e}"
end
```

#### Using the rotate_webhook_secret_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookSecretResponse>, Integer, Hash)> rotate_webhook_secret_with_http_info(endpoint_id)

```ruby
begin
  # Rotate Webhook Secret
  data, status_code, headers = api_instance.rotate_webhook_secret_with_http_info(endpoint_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookSecretResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->rotate_webhook_secret_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **endpoint_id** | **String** | The webhook endpoint&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**WebhookSecretResponse**](WebhookSecretResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## test_webhook_endpoint

> <WebhookDeliveryResponse> test_webhook_endpoint(endpoint_id)

Test Webhook Endpoint

Send a test event to this endpoint.  Delivers a `test` event immediately, so you can confirm the URL is reachable and your signature check works before real events depend on it.  Returns straight away with the delivery in `pending`; follow it with `get_webhook_delivery` to see whether it arrived.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WebhooksApi.new
endpoint_id = 'endpoint_id_example' # String | The webhook endpoint's `id`, as returned when it was created or listed.

begin
  # Test Webhook Endpoint
  result = api_instance.test_webhook_endpoint(endpoint_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->test_webhook_endpoint: #{e}"
end
```

#### Using the test_webhook_endpoint_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookDeliveryResponse>, Integer, Hash)> test_webhook_endpoint_with_http_info(endpoint_id)

```ruby
begin
  # Test Webhook Endpoint
  data, status_code, headers = api_instance.test_webhook_endpoint_with_http_info(endpoint_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookDeliveryResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->test_webhook_endpoint_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **endpoint_id** | **String** | The webhook endpoint&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**WebhookDeliveryResponse**](WebhookDeliveryResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_webhook_endpoint

> <WebhookEndpointResponse> update_webhook_endpoint(endpoint_id, webhook_endpoint_patch_request)

Update Webhook Endpoint

Change an endpoint's URL, description, event list or active flag.  Only the fields you send are changed. Setting `is_active` to false stops new deliveries while keeping the endpoint and its history, which is the reversible alternative to deleting it.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WebhooksApi.new
endpoint_id = 'endpoint_id_example' # String | The webhook endpoint's `id`, as returned when it was created or listed.
webhook_endpoint_patch_request = InvoicePDFs::WebhookEndpointPatchRequest.new # WebhookEndpointPatchRequest | 

begin
  # Update Webhook Endpoint
  result = api_instance.update_webhook_endpoint(endpoint_id, webhook_endpoint_patch_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->update_webhook_endpoint: #{e}"
end
```

#### Using the update_webhook_endpoint_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WebhookEndpointResponse>, Integer, Hash)> update_webhook_endpoint_with_http_info(endpoint_id, webhook_endpoint_patch_request)

```ruby
begin
  # Update Webhook Endpoint
  data, status_code, headers = api_instance.update_webhook_endpoint_with_http_info(endpoint_id, webhook_endpoint_patch_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WebhookEndpointResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WebhooksApi->update_webhook_endpoint_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **endpoint_id** | **String** | The webhook endpoint&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **webhook_endpoint_patch_request** | [**WebhookEndpointPatchRequest**](WebhookEndpointPatchRequest.md) |  |  |

### Return type

[**WebhookEndpointResponse**](WebhookEndpointResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

