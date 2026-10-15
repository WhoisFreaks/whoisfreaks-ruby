# WhoisFreaks::DatabasesASNWHOISApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**db_asn_whois**](DatabasesASNWHOISApi.md#db_asn_whois) | **GET** /v3.3/download/snapshot/asn/whois | ASN WHOIS Snapshot |
| [**db_asn_whois_status**](DatabasesASNWHOISApi.md#db_asn_whois_status) | **GET** /v3.3/status/snapshot/asn/whois | ASN WHOIS Snapshot Status |


## db_asn_whois

> File db_asn_whois(date)

ASN WHOIS Snapshot

ASN WHOIS Snapshot. Returns the file/snapshot described by this operation.

### Examples

```ruby
require 'time'
require 'whoisfreaks'
# setup authorization
WhoisFreaks.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['apiKey'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['apiKey'] = 'Bearer'
end

api_instance = WhoisFreaks::DatabasesASNWHOISApi.new
date = Date.parse('2026-10-01') # Date | 

begin
  # ASN WHOIS Snapshot
  result = api_instance.db_asn_whois(date)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesASNWHOISApi->db_asn_whois: #{e}"
end
```

#### Using the db_asn_whois_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> db_asn_whois_with_http_info(date)

```ruby
begin
  # ASN WHOIS Snapshot
  data, status_code, headers = api_instance.db_asn_whois_with_http_info(date)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesASNWHOISApi->db_asn_whois_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** |  |  |

### Return type

**File**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream, application/json


## db_asn_whois_status

> <SnapshotStatus> db_asn_whois_status

ASN WHOIS Snapshot Status

ASN WHOIS Snapshot Status. Returns the file/snapshot described by this operation.

### Examples

```ruby
require 'time'
require 'whoisfreaks'
# setup authorization
WhoisFreaks.configure do |config|
  # Configure API key authorization: ApiKeyAuth
  config.api_key['apiKey'] = 'YOUR API KEY'
  # Uncomment the following line to set a prefix for the API key, e.g. 'Bearer' (defaults to nil)
  # config.api_key_prefix['apiKey'] = 'Bearer'
end

api_instance = WhoisFreaks::DatabasesASNWHOISApi.new

begin
  # ASN WHOIS Snapshot Status
  result = api_instance.db_asn_whois_status
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesASNWHOISApi->db_asn_whois_status: #{e}"
end
```

#### Using the db_asn_whois_status_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SnapshotStatus>, Integer, Hash)> db_asn_whois_status_with_http_info

```ruby
begin
  # ASN WHOIS Snapshot Status
  data, status_code, headers = api_instance.db_asn_whois_status_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SnapshotStatus>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesASNWHOISApi->db_asn_whois_status_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**SnapshotStatus**](SnapshotStatus.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

