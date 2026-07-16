# WhoisFreaks::DatabasesIPSecurityApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**db_ip_security**](DatabasesIPSecurityApi.md#db_ip_security) | **GET** /v3.3/download/snapshot/ip/security | IP Security Snapshot |
| [**db_ip_security_status**](DatabasesIPSecurityApi.md#db_ip_security_status) | **GET** /v3.3/status/snapshot/ip/security | IP Security Snapshot Status |


## db_ip_security

> File db_ip_security(date)

IP Security Snapshot

IP Security Snapshot. Returns the file/snapshot described by this operation.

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

api_instance = WhoisFreaks::DatabasesIPSecurityApi.new
date = Date.parse('2013-10-20') # Date | 

begin
  # IP Security Snapshot
  result = api_instance.db_ip_security(date)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesIPSecurityApi->db_ip_security: #{e}"
end
```

#### Using the db_ip_security_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> db_ip_security_with_http_info(date)

```ruby
begin
  # IP Security Snapshot
  data, status_code, headers = api_instance.db_ip_security_with_http_info(date)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesIPSecurityApi->db_ip_security_with_http_info: #{e}"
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


## db_ip_security_status

> <SnapshotStatus> db_ip_security_status

IP Security Snapshot Status

IP Security Snapshot Status. Returns the file/snapshot described by this operation.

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

api_instance = WhoisFreaks::DatabasesIPSecurityApi.new

begin
  # IP Security Snapshot Status
  result = api_instance.db_ip_security_status
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesIPSecurityApi->db_ip_security_status: #{e}"
end
```

#### Using the db_ip_security_status_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SnapshotStatus>, Integer, Hash)> db_ip_security_status_with_http_info

```ruby
begin
  # IP Security Snapshot Status
  data, status_code, headers = api_instance.db_ip_security_status_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SnapshotStatus>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesIPSecurityApi->db_ip_security_status_with_http_info: #{e}"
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

