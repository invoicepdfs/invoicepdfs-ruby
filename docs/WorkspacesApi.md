# InvoicePDFs::WorkspacesApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**add_workspace_member**](WorkspacesApi.md#add_workspace_member) | **POST** /api/v1/workspaces/{workspace_id}/members | Add Workspace Member |
| [**create_workspace**](WorkspacesApi.md#create_workspace) | **POST** /api/v1/workspaces | Create Workspace |
| [**delete_workspace**](WorkspacesApi.md#delete_workspace) | **DELETE** /api/v1/workspaces/{workspace_id} | Delete Workspace |
| [**get_workspace**](WorkspacesApi.md#get_workspace) | **GET** /api/v1/workspaces/{workspace_id} | Get Workspace |
| [**list_workspace_members**](WorkspacesApi.md#list_workspace_members) | **GET** /api/v1/workspaces/{workspace_id}/members | List Workspace Members |
| [**list_workspaces**](WorkspacesApi.md#list_workspaces) | **GET** /api/v1/workspaces | List Workspaces |
| [**remove_workspace_member**](WorkspacesApi.md#remove_workspace_member) | **DELETE** /api/v1/workspaces/{workspace_id}/members/{member_id} | Remove Workspace Member |
| [**update_workspace**](WorkspacesApi.md#update_workspace) | **PATCH** /api/v1/workspaces/{workspace_id} | Update Workspace |
| [**update_workspace_member**](WorkspacesApi.md#update_workspace_member) | **PATCH** /api/v1/workspaces/{workspace_id}/members/{member_id} | Update Workspace Member |


## add_workspace_member

> <WorkspaceMembersListResponse> add_workspace_member(workspace_id, workspace_member_create_request, opts)

Add Workspace Member

Add someone to a workspace by email address.  Refused with 409 if that email is already a member. The address does not have to belong to an existing account.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WorkspacesApi.new
workspace_id = 'workspace_id_example' # String | The workspace's `id`, as returned when it was created or listed.
workspace_member_create_request = InvoicePDFs::WorkspaceMemberCreateRequest.new({email: 'teammate@acme.com'}) # WorkspaceMemberCreateRequest | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
}

begin
  # Add Workspace Member
  result = api_instance.add_workspace_member(workspace_id, workspace_member_create_request, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->add_workspace_member: #{e}"
end
```

#### Using the add_workspace_member_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WorkspaceMembersListResponse>, Integer, Hash)> add_workspace_member_with_http_info(workspace_id, workspace_member_create_request, opts)

```ruby
begin
  # Add Workspace Member
  data, status_code, headers = api_instance.add_workspace_member_with_http_info(workspace_id, workspace_member_create_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WorkspaceMembersListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->add_workspace_member_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | The workspace&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **workspace_member_create_request** | [**WorkspaceMemberCreateRequest**](WorkspaceMemberCreateRequest.md) |  |  |
| **idempotency_key** | **String** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**WorkspaceMembersListResponse**](WorkspaceMembersListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_workspace

> <WorkspaceResponse> create_workspace(workspace_create_request, opts)

Create Workspace

Create a workspace, owned by this account.  The creating account is added as its first member with the `owner` role.  Send an `Idempotency-Key` header to make retrying safe: a repeat with the same key and body returns the original workspace instead of a second one.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WorkspacesApi.new
workspace_create_request = InvoicePDFs::WorkspaceCreateRequest.new({name: 'Engineering Team'}) # WorkspaceCreateRequest | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
}

begin
  # Create Workspace
  result = api_instance.create_workspace(workspace_create_request, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->create_workspace: #{e}"
end
```

#### Using the create_workspace_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WorkspaceResponse>, Integer, Hash)> create_workspace_with_http_info(workspace_create_request, opts)

```ruby
begin
  # Create Workspace
  data, status_code, headers = api_instance.create_workspace_with_http_info(workspace_create_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WorkspaceResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->create_workspace_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_create_request** | [**WorkspaceCreateRequest**](WorkspaceCreateRequest.md) |  |  |
| **idempotency_key** | **String** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**WorkspaceResponse**](WorkspaceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_workspace

> <SimpleBoolResponse> delete_workspace(workspace_id)

Delete Workspace

Delete a workspace and its membership list.  Every member record goes with it. This cannot be undone, and documents are unaffected — they belong to the account, not the workspace.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WorkspacesApi.new
workspace_id = 'workspace_id_example' # String | The workspace's `id`, as returned when it was created or listed.

begin
  # Delete Workspace
  result = api_instance.delete_workspace(workspace_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->delete_workspace: #{e}"
end
```

#### Using the delete_workspace_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SimpleBoolResponse>, Integer, Hash)> delete_workspace_with_http_info(workspace_id)

```ruby
begin
  # Delete Workspace
  data, status_code, headers = api_instance.delete_workspace_with_http_info(workspace_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SimpleBoolResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->delete_workspace_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | The workspace&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**SimpleBoolResponse**](SimpleBoolResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_workspace

> <WorkspaceResponse> get_workspace(workspace_id)

Get Workspace

One workspace by id.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WorkspacesApi.new
workspace_id = 'workspace_id_example' # String | The workspace's `id`, as returned when it was created or listed.

begin
  # Get Workspace
  result = api_instance.get_workspace(workspace_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->get_workspace: #{e}"
end
```

#### Using the get_workspace_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WorkspaceResponse>, Integer, Hash)> get_workspace_with_http_info(workspace_id)

```ruby
begin
  # Get Workspace
  data, status_code, headers = api_instance.get_workspace_with_http_info(workspace_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WorkspaceResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->get_workspace_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | The workspace&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**WorkspaceResponse**](WorkspaceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_workspace_members

> <WorkspaceMembersListResponse> list_workspace_members(workspace_id)

List Workspace Members

Everyone on a workspace, with their role.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WorkspacesApi.new
workspace_id = 'workspace_id_example' # String | The workspace's `id`, as returned when it was created or listed.

begin
  # List Workspace Members
  result = api_instance.list_workspace_members(workspace_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->list_workspace_members: #{e}"
end
```

#### Using the list_workspace_members_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WorkspaceMembersListResponse>, Integer, Hash)> list_workspace_members_with_http_info(workspace_id)

```ruby
begin
  # List Workspace Members
  data, status_code, headers = api_instance.list_workspace_members_with_http_info(workspace_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WorkspaceMembersListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->list_workspace_members_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | The workspace&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**WorkspaceMembersListResponse**](WorkspaceMembersListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_workspaces

> <WorkspacesListResponse> list_workspaces(opts)

List Workspaces

Workspaces this account owns, newest first.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WorkspacesApi.new
opts = {
  limit: 56, # Integer | How many items to return in this page. Fewer come back on the last page.
  cursor: 'cursor_example' # String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
}

begin
  # List Workspaces
  result = api_instance.list_workspaces(opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->list_workspaces: #{e}"
end
```

#### Using the list_workspaces_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WorkspacesListResponse>, Integer, Hash)> list_workspaces_with_http_info(opts)

```ruby
begin
  # List Workspaces
  data, status_code, headers = api_instance.list_workspaces_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WorkspacesListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->list_workspaces_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 50] |
| **cursor** | **String** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |

### Return type

[**WorkspacesListResponse**](WorkspacesListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## remove_workspace_member

> <SimpleBoolResponse> remove_workspace_member(workspace_id, member_id)

Remove Workspace Member

Remove someone from a workspace.  Removes the membership only; nothing they created is affected.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WorkspacesApi.new
workspace_id = 'workspace_id_example' # String | The workspace's `id`, as returned when it was created or listed.
member_id = 'member_id_example' # String | The workspace member's `id`, from the workspace's member list.

begin
  # Remove Workspace Member
  result = api_instance.remove_workspace_member(workspace_id, member_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->remove_workspace_member: #{e}"
end
```

#### Using the remove_workspace_member_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SimpleBoolResponse>, Integer, Hash)> remove_workspace_member_with_http_info(workspace_id, member_id)

```ruby
begin
  # Remove Workspace Member
  data, status_code, headers = api_instance.remove_workspace_member_with_http_info(workspace_id, member_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SimpleBoolResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->remove_workspace_member_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | The workspace&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **member_id** | **String** | The workspace member&#39;s &#x60;id&#x60;, from the workspace&#39;s member list. |  |

### Return type

[**SimpleBoolResponse**](SimpleBoolResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_workspace

> <WorkspaceResponse> update_workspace(workspace_id, workspace_patch_request, opts)

Update Workspace

Rename a workspace.  Only the fields you send are changed.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WorkspacesApi.new
workspace_id = 'workspace_id_example' # String | The workspace's `id`, as returned when it was created or listed.
workspace_patch_request = InvoicePDFs::WorkspacePatchRequest.new # WorkspacePatchRequest | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
}

begin
  # Update Workspace
  result = api_instance.update_workspace(workspace_id, workspace_patch_request, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->update_workspace: #{e}"
end
```

#### Using the update_workspace_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WorkspaceResponse>, Integer, Hash)> update_workspace_with_http_info(workspace_id, workspace_patch_request, opts)

```ruby
begin
  # Update Workspace
  data, status_code, headers = api_instance.update_workspace_with_http_info(workspace_id, workspace_patch_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WorkspaceResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->update_workspace_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | The workspace&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **workspace_patch_request** | [**WorkspacePatchRequest**](WorkspacePatchRequest.md) |  |  |
| **idempotency_key** | **String** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**WorkspaceResponse**](WorkspaceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_workspace_member

> <WorkspaceMemberOut> update_workspace_member(workspace_id, member_id, workspace_member_patch_request)

Update Workspace Member

Change a member's role.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::WorkspacesApi.new
workspace_id = 'workspace_id_example' # String | The workspace's `id`, as returned when it was created or listed.
member_id = 'member_id_example' # String | The workspace member's `id`, from the workspace's member list.
workspace_member_patch_request = InvoicePDFs::WorkspaceMemberPatchRequest.new # WorkspaceMemberPatchRequest | 

begin
  # Update Workspace Member
  result = api_instance.update_workspace_member(workspace_id, member_id, workspace_member_patch_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->update_workspace_member: #{e}"
end
```

#### Using the update_workspace_member_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WorkspaceMemberOut>, Integer, Hash)> update_workspace_member_with_http_info(workspace_id, member_id, workspace_member_patch_request)

```ruby
begin
  # Update Workspace Member
  data, status_code, headers = api_instance.update_workspace_member_with_http_info(workspace_id, member_id, workspace_member_patch_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WorkspaceMemberOut>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling WorkspacesApi->update_workspace_member_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **workspace_id** | **String** | The workspace&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **member_id** | **String** | The workspace member&#39;s &#x60;id&#x60;, from the workspace&#39;s member list. |  |
| **workspace_member_patch_request** | [**WorkspaceMemberPatchRequest**](WorkspaceMemberPatchRequest.md) |  |  |

### Return type

[**WorkspaceMemberOut**](WorkspaceMemberOut.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

