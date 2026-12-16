# InvoicePDFs::ApiKeysApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_api_key**](ApiKeysApi.md#create_api_key) | **POST** /api/v1/api-keys | Create Api Key |
| [**get_api_key**](ApiKeysApi.md#get_api_key) | **GET** /api/v1/api-keys/{api_key_id} | Get Api Key |
| [**list_api_keys**](ApiKeysApi.md#list_api_keys) | **GET** /api/v1/api-keys | List Api Keys |
| [**revoke_api_key**](ApiKeysApi.md#revoke_api_key) | **DELETE** /api/v1/api-keys/{api_key_id} | Revoke Api Key |
| [**rotate_api_key**](ApiKeysApi.md#rotate_api_key) | **POST** /api/v1/api-keys/{api_key_id}/rotate | Rotate Api Key |
| [**update_api_key**](ApiKeysApi.md#update_api_key) | **PATCH** /api/v1/api-keys/{api_key_id} | Update Api Key |


## create_api_key

> <ApiKeyCreateResponse> create_api_key(api_key_create_request)

Create Api Key

Create an API key and return it once.  The response is the only place the key appears — it is stored hashed, so a lost key cannot be recovered, only replaced.  Keys are not scoped: any key can do anything this account can, including creating further keys and deleting data. Treat one as a full credential.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::ApiKeysApi.new
api_key_create_request = InvoicePDFs::ApiKeyCreateRequest.new # ApiKeyCreateRequest | 

begin
  # Create Api Key
  result = api_instance.create_api_key(api_key_create_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ApiKeysApi->create_api_key: #{e}"
end
```

#### Using the create_api_key_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ApiKeyCreateResponse>, Integer, Hash)> create_api_key_with_http_info(api_key_create_request)

```ruby
begin
  # Create Api Key
  data, status_code, headers = api_instance.create_api_key_with_http_info(api_key_create_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ApiKeyCreateResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ApiKeysApi->create_api_key_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **api_key_create_request** | [**ApiKeyCreateRequest**](ApiKeyCreateRequest.md) |  |  |

### Return type

[**ApiKeyCreateResponse**](ApiKeyCreateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## get_api_key

> <ApiKeyDetailResponse> get_api_key(api_key_id)

Get Api Key

One API key's details by id, without the key itself.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::ApiKeysApi.new
api_key_id = 'api_key_id_example' # String | The API key's `id` — not the secret key itself — as returned when it was created or listed.

begin
  # Get Api Key
  result = api_instance.get_api_key(api_key_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ApiKeysApi->get_api_key: #{e}"
end
```

#### Using the get_api_key_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ApiKeyDetailResponse>, Integer, Hash)> get_api_key_with_http_info(api_key_id)

```ruby
begin
  # Get Api Key
  data, status_code, headers = api_instance.get_api_key_with_http_info(api_key_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ApiKeyDetailResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ApiKeysApi->get_api_key_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **api_key_id** | **String** | The API key&#39;s &#x60;id&#x60; — not the secret key itself — as returned when it was created or listed. |  |

### Return type

[**ApiKeyDetailResponse**](ApiKeyDetailResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_api_keys

> <ApiKeyListResponse> list_api_keys

List Api Keys

Every API key on the account, including revoked ones.  Shows only the last four characters: the key itself is stored hashed and cannot be recovered.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::ApiKeysApi.new

begin
  # List Api Keys
  result = api_instance.list_api_keys
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ApiKeysApi->list_api_keys: #{e}"
end
```

#### Using the list_api_keys_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ApiKeyListResponse>, Integer, Hash)> list_api_keys_with_http_info

```ruby
begin
  # List Api Keys
  data, status_code, headers = api_instance.list_api_keys_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ApiKeyListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ApiKeysApi->list_api_keys_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**ApiKeyListResponse**](ApiKeyListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## revoke_api_key

> <ApiKeyRevokeResponse> revoke_api_key(api_key_id)

Revoke Api Key

Stop an API key working, permanently.  Takes effect immediately and cannot be undone — issue a new key with `create_api_key` instead. The record is kept, so the key still appears in `list_api_keys` with a revoked date and the audit log stays readable.  Revoking an already-revoked key succeeds and changes nothing.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::ApiKeysApi.new
api_key_id = 'api_key_id_example' # String | The API key's `id` — not the secret key itself — as returned when it was created or listed.

begin
  # Revoke Api Key
  result = api_instance.revoke_api_key(api_key_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ApiKeysApi->revoke_api_key: #{e}"
end
```

#### Using the revoke_api_key_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ApiKeyRevokeResponse>, Integer, Hash)> revoke_api_key_with_http_info(api_key_id)

```ruby
begin
  # Revoke Api Key
  data, status_code, headers = api_instance.revoke_api_key_with_http_info(api_key_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ApiKeyRevokeResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ApiKeysApi->revoke_api_key_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **api_key_id** | **String** | The API key&#39;s &#x60;id&#x60; — not the secret key itself — as returned when it was created or listed. |  |

### Return type

[**ApiKeyRevokeResponse**](ApiKeyRevokeResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## rotate_api_key

> <ApiKeyRotateResponse> rotate_api_key(api_key_id)

Rotate Api Key

Revoke the existing key and create a new one with the same name.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::ApiKeysApi.new
api_key_id = 'api_key_id_example' # String | The API key's `id` — not the secret key itself — as returned when it was created or listed.

begin
  # Rotate Api Key
  result = api_instance.rotate_api_key(api_key_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ApiKeysApi->rotate_api_key: #{e}"
end
```

#### Using the rotate_api_key_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ApiKeyRotateResponse>, Integer, Hash)> rotate_api_key_with_http_info(api_key_id)

```ruby
begin
  # Rotate Api Key
  data, status_code, headers = api_instance.rotate_api_key_with_http_info(api_key_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ApiKeyRotateResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ApiKeysApi->rotate_api_key_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **api_key_id** | **String** | The API key&#39;s &#x60;id&#x60; — not the secret key itself — as returned when it was created or listed. |  |

### Return type

[**ApiKeyRotateResponse**](ApiKeyRotateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_api_key

> <ApiKeyDetailResponse> update_api_key(api_key_id, api_key_patch_request)

Update Api Key

Rename an API key.  The key itself is unchanged and keeps working. To replace the secret while keeping the record, use `rotate_api_key`.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::ApiKeysApi.new
api_key_id = 'api_key_id_example' # String | The API key's `id` — not the secret key itself — as returned when it was created or listed.
api_key_patch_request = InvoicePDFs::ApiKeyPatchRequest.new({name: 'name_example'}) # ApiKeyPatchRequest | 

begin
  # Update Api Key
  result = api_instance.update_api_key(api_key_id, api_key_patch_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ApiKeysApi->update_api_key: #{e}"
end
```

#### Using the update_api_key_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ApiKeyDetailResponse>, Integer, Hash)> update_api_key_with_http_info(api_key_id, api_key_patch_request)

```ruby
begin
  # Update Api Key
  data, status_code, headers = api_instance.update_api_key_with_http_info(api_key_id, api_key_patch_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ApiKeyDetailResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ApiKeysApi->update_api_key_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **api_key_id** | **String** | The API key&#39;s &#x60;id&#x60; — not the secret key itself — as returned when it was created or listed. |  |
| **api_key_patch_request** | [**ApiKeyPatchRequest**](ApiKeyPatchRequest.md) |  |  |

### Return type

[**ApiKeyDetailResponse**](ApiKeyDetailResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

