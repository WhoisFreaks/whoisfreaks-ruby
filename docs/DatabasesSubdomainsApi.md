# WhoisFreaks::DatabasesSubdomainsApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**db_subdomains_daily**](DatabasesSubdomainsApi.md#db_subdomains_daily) | **GET** /v3.2/download/dbupdate/daily/subdomains | Subdomains Daily |
| [**db_subdomains_monthly**](DatabasesSubdomainsApi.md#db_subdomains_monthly) | **GET** /v3.2/download/dbupdate/monthly/subdomains | Subdomains Monthly |
| [**db_subdomains_weekly**](DatabasesSubdomainsApi.md#db_subdomains_weekly) | **GET** /v3.2/download/dbupdate/weekly/subdomains | Subdomains Weekly |


## db_subdomains_daily

> File db_subdomains_daily(opts)

Subdomains Daily

Subdomains Daily. Returns the file/snapshot described by this operation.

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

api_instance = WhoisFreaks::DatabasesSubdomainsApi.new
opts = {
  date: Date.parse('2026-10-01') # Date | yyyy-MM-dd; omit for latest
}

begin
  # Subdomains Daily
  result = api_instance.db_subdomains_daily(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesSubdomainsApi->db_subdomains_daily: #{e}"
end
```

#### Using the db_subdomains_daily_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> db_subdomains_daily_with_http_info(opts)

```ruby
begin
  # Subdomains Daily
  data, status_code, headers = api_instance.db_subdomains_daily_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesSubdomainsApi->db_subdomains_daily_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd; omit for latest | [optional] |

### Return type

**File**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream, application/json


## db_subdomains_monthly

> File db_subdomains_monthly(opts)

Subdomains Monthly

Subdomains Monthly. Returns the file/snapshot described by this operation.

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

api_instance = WhoisFreaks::DatabasesSubdomainsApi.new
opts = {
  date: Date.parse('2026-10-01') # Date | yyyy-MM-dd; omit for latest
}

begin
  # Subdomains Monthly
  result = api_instance.db_subdomains_monthly(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesSubdomainsApi->db_subdomains_monthly: #{e}"
end
```

#### Using the db_subdomains_monthly_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> db_subdomains_monthly_with_http_info(opts)

```ruby
begin
  # Subdomains Monthly
  data, status_code, headers = api_instance.db_subdomains_monthly_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesSubdomainsApi->db_subdomains_monthly_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd; omit for latest | [optional] |

### Return type

**File**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream, application/json


## db_subdomains_weekly

> File db_subdomains_weekly(opts)

Subdomains Weekly

Subdomains Weekly. Returns the file/snapshot described by this operation.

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

api_instance = WhoisFreaks::DatabasesSubdomainsApi.new
opts = {
  date: Date.parse('2026-10-01') # Date | yyyy-MM-dd; omit for latest
}

begin
  # Subdomains Weekly
  result = api_instance.db_subdomains_weekly(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesSubdomainsApi->db_subdomains_weekly: #{e}"
end
```

#### Using the db_subdomains_weekly_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> db_subdomains_weekly_with_http_info(opts)

```ruby
begin
  # Subdomains Weekly
  data, status_code, headers = api_instance.db_subdomains_weekly_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesSubdomainsApi->db_subdomains_weekly_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd; omit for latest | [optional] |

### Return type

**File**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream, application/json

