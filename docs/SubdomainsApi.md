# WhoisFreaks::SubdomainsApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**subdomains**](SubdomainsApi.md#subdomains) | **GET** /v1.0/subdomains | Subdomains Lookup |


## subdomains

> <SubdomainsResponse> subdomains(domain, opts)

Subdomains Lookup

All subdomains including nested. 2 credits per query.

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

api_instance = WhoisFreaks::SubdomainsApi.new
domain = 'whoisfreaks.com' # String | 
opts = {
  after: Date.parse('2026-01-01'), # Date | 
  before: Date.parse('2026-10-01'), # Date | 
  status: 'active', # String | 
  page: 1, # Integer | 
  format: 'json' # String | 
}

begin
  # Subdomains Lookup
  result = api_instance.subdomains(domain, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling SubdomainsApi->subdomains: #{e}"
end
```

#### Using the subdomains_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SubdomainsResponse>, Integer, Hash)> subdomains_with_http_info(domain, opts)

```ruby
begin
  # Subdomains Lookup
  data, status_code, headers = api_instance.subdomains_with_http_info(domain, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SubdomainsResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling SubdomainsApi->subdomains_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain** | **String** |  |  |
| **after** | **Date** |  | [optional] |
| **before** | **Date** |  | [optional] |
| **status** | **String** |  | [optional] |
| **page** | **Integer** |  | [optional][default to 1] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**SubdomainsResponse**](SubdomainsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

