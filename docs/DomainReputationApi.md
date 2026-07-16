# WhoisFreaks::DomainReputationApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**domain_reputation**](DomainReputationApi.md#domain_reputation) | **GET** /v1/domain/security | Domain Reputation Lookup |


## domain_reputation

> <DomainReputationResponse> domain_reputation(domain_name, opts)

Domain Reputation Lookup

Real-time domain threat assessment. Returns risk verdict, trust score, DGA analysis, threat intelligence matches, and security signals. 1 credit.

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

api_instance = WhoisFreaks::DomainReputationApi.new
domain_name = 'amazon.com' # String | The domain name to assess
opts = {
  format: 'json' # String | 
}

begin
  # Domain Reputation Lookup
  result = api_instance.domain_reputation(domain_name, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DomainReputationApi->domain_reputation: #{e}"
end
```

#### Using the domain_reputation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DomainReputationResponse>, Integer, Hash)> domain_reputation_with_http_info(domain_name, opts)

```ruby
begin
  # Domain Reputation Lookup
  data, status_code, headers = api_instance.domain_reputation_with_http_info(domain_name, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DomainReputationResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DomainReputationApi->domain_reputation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** | The domain name to assess |  |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**DomainReputationResponse**](DomainReputationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

