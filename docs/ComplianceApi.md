# InvoicePDFs::ComplianceApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**download_document_xml**](ComplianceApi.md#download_document_xml) | **GET** /api/v1/documents/{document_id}/xml | Download Document Xml |
| [**render_document_xml**](ComplianceApi.md#render_document_xml) | **POST** /api/v1/documents/xml | Render Document Xml |
| [**validate_compliance**](ComplianceApi.md#validate_compliance) | **POST** /api/v1/documents/validate-compliance | Validate Compliance |


## download_document_xml

> String download_document_xml(document_id, profile)

Download Document Xml

The e-invoicing XML for a document already stored here.  Use it to get the file to send through a Peppol access point or to a German public buyer. The XML is only produced for a document that passes the `profile`'s check, the one `validate_compliance` runs on the document's `data`; warnings do not block.  Returns the XML itself (`application/xml`), named after the document number and profile. A document that fails the check is a 422 `compliance_failed` producing no XML, whose `details` list every fatal violation (`rule`, `path`, `message`, `severity`, `ruleset`). Any other 422 explains a refusal: an unknown `profile`, a document type with no e-invoice form, or a document that states no `tax_scheme`.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::ComplianceApi.new
document_id = 'document_id_example' # String | The document's `id`, as returned when it was created or listed.
profile = 'peppol_bis_billing_3' # String | Which ruleset to write this against. No default: a document valid under one can be rejected by another, so the choice is the request.

begin
  # Download Document Xml
  result = api_instance.download_document_xml(document_id, profile)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ComplianceApi->download_document_xml: #{e}"
end
```

#### Using the download_document_xml_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> download_document_xml_with_http_info(document_id, profile)

```ruby
begin
  # Download Document Xml
  data, status_code, headers = api_instance.download_document_xml_with_http_info(document_id, profile)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ComplianceApi->download_document_xml_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_id** | **String** | The document&#39;s &#x60;id&#x60;, as returned when it was created or listed. |  |
| **profile** | **String** | Which ruleset to write this against. No default: a document valid under one can be rejected by another, so the choice is the request. |  |

### Return type

**String**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/xml, application/json


## render_document_xml

> String render_document_xml(document_compliance_request)

Render Document Xml

Produce the e-invoicing XML for a document supplied inline, without saving a document.  Use it to get the file to send through a Peppol access point or to a German public buyer. Takes the same body as `validate_compliance` and runs the same check: the XML is only produced for a document that passes it. Warnings do not block. For a document stored here, use `download_document_xml`.  The syntax follows from `profile` — UBL for Peppol BIS and `xrechnung_ubl`, CII for Factur-X and `xrechnung_cii` — so it is not a separate input.  Returns the XML itself (`application/xml`), named after the document number and profile. A document that fails the check is a 422 `compliance_failed` producing no XML, whose `details` list every fatal violation (`rule`, `path`, `message`, `severity`, `ruleset`). Any other 422 explains a refusal: an unknown `profile`, a `document_type` with no e-invoice form (invoices and credit notes have one), a document that states no `tax_scheme`, or invalid arithmetic.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::ComplianceApi.new
document_compliance_request = InvoicePDFs::DocumentComplianceRequest.new({data: InvoicePDFs::DocumentInvoiceDataInput.new({invoice_number: 'INV-2026-001', issue_date: Date.parse('Mon Jul 20 00:00:00 UTC 2026'), currency: 'USD', seller: InvoicePDFs::DocumentPartyInput.new({name: 'Acme Corp'}), buyer: InvoicePDFs::DocumentPartyInput.new({name: 'Acme Corp'}), line_items: [InvoicePDFs::DocumentLineItemInput.new({name: 'Web Development', quantity: '2', unit_price: '150.00'})]}), profile: 'peppol_bis_billing_3'}) # DocumentComplianceRequest | 

begin
  # Render Document Xml
  result = api_instance.render_document_xml(document_compliance_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ComplianceApi->render_document_xml: #{e}"
end
```

#### Using the render_document_xml_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> render_document_xml_with_http_info(document_compliance_request)

```ruby
begin
  # Render Document Xml
  data, status_code, headers = api_instance.render_document_xml_with_http_info(document_compliance_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ComplianceApi->render_document_xml_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_compliance_request** | [**DocumentComplianceRequest**](DocumentComplianceRequest.md) |  |  |

### Return type

**String**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/xml, application/json


## validate_compliance

> <DocumentComplianceResponse> validate_compliance(document_compliance_request)

Validate Compliance

Check a document against an e-invoicing ruleset, without rendering it or saving a document.  Use it before sending an e-invoice — Peppol, XRechnung, Factur-X — and before `render_document` with `format: facturx_pdf`, which refuses a document that fails. It costs no render and creates no document, so check every document. Like every API call, the request and response are kept in your account's API log. Takes the same body as `render_document_xml`, which produces the XML once this passes. For structure only, `validate_document` is cheaper.  Two tiers run. The mandatory-field check names a field of the request to change; Schematron then serializes the document and runs the published rules at the version in `ruleset_version` — the artefacts an access point runs — so a finding quotes the rule id a rejection notice would quote.  Returns `data`: `valid` (nothing fatal found), `fully_checked` (every ruleset ran), `rulesets` (what ran), `in_scope`, and `violations`, each with `rule`, `path`, `message`, `severity` and `ruleset`; warnings do not make a document invalid. An unknown `profile` is a 422 listing the valid ones, as is a body whose arithmetic is invalid.

### Examples

```ruby
require 'time'
require 'invoicepdfs'
# setup authorization
InvoicePDFs.configure do |config|
  # Configure Bearer authorization: HTTPBearer
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = InvoicePDFs::ComplianceApi.new
document_compliance_request = InvoicePDFs::DocumentComplianceRequest.new({data: InvoicePDFs::DocumentInvoiceDataInput.new({invoice_number: 'INV-2026-001', issue_date: Date.parse('Mon Jul 20 00:00:00 UTC 2026'), currency: 'USD', seller: InvoicePDFs::DocumentPartyInput.new({name: 'Acme Corp'}), buyer: InvoicePDFs::DocumentPartyInput.new({name: 'Acme Corp'}), line_items: [InvoicePDFs::DocumentLineItemInput.new({name: 'Web Development', quantity: '2', unit_price: '150.00'})]}), profile: 'peppol_bis_billing_3'}) # DocumentComplianceRequest | 

begin
  # Validate Compliance
  result = api_instance.validate_compliance(document_compliance_request)
  p result
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ComplianceApi->validate_compliance: #{e}"
end
```

#### Using the validate_compliance_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DocumentComplianceResponse>, Integer, Hash)> validate_compliance_with_http_info(document_compliance_request)

```ruby
begin
  # Validate Compliance
  data, status_code, headers = api_instance.validate_compliance_with_http_info(document_compliance_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DocumentComplianceResponse>
rescue InvoicePDFs::ApiError => e
  puts "Error when calling ComplianceApi->validate_compliance_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **document_compliance_request** | [**DocumentComplianceRequest**](DocumentComplianceRequest.md) |  |  |

### Return type

[**DocumentComplianceResponse**](DocumentComplianceResponse.md)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

