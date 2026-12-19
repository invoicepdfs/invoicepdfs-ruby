# InvoicePDFs::BusinessProfilesApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_business_profile**](BusinessProfilesApi.md#create_business_profile) | **POST** /api/v1/business-profiles | Create Business Profile |
| [**delete_business_profile**](BusinessProfilesApi.md#delete_business_profile) | **DELETE** /api/v1/business-profiles/{business_profile_id} | Delete Business Profile |
| [**get_business_profile**](BusinessProfilesApi.md#get_business_profile) | **GET** /api/v1/business-profiles/{business_profile_id} | Get Business Profile |
| [**list_business_profiles**](BusinessProfilesApi.md#list_business_profiles) | **GET** /api/v1/business-profiles | List Business Profiles |
| [**update_business_profile**](BusinessProfilesApi.md#update_business_profile) | **PATCH** /api/v1/business-profiles/{business_profile_id} | Update Business Profile |


## create_business_profile

> <BusinessProfileResponse> create_business_profile(business_profile_create, opts)

Create Business Profile

Create an identity to issue documents as — the seller — and return it with its `id`.  Do this once, before the first stored document: creating a document or a recurring schedule needs a `business_profile_id`. Check `list_business_profiles` first; every call creates a new profile. Stateless rendering does not need one — it takes the seller inline.  Only `legal_name` is required. `legal_name`, `tax_id`, address and bank details are what prints as the issuer and what an e-invoicing ruleset checks. Every field can be changed later with `update_business_profile`. Send an `Idempotency-Key` to make a retry safe.  Returns `data`, the stored profile, whose `id` (starts `biz_`) is the `business_profile_id` to pass on.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::BusinessProfilesApi.new
business_profile_create = InvoicePDFs::BusinessProfileCreate.new({legal_name: 'Acme Corp Inc.'}) # BusinessProfileCreate | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
}

begin
  # Create Business Profile
  result = api_instance.create_business_profile(business_profile_create, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling BusinessProfilesApi->create_business_profile: #{e}"
end
```

#### Using the create_business_profile_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BusinessProfileResponse>, Integer, Hash)> create_business_profile_with_http_info(business_profile_create, opts)

```ruby
begin
  # Create Business Profile
  data, status_code, headers = api_instance.create_business_profile_with_http_info(business_profile_create, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BusinessProfileResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling BusinessProfilesApi->create_business_profile_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **business_profile_create** | [**BusinessProfileCreate**](BusinessProfileCreate.md) |  |  |
| **idempotency_key** | **String** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**BusinessProfileResponse**](BusinessProfileResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_business_profile

> <SimpleBoolResponse> delete_business_profile(business_profile_id)

Delete Business Profile

Remove a business profile.  `409` if any document was issued under it, naming what still points at it.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::BusinessProfilesApi.new
business_profile_id = 'business_profile_id_example' # String | The business profile's `id` (starts `biz_`), as returned when it was created or listed.

begin
  # Delete Business Profile
  result = api_instance.delete_business_profile(business_profile_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling BusinessProfilesApi->delete_business_profile: #{e}"
end
```

#### Using the delete_business_profile_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SimpleBoolResponse>, Integer, Hash)> delete_business_profile_with_http_info(business_profile_id)

```ruby
begin
  # Delete Business Profile
  data, status_code, headers = api_instance.delete_business_profile_with_http_info(business_profile_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SimpleBoolResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling BusinessProfilesApi->delete_business_profile_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **business_profile_id** | **String** | The business profile&#39;s &#x60;id&#x60; (starts &#x60;biz_&#x60;), as returned when it was created or listed. |  |

### Return type

[**SimpleBoolResponse**](SimpleBoolResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_business_profile

> <BusinessProfileResponse> get_business_profile(business_profile_id)

Get Business Profile

One business profile.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::BusinessProfilesApi.new
business_profile_id = 'business_profile_id_example' # String | The business profile's `id` (starts `biz_`), as returned when it was created or listed.

begin
  # Get Business Profile
  result = api_instance.get_business_profile(business_profile_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling BusinessProfilesApi->get_business_profile: #{e}"
end
```

#### Using the get_business_profile_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BusinessProfileResponse>, Integer, Hash)> get_business_profile_with_http_info(business_profile_id)

```ruby
begin
  # Get Business Profile
  data, status_code, headers = api_instance.get_business_profile_with_http_info(business_profile_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BusinessProfileResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling BusinessProfilesApi->get_business_profile_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **business_profile_id** | **String** | The business profile&#39;s &#x60;id&#x60; (starts &#x60;biz_&#x60;), as returned when it was created or listed. |  |

### Return type

[**BusinessProfileResponse**](BusinessProfileResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_business_profiles

> <BusinessProfilesListResponse> list_business_profiles(opts)

List Business Profiles

List the identities you issue documents as — the seller side — newest first.  Use it to find the `business_profile_id` that creating a document or a recurring schedule needs; create one with `create_business_profile` if the list is empty, and `search` by name to find a particular one. One profile per entity you bill from: two trading names or two tax registrations need two. How documents look is a branding profile, not this.  Returns `data`, a page of full profiles (legal name, tax id, address, bank account, electronic address), and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::BusinessProfilesApi.new
opts = {
  limit: 56, # Integer | How many items to return in this page. Fewer come back on the last page.
  cursor: 'cursor_example', # String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
  search: 'search_example' # String | Only profiles whose name, legal name, email or tax id contains this text, ignoring case. Use it to check whether a profile exists before creating one. Omit it to list every profile.
}

begin
  # List Business Profiles
  result = api_instance.list_business_profiles(opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling BusinessProfilesApi->list_business_profiles: #{e}"
end
```

#### Using the list_business_profiles_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BusinessProfilesListResponse>, Integer, Hash)> list_business_profiles_with_http_info(opts)

```ruby
begin
  # List Business Profiles
  data, status_code, headers = api_instance.list_business_profiles_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BusinessProfilesListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling BusinessProfilesApi->list_business_profiles_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 50] |
| **cursor** | **String** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |
| **search** | **String** | Only profiles whose name, legal name, email or tax id contains this text, ignoring case. Use it to check whether a profile exists before creating one. Omit it to list every profile. | [optional] |

### Return type

[**BusinessProfilesListResponse**](BusinessProfilesListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_business_profile

> <BusinessProfileResponse> update_business_profile(business_profile_id, business_profile_patch, opts)

Update Business Profile

Change a business profile.  Only the fields you send are changed. Documents already issued keep the issuer details they carried at the time.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::BusinessProfilesApi.new
business_profile_id = 'business_profile_id_example' # String | The business profile's `id` (starts `biz_`), as returned when it was created or listed.
business_profile_patch = InvoicePDFs::BusinessProfilePatch.new # BusinessProfilePatch | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
}

begin
  # Update Business Profile
  result = api_instance.update_business_profile(business_profile_id, business_profile_patch, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling BusinessProfilesApi->update_business_profile: #{e}"
end
```

#### Using the update_business_profile_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BusinessProfileResponse>, Integer, Hash)> update_business_profile_with_http_info(business_profile_id, business_profile_patch, opts)

```ruby
begin
  # Update Business Profile
  data, status_code, headers = api_instance.update_business_profile_with_http_info(business_profile_id, business_profile_patch, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BusinessProfileResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling BusinessProfilesApi->update_business_profile_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **business_profile_id** | **String** | The business profile&#39;s &#x60;id&#x60; (starts &#x60;biz_&#x60;), as returned when it was created or listed. |  |
| **business_profile_patch** | [**BusinessProfilePatch**](BusinessProfilePatch.md) |  |  |
| **idempotency_key** | **String** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**BusinessProfileResponse**](BusinessProfileResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

