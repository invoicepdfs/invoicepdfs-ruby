# InvoicePDFs::DocumentsApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**archive_document**](DocumentsApi.md#archive_document) | **POST** /api/v1/documents/{document_id}/archive | Archive Document |
| [**calculate_document**](DocumentsApi.md#calculate_document) | **POST** /api/v1/documents/calculate | Calculate Document |
| [**create_document**](DocumentsApi.md#create_document) | **POST** /api/v1/documents | Create Document |
| [**create_document_render**](DocumentsApi.md#create_document_render) | **POST** /api/v1/documents/{document_id}/renders | Create Document Render |
| [**delete_document**](DocumentsApi.md#delete_document) | **DELETE** /api/v1/documents/{document_id} | Delete Document |
| [**duplicate_document**](DocumentsApi.md#duplicate_document) | **POST** /api/v1/documents/{document_id}/duplicate | Duplicate Document |
| [**finalize_document**](DocumentsApi.md#finalize_document) | **POST** /api/v1/documents/{document_id}/finalize | Finalize Document |
| [**get_document**](DocumentsApi.md#get_document) | **GET** /api/v1/documents/{document_id} | Get Document |
| [**issue_document**](DocumentsApi.md#issue_document) | **POST** /api/v1/documents/{document_id}/issue | Issue Document |
| [**list_document_deliveries**](DocumentsApi.md#list_document_deliveries) | **GET** /api/v1/documents/{document_id}/deliveries | List Document Deliveries |
| [**list_documents**](DocumentsApi.md#list_documents) | **GET** /api/v1/documents | List Documents |
| [**mark_paid**](DocumentsApi.md#mark_paid) | **POST** /api/v1/documents/{document_id}/mark-paid | Mark Paid |
| [**mark_sent**](DocumentsApi.md#mark_sent) | **POST** /api/v1/documents/{document_id}/mark-sent | Mark Sent |
| [**mark_unpaid**](DocumentsApi.md#mark_unpaid) | **POST** /api/v1/documents/{document_id}/mark-unpaid | Mark Unpaid |
| [**render_document**](DocumentsApi.md#render_document) | **POST** /api/v1/documents/render | Render Document |
| [**restore_document**](DocumentsApi.md#restore_document) | **POST** /api/v1/documents/{document_id}/restore | Restore Document |
| [**send_document**](DocumentsApi.md#send_document) | **POST** /api/v1/documents/{document_id}/send | Send Document |
| [**update_document**](DocumentsApi.md#update_document) | **PATCH** /api/v1/documents/{document_id} | Update Document |
| [**validate_document**](DocumentsApi.md#validate_document) | **POST** /api/v1/documents/validate | Validate Document |
| [**void_document**](DocumentsApi.md#void_document) | **POST** /api/v1/documents/{document_id}/void | Void Document |


## archive_document

> <DocumentResponse> archive_document(document_id)

Archive Document

Move a document out of the active list.  Archiving hides a document from the default listing without destroying it; `restore_document` brings it back. Drafts are deleted rather than archived.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.

begin
  # Archive Document
  result = api_instance.archive_document(document_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->archive_document: #{e}"
end
```

#### Using the archive_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentResponse>, Integer, Hash)> archive_document_with_http_info(document_id)

```ruby
begin
  # Archive Document
  data, status_code, headers = api_instance.archive_document_with_http_info(document_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->archive_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## calculate_document

> <DocumentCalculateResponse> calculate_document(document_calculate_request)

Calculate Document

Compute a document's totals without saving or rendering it.  Use it to show or check a figure before committing to a document — a checkout total, or a sanity check of tax and discounts. It costs no render and creates no document. Like every API call, the request and response are kept in your account's API log. Takes the same body as `render_document`, minus the template and output options.  Returns `data.calculation`: `subtotal`, `discount_total`, `document_discount_total`, `tax_total`, `shipping_total` and `total`, each with its currency — the same figures a render prints. Invalid input is a 422 naming the field.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_calculate_request = InvoicePDFs::DocumentCalculateRequest.new({data: InvoicePDFs::DocumentInvoiceDataInput.new({invoice_number: 'INV-2026-001', issue_date: Date.parse('Mon Jul 20 00:00:00 UTC 2026'), currency: 'USD', seller: InvoicePDFs::DocumentPartyInput.new({name: 'Acme Corp'}), buyer: InvoicePDFs::DocumentPartyInput.new({name: 'Acme Corp'}), line_items: [InvoicePDFs::DocumentLineItemInput.new({name: 'Web Development', quantity: '2', unit_price: '150.00'})]})}) # DocumentCalculateRequest | 

begin
  # Calculate Document
  result = api_instance.calculate_document(document_calculate_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->calculate_document: #{e}"
end
```

#### Using the calculate_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentCalculateResponse>, Integer, Hash)> calculate_document_with_http_info(document_calculate_request)

```ruby
begin
  # Calculate Document
  data, status_code, headers = api_instance.calculate_document_with_http_info(document_calculate_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentCalculateResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->calculate_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_calculate_request** | [**DocumentCalculateRequest**](DocumentCalculateRequest.md) |  |  |

### Return type

[**DocumentCalculateResponse**](DocumentCalculateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_document

> <DocumentResponse> create_document(document_create_request, opts)

Create Document

Create a stored document — an invoice, quote, credit note or other type — as a `draft`.  Use it when the document should live here: be numbered, finalized, sent, marked paid and listed later. It needs a `business_profile_id` (the seller) and a `customer_id` (the buyer), so create those first. To get a PDF for a document you keep yourself, `render_document` needs neither. To copy an existing document, use `duplicate_document`.  Required: `issue_date`, `currency`, `business_profile_id`, `customer_id` and `line_items`. Leave `number` out and the next number from your numbering sequence for the type is assigned (`INV-0001`, then `INV-0002`…), and returned on the document; send one only to use your own, and a `number` already used is a 409. Send prices and quantities only — the totals are computed here and stored, so the figures read back later are the ones issued. An unknown profile or customer is a 404. Nothing is rendered: once it is final, finalize it with `finalize_document` and render with `create_document_render`. Send an `Idempotency-Key` to make a retry safe.  Returns `data`, the stored document with its `id` and computed `totals`.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_create_request = InvoicePDFs::DocumentCreateRequest.new({issue_date: Date.parse('Mon Jul 20 00:00:00 UTC 2026'), currency: 'USD', business_profile_id: 'biz_01ABC', customer_id: 'cus_01XYZ', line_items: [InvoicePDFs::StandardLineItemInput.new({name: 'Web Development', quantity: '2'})]}) # DocumentCreateRequest | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
}

begin
  # Create Document
  result = api_instance.create_document(document_create_request, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->create_document: #{e}"
end
```

#### Using the create_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentResponse>, Integer, Hash)> create_document_with_http_info(document_create_request, opts)

```ruby
begin
  # Create Document
  data, status_code, headers = api_instance.create_document_with_http_info(document_create_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->create_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_create_request** | [**DocumentCreateRequest**](DocumentCreateRequest.md) |  |  |
| **idempotency_key** | **String** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## create_document_render

> <RenderResponse> create_document_render(document_id, document_render_options, opts)

Create Document Render

Render a stored document to a PDF, and return a link to download it.  Use it for a document that lives here (created with `create_document`); to render one you hold yourself, without saving it here, use `render_document`. A render is also what `send_document` attaches. Each call produces a new PDF and counts one render against the monthly quota; at the limit it is refused with 429 `quota_exceeded`. `format: facturx_pdf` makes a Factur-X / ZUGFeRD invoice, which must pass the e-invoicing rules first.  Returns `data`, the render: its `id`, `status`, `download_url` — signed, so it needs no API key — and `expires_at`, after which the link stops working (`expires_in`, default one hour). An unknown document id is a 404.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.
document_render_options = InvoicePDFs::DocumentRenderOptions.new # DocumentRenderOptions | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
}

begin
  # Create Document Render
  result = api_instance.create_document_render(document_id, document_render_options, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->create_document_render: #{e}"
end
```

#### Using the create_document_render_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<RenderResponse>, Integer, Hash)> create_document_render_with_http_info(document_id, document_render_options, opts)

```ruby
begin
  # Create Document Render
  data, status_code, headers = api_instance.create_document_render_with_http_info(document_id, document_render_options, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <RenderResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->create_document_render_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **document_render_options** | [**DocumentRenderOptions**](DocumentRenderOptions.md) |  |  |
| **idempotency_key** | **String** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**RenderResponse**](RenderResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_document

> <SimpleBoolResponse> delete_document(document_id)

Delete Document

Permanently remove a `draft`.  `409` if anything still points at it — a render, a delivery or a payment — naming what does. Finalized documents are voided or archived, not deleted.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.

begin
  # Delete Document
  result = api_instance.delete_document(document_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->delete_document: #{e}"
end
```

#### Using the delete_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SimpleBoolResponse>, Integer, Hash)> delete_document_with_http_info(document_id)

```ruby
begin
  # Delete Document
  data, status_code, headers = api_instance.delete_document_with_http_info(document_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SimpleBoolResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->delete_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**SimpleBoolResponse**](SimpleBoolResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## duplicate_document

> <DocumentResponse> duplicate_document(document_id)

Duplicate Document

Copy a stored document into a new `draft`, and return the copy.  Use it to bill the same thing again, or to start from an existing document rather than typing it out. The original is not changed. The copy has its own `id`, the same type, parties, line items and currency, recalculated totals, and the next free number derived from the original's (`INV-001-COPY`, then `INV-001-COPY-2`), so it never collides with the document it came from. Edit it with `update_document` before finalizing. Any status can be copied.  Returns `data`, the new draft document. An unknown id is a 404.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.

begin
  # Duplicate Document
  result = api_instance.duplicate_document(document_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->duplicate_document: #{e}"
end
```

#### Using the duplicate_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentResponse>, Integer, Hash)> duplicate_document_with_http_info(document_id)

```ruby
begin
  # Duplicate Document
  data, status_code, headers = api_instance.duplicate_document_with_http_info(document_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->duplicate_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## finalize_document

> <DocumentResponse> finalize_document(document_id)

Finalize Document

Issue a `draft`: fix its number and totals.  From here the document is a record. It can be sent, marked paid, voided or archived, but not edited — `update_document` returns `409` afterwards.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.

begin
  # Finalize Document
  result = api_instance.finalize_document(document_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->finalize_document: #{e}"
end
```

#### Using the finalize_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentResponse>, Integer, Hash)> finalize_document_with_http_info(document_id)

```ruby
begin
  # Finalize Document
  data, status_code, headers = api_instance.finalize_document_with_http_info(document_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->finalize_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_document

> <DocumentResponse> get_document(document_id)

Get Document

Fetch one stored document by its id — its data, state and totals, not a PDF.  Use it to read a document's status or figures, or to check it before updating, finalizing or sending. To find an id, use `list_documents`; for the PDF, use `create_document_render`.  Returns `data`: the document's `document_type`, `number`, `status`, dates, `currency`, the `business_profile_id` and `customer_id` it uses, the full `data` it was created with (parties, line items, notes) and `totals`. The totals are the figures as stored — what was issued — and `totals_drift` is set only if today's calculation rules would give a different total. An id that does not exist, or belongs to another account, is a 404 `not_found`.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.

begin
  # Get Document
  result = api_instance.get_document(document_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->get_document: #{e}"
end
```

#### Using the get_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentResponse>, Integer, Hash)> get_document_with_http_info(document_id)

```ruby
begin
  # Get Document
  data, status_code, headers = api_instance.get_document_with_http_info(document_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->get_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## issue_document

> <DocumentIssueResponse> issue_document(document_id, document_issue_request, opts)

Issue Document

Finalize, render and email a document in one call, and mark it sent once the email goes.  The one-step way to issue an invoice; the separate steps are `finalize_document`, `create_document_render`, `send_document` and `mark_sent`. Takes a `draft` or `finalized` document. `email` is required: pass the recipients (`to`, optional `cc`, `bcc`, `subject`, `message`) to email it, or `null` to finalize and render only. Recipients are not looked up from the customer. Emailing reaches a real person and cannot be recalled.  All of it happens or none of it does: if the render fails (a Factur-X that breaks the e-invoicing rules, say) the document stays as it was. A fresh PDF is rendered every time and counts one render against the monthly quota, and the email attaches exactly that PDF, followed by any files attached to the document (more than 20 MB of them is refused with 422). The email is queued and sent in the background, and the document is marked `sent` (firing `document.sent`) only once it has gone, so the answer shows it `finalized` and its last step `pending`. If the email fails for good, the document stays `finalized` and the delivery's `error_message` says why. Document types with no sent state (credit note, quote, receipt, purchase order, delivery note) are emailed but never marked sent; `steps` says what was done, what is pending and what was skipped.  Refused with 409 for a document already sent (use `send_document` to email it again), already emailed, paid, void or archived, one whose number is a copy's placeholder (`-COPY`), or one another request is issuing right now. Send an `Idempotency-Key` to retry safely: the same key replays the first answer rather than emailing twice.  Returns `data`: the `document` as it now stands, the `render` with its signed `download_url`, the queued `delivery` (or null), `emailed`, the `payee` the PDF tells the customer to pay, and `steps`. Read `payee` and the recipients back to whoever asked for this before relying on it.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.
document_issue_request = InvoicePDFs::DocumentIssueRequest.new({email: InvoicePDFs::DeliveryEmail.new({to: ["client@example.com"]})}) # DocumentIssueRequest | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
}

begin
  # Issue Document
  result = api_instance.issue_document(document_id, document_issue_request, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->issue_document: #{e}"
end
```

#### Using the issue_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentIssueResponse>, Integer, Hash)> issue_document_with_http_info(document_id, document_issue_request, opts)

```ruby
begin
  # Issue Document
  data, status_code, headers = api_instance.issue_document_with_http_info(document_id, document_issue_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentIssueResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->issue_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **document_issue_request** | [**DocumentIssueRequest**](DocumentIssueRequest.md) |  |  |
| **idempotency_key** | **String** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**DocumentIssueResponse**](DocumentIssueResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## list_document_deliveries

> <DeliveriesListResponse> list_document_deliveries(document_id, opts)

List Document Deliveries

Every email delivery attempted for this document.  One row per attempt, newest first, including the ones that failed — which is where to look when a customer says the invoice never arrived.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.
opts = {
  limit: 56, # Integer | How many items to return in this page. Fewer come back on the last page.
  cursor: 'cursor_example' # String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
}

begin
  # List Document Deliveries
  result = api_instance.list_document_deliveries(document_id, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->list_document_deliveries: #{e}"
end
```

#### Using the list_document_deliveries_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeliveriesListResponse>, Integer, Hash)> list_document_deliveries_with_http_info(document_id, opts)

```ruby
begin
  # List Document Deliveries
  data, status_code, headers = api_instance.list_document_deliveries_with_http_info(document_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeliveriesListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->list_document_deliveries_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 50] |
| **cursor** | **String** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |

### Return type

[**DeliveriesListResponse**](DeliveriesListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_documents

> <DocumentsListResponse> list_documents(opts)

List Documents

List the stored documents on this account, newest first.  Use it to find a document's `id`, or to answer questions like \"which invoices are unpaid\" by filtering on `status` (`draft`, `finalized`, `sent`, `paid`, `void`, `archived`) and `document_type`. Every status is included unless you filter. For one document whose id you know, use `get_document`.  Returns `data`, a page of full document records — the same shape `get_document` returns, totals included — and `pagination`; while `pagination.has_more` is true, pass `pagination.next_cursor` as `cursor` for the next page.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
opts = {
  limit: 56, # Integer | How many items to return in this page. Fewer come back on the last page.
  cursor: 'cursor_example', # String | Where the page starts: the `pagination.next_cursor` from the previous page's response. Omit it for the first page; when `pagination.has_more` is false there are no more pages.
  document_type: 'document_type_example', # String | Only documents of this type: `invoice`, `credit_note`, `debit_note`, `quote`, `receipt`, `proforma`, `purchase_order` or `delivery_note`.
  status: 'status_example' # String | Only documents in this state: `draft`, `finalized`, `sent`, `paid`, `void` or `archived`.
}

begin
  # List Documents
  result = api_instance.list_documents(opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->list_documents: #{e}"
end
```

#### Using the list_documents_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentsListResponse>, Integer, Hash)> list_documents_with_http_info(opts)

```ruby
begin
  # List Documents
  data, status_code, headers = api_instance.list_documents_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentsListResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->list_documents_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **limit** | **Integer** | How many items to return in this page. Fewer come back on the last page. | [optional][default to 50] |
| **cursor** | **String** | Where the page starts: the &#x60;pagination.next_cursor&#x60; from the previous page&#39;s response. Omit it for the first page; when &#x60;pagination.has_more&#x60; is false there are no more pages. | [optional] |
| **document_type** | **String** | Only documents of this type: &#x60;invoice&#x60;, &#x60;credit_note&#x60;, &#x60;debit_note&#x60;, &#x60;quote&#x60;, &#x60;receipt&#x60;, &#x60;proforma&#x60;, &#x60;purchase_order&#x60; or &#x60;delivery_note&#x60;. | [optional] |
| **status** | **String** | Only documents in this state: &#x60;draft&#x60;, &#x60;finalized&#x60;, &#x60;sent&#x60;, &#x60;paid&#x60;, &#x60;void&#x60; or &#x60;archived&#x60;. | [optional] |

### Return type

[**DocumentsListResponse**](DocumentsListResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## mark_paid

> <DocumentResponse> mark_paid(document_id)

Mark Paid

Record that the document was paid in full.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.

begin
  # Mark Paid
  result = api_instance.mark_paid(document_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->mark_paid: #{e}"
end
```

#### Using the mark_paid_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentResponse>, Integer, Hash)> mark_paid_with_http_info(document_id)

```ruby
begin
  # Mark Paid
  data, status_code, headers = api_instance.mark_paid_with_http_info(document_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->mark_paid_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## mark_sent

> <DocumentResponse> mark_sent(document_id)

Mark Sent

Record that the document reached the customer.  **This does not send anything** — it only moves the status, for when the document was delivered by some means of your own. Use `send_document` to have us email it.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.

begin
  # Mark Sent
  result = api_instance.mark_sent(document_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->mark_sent: #{e}"
end
```

#### Using the mark_sent_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentResponse>, Integer, Hash)> mark_sent_with_http_info(document_id)

```ruby
begin
  # Mark Sent
  data, status_code, headers = api_instance.mark_sent_with_http_info(document_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->mark_sent_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## mark_unpaid

> <DocumentResponse> mark_unpaid(document_id)

Mark Unpaid

Undo `mark_paid`, returning the document to `sent`.  For a payment that was recorded in error or later reversed.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.

begin
  # Mark Unpaid
  result = api_instance.mark_unpaid(document_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->mark_unpaid: #{e}"
end
```

#### Using the mark_unpaid_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentResponse>, Integer, Hash)> mark_unpaid_with_http_info(document_id)

```ruby
begin
  # Mark Unpaid
  data, status_code, headers = api_instance.mark_unpaid_with_http_info(document_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->mark_unpaid_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## render_document

> <RenderResponse> render_document(document_render_request, opts)

Render Document

Render a document supplied inline to a PDF, without saving the document.  Use it when you hold the document yourself: pass the whole document — seller, buyer, line items — in `data` and the design in `template`, with no customer, business profile or stored document needed. To render a document stored here, use `create_document_render`. `seller` and `buyer` keep their meaning on every type: a `purchase_order` is issued by its `buyer` and sent to its `seller`, the supplier. Each call counts one render against the monthly quota; at the limit it is refused with 429 `quota_exceeded`. Check a body first with `validate_document` or `calculate_document`, which cost nothing.  Returns JSON with the render's `id`, `status`, `download_url` — signed, so it needs no API key — and `expires_at`. Ask for the PDF bytes instead with `output.delivery: \"binary\"` or `Accept: application/pdf`. Invalid input is a 422 naming the field.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_render_request = InvoicePDFs::DocumentRenderRequest.new({data: InvoicePDFs::DocumentInvoiceDataInput.new({invoice_number: 'INV-2026-001', issue_date: Date.parse('Mon Jul 20 00:00:00 UTC 2026'), currency: 'USD', seller: InvoicePDFs::DocumentPartyInput.new({name: 'Acme Corp'}), buyer: InvoicePDFs::DocumentPartyInput.new({name: 'Acme Corp'}), line_items: [InvoicePDFs::DocumentLineItemInput.new({name: 'Web Development', quantity: '2', unit_price: '150.00'})]}), template: InvoicePDFs::DocumentTemplateRef.new({id: 'tpl_graphite'})}) # DocumentRenderRequest | 
opts = {
  idempotency_key: 'idempotency_key_example' # String | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection.
}

begin
  # Render Document
  result = api_instance.render_document(document_render_request, opts)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->render_document: #{e}"
end
```

#### Using the render_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<RenderResponse>, Integer, Hash)> render_document_with_http_info(document_render_request, opts)

```ruby
begin
  # Render Document
  data, status_code, headers = api_instance.render_document_with_http_info(document_render_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <RenderResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->render_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_render_request** | [**DocumentRenderRequest**](DocumentRenderRequest.md) |  |  |
| **idempotency_key** | **String** | Any unique string you choose, such as a UUID. Retrying with the same key and the same body within 24 hours returns the first response instead of doing the work again; the same key with a different body is refused with 409. Omit it to send without that protection. | [optional] |

### Return type

[**RenderResponse**](RenderResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/pdf


## restore_document

> <DocumentResponse> restore_document(document_id)

Restore Document

Bring an archived document back to the status it was archived from.  A voided document comes back `void` and a paid one `paid`: archiving files a document away, it does not change what happened to it.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.

begin
  # Restore Document
  result = api_instance.restore_document(document_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->restore_document: #{e}"
end
```

#### Using the restore_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentResponse>, Integer, Hash)> restore_document_with_http_info(document_id)

```ruby
begin
  # Restore Document
  data, status_code, headers = api_instance.restore_document_with_http_info(document_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->restore_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## send_document

> <DeliveryResponse> send_document(document_id, delivery_send_request)

Send Document

Email a finalized document to its recipients, with its PDF attached.  Use it once a document is finalized. To finalize and send in one call, use `issue_document`. A `draft`, `void` or `archived` document is refused with 409. With `attach_pdf` true (the default) the final PDF is attached: the newest render made since the document was finalized, or, when there is none (only a draft preview, or no render at all), a fresh one made now, which counts one render against the monthly quota. A draft preview is never emailed. Send `attach_pdf: false` to email without a PDF. Files attached to the document (`create_document_attachment`) go with the email either way, after the PDF; more than 20 MB of them is refused with 422. Recipients are the `to` addresses you pass, not looked up from the customer. This emails a real person and cannot be recalled.  Returns 202 with `data`, the delivery in `queued`: the mail goes out in the background and is retried on a transient failure. Check the outcome later with `get_delivery`.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.
delivery_send_request = InvoicePDFs::DeliverySendRequest.new({to: ["client@example.com"]}) # DeliverySendRequest | 

begin
  # Send Document
  result = api_instance.send_document(document_id, delivery_send_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->send_document: #{e}"
end
```

#### Using the send_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DeliveryResponse>, Integer, Hash)> send_document_with_http_info(document_id, delivery_send_request)

```ruby
begin
  # Send Document
  data, status_code, headers = api_instance.send_document_with_http_info(document_id, delivery_send_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DeliveryResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->send_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **delivery_send_request** | [**DeliverySendRequest**](DeliverySendRequest.md) |  |  |

### Return type

[**DeliveryResponse**](DeliveryResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## update_document

> <DocumentResponse> update_document(document_id, document_patch_request)

Update Document

Change a stored document while it is still a `draft`.  Use it to fix a draft before finalizing it. A document that has moved past `draft` is a record of what was issued and is refused with 409: to correct an issued invoice, issue a credit note instead. Only the fields you send change — omit one to leave it alone, send `null` to clear it — and a list you send, such as `line_items`, replaces the stored list whole. Totals are recomputed from the result.  Returns `data`, the document as it now stands, with its new `totals`. An unknown id is a 404.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.
document_patch_request = InvoicePDFs::DocumentPatchRequest.new # DocumentPatchRequest | 

begin
  # Update Document
  result = api_instance.update_document(document_id, document_patch_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->update_document: #{e}"
end
```

#### Using the update_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentResponse>, Integer, Hash)> update_document_with_http_info(document_id, document_patch_request)

```ruby
begin
  # Update Document
  data, status_code, headers = api_instance.update_document_with_http_info(document_id, document_patch_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->update_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **document_patch_request** | [**DocumentPatchRequest**](DocumentPatchRequest.md) |  |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## validate_document

> <DocumentValidateResponse> validate_document(document_validate_request)

Validate Document

Check that a document body is well-formed, without pricing, saving or rendering it.  Use it to test a payload before `render_document` — it is the cheapest of the three stateless operations and costs no render. It checks structure and arithmetic inputs: required fields, decimal strings, non-negative quantities. It does not check e-invoicing rules; use `validate_compliance` for those. For the totals, use `calculate_document`.  Returns `data: {\"valid\": true}` when the body is well-formed. When it is not, the answer is a 422 error naming the field and what is wrong with it.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_validate_request = InvoicePDFs::DocumentValidateRequest.new({data: InvoicePDFs::DocumentInvoiceDataInput.new({invoice_number: 'INV-2026-001', issue_date: Date.parse('Mon Jul 20 00:00:00 UTC 2026'), currency: 'USD', seller: InvoicePDFs::DocumentPartyInput.new({name: 'Acme Corp'}), buyer: InvoicePDFs::DocumentPartyInput.new({name: 'Acme Corp'}), line_items: [InvoicePDFs::DocumentLineItemInput.new({name: 'Web Development', quantity: '2', unit_price: '150.00'})]})}) # DocumentValidateRequest | 

begin
  # Validate Document
  result = api_instance.validate_document(document_validate_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->validate_document: #{e}"
end
```

#### Using the validate_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentValidateResponse>, Integer, Hash)> validate_document_with_http_info(document_validate_request)

```ruby
begin
  # Validate Document
  data, status_code, headers = api_instance.validate_document_with_http_info(document_validate_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentValidateResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->validate_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_validate_request** | [**DocumentValidateRequest**](DocumentValidateRequest.md) |  |  |

### Return type

[**DocumentValidateResponse**](DocumentValidateResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## void_document

> <DocumentResponse> void_document(document_id)

Void Document

Cancel a document that was issued.  Voiding is how a finalized document is withdrawn, since it cannot be deleted. The PDF renders with a `VOID` mark from then on, so a copy already sent is distinguishable from the live one.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::DocumentsApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.

begin
  # Void Document
  result = api_instance.void_document(document_id)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->void_document: #{e}"
end
```

#### Using the void_document_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentResponse>, Integer, Hash)> void_document_with_http_info(document_id)

```ruby
begin
  # Void Document
  data, status_code, headers = api_instance.void_document_with_http_info(document_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling DocumentsApi->void_document_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |

### Return type

[**DocumentResponse**](DocumentResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

