# WhoisFreaks::WHOISApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**bulk_whois**](WHOISApi.md#bulk_whois) | **POST** /v2.0/bulkwhois/live | Bulk WHOIS Lookup |
| [**whois_history**](WHOISApi.md#whois_history) | **GET** /v2.0/whois/history | Historical WHOIS records for a domain |
| [**whois_live**](WHOISApi.md#whois_live) | **GET** /v2.0/whois/live | Live WHOIS Lookup |
| [**whois_reverse**](WHOISApi.md#whois_reverse) | **GET** /v2.0/whois/reverse | Reverse WHOIS lookup by keyword |


## bulk_whois

> <BulkWhoisResponse> bulk_whois(bulk_whois_request, opts)

Bulk WHOIS Lookup

Up to 100 domains in one request. 1 credit per successful domain.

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

api_instance = WhoisFreaks::WHOISApi.new
bulk_whois_request = WhoisFreaks::BulkWhoisRequest.new({domain_names: ['domain_names_example']}) # BulkWhoisRequest | 
opts = {
  format: 'json' # String | 
}

begin
  # Bulk WHOIS Lookup
  result = api_instance.bulk_whois(bulk_whois_request, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling WHOISApi->bulk_whois: #{e}"
end
```

#### Using the bulk_whois_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BulkWhoisResponse>, Integer, Hash)> bulk_whois_with_http_info(bulk_whois_request, opts)

```ruby
begin
  # Bulk WHOIS Lookup
  data, status_code, headers = api_instance.bulk_whois_with_http_info(bulk_whois_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BulkWhoisResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling WHOISApi->bulk_whois_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **bulk_whois_request** | [**BulkWhoisRequest**](BulkWhoisRequest.md) |  |  |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**BulkWhoisResponse**](BulkWhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## whois_history

> <WhoisHistoricalResponse> whois_history(domain_name, opts)

Historical WHOIS records for a domain

Every WHOIS record captured for the domain since 1986, in one response (no pagination). Cost 2 credits.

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

api_instance = WhoisFreaks::WHOISApi.new
domain_name = 'whoisfreaks.com' # String | Domain to fetch historical WHOIS records for
opts = {
  format: 'json' # String | 
}

begin
  # Historical WHOIS records for a domain
  result = api_instance.whois_history(domain_name, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling WHOISApi->whois_history: #{e}"
end
```

#### Using the whois_history_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WhoisHistoricalResponse>, Integer, Hash)> whois_history_with_http_info(domain_name, opts)

```ruby
begin
  # Historical WHOIS records for a domain
  data, status_code, headers = api_instance.whois_history_with_http_info(domain_name, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WhoisHistoricalResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling WHOISApi->whois_history_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** | Domain to fetch historical WHOIS records for |  |
| **format** | **String** |  | [optional] |

### Return type

[**WhoisHistoricalResponse**](WhoisHistoricalResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## whois_live

> <WhoisResponse> whois_live(domain_name, opts)

Live WHOIS Lookup

Real-time WHOIS lookup from authoritative servers. Cost 1 credit.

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

api_instance = WhoisFreaks::WHOISApi.new
domain_name = 'whoisfreaks.com' # String | 
opts = {
  format: 'json' # String | 
}

begin
  # Live WHOIS Lookup
  result = api_instance.whois_live(domain_name, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling WHOISApi->whois_live: #{e}"
end
```

#### Using the whois_live_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<WhoisResponse>, Integer, Hash)> whois_live_with_http_info(domain_name, opts)

```ruby
begin
  # Live WHOIS Lookup
  data, status_code, headers = api_instance.whois_live_with_http_info(domain_name, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <WhoisResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling WHOISApi->whois_live_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** |  |  |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**WhoisResponse**](WhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## whois_reverse

> <ReverseWhoisResponse> whois_reverse(keyword, opts)

Reverse WHOIS lookup by keyword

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

api_instance = WhoisFreaks::WHOISApi.new
keyword = 'whoisfreaks' # String | Keyword to search across WHOIS records
opts = {
  page: 1, # Integer | Page number
  format: 'json' # String | 
}

begin
  # Reverse WHOIS lookup by keyword
  result = api_instance.whois_reverse(keyword, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling WHOISApi->whois_reverse: #{e}"
end
```

#### Using the whois_reverse_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ReverseWhoisResponse>, Integer, Hash)> whois_reverse_with_http_info(keyword, opts)

```ruby
begin
  # Reverse WHOIS lookup by keyword
  data, status_code, headers = api_instance.whois_reverse_with_http_info(keyword, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ReverseWhoisResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling WHOISApi->whois_reverse_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **keyword** | **String** | Keyword to search across WHOIS records |  |
| **page** | **Integer** | Page number | [optional] |
| **format** | **String** |  | [optional] |

### Return type

[**ReverseWhoisResponse**](ReverseWhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

