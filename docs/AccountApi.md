# WhoisFreaks::AccountApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**account_usage**](AccountApi.md#account_usage) | **GET** /v1.0/whoisapi/usage | Account Usage |
| [**database_file_status**](AccountApi.md#database_file_status) | **GET** /v3.4/status | Database File Status (Public) |
| [**rotate_api_key**](AccountApi.md#rotate_api_key) | **GET** /v1.0/api-key/rotate | Rotate API Key |


## account_usage

> <AccountUsageResponse> account_usage

Account Usage

Account Usage. Returns the file/snapshot described by this operation.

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

api_instance = WhoisFreaks::AccountApi.new

begin
  # Account Usage
  result = api_instance.account_usage
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling AccountApi->account_usage: #{e}"
end
```

#### Using the account_usage_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AccountUsageResponse>, Integer, Hash)> account_usage_with_http_info

```ruby
begin
  # Account Usage
  data, status_code, headers = api_instance.account_usage_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AccountUsageResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling AccountApi->account_usage_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**AccountUsageResponse**](AccountUsageResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## database_file_status

> <DatabaseFileStatus> database_file_status

Database File Status (Public)

No API key required. Returns freshness of all downloadable files.

### Examples

```ruby
require 'time'
require 'whoisfreaks'

api_instance = WhoisFreaks::AccountApi.new

begin
  # Database File Status (Public)
  result = api_instance.database_file_status
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling AccountApi->database_file_status: #{e}"
end
```

#### Using the database_file_status_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DatabaseFileStatus>, Integer, Hash)> database_file_status_with_http_info

```ruby
begin
  # Database File Status (Public)
  data, status_code, headers = api_instance.database_file_status_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DatabaseFileStatus>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling AccountApi->database_file_status_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**DatabaseFileStatus**](DatabaseFileStatus.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## rotate_api_key

> String rotate_api_key

Rotate API Key

Replaces your API key with a new one. The old key keeps working for 7 more days, and the key cannot be rotated again until then.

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

api_instance = WhoisFreaks::AccountApi.new

begin
  # Rotate API Key
  result = api_instance.rotate_api_key
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling AccountApi->rotate_api_key: #{e}"
end
```

#### Using the rotate_api_key_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> rotate_api_key_with_http_info

```ruby
begin
  # Rotate API Key
  data, status_code, headers = api_instance.rotate_api_key_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling AccountApi->rotate_api_key_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain

