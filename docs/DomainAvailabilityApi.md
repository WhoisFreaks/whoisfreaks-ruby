# WhoisFreaks::DomainAvailabilityApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**bulk_domain_availability_v2**](DomainAvailabilityApi.md#bulk_domain_availability_v2) | **POST** /v2.0/domain/availability | Bulk Domain Availability Check |
| [**bulk_domain_availability_v3**](DomainAvailabilityApi.md#bulk_domain_availability_v3) | **POST** /v3.0/domain/availability | Bulk Domain Availability Check with Lifecycle Stage (v3.0) |
| [**domain_availability_v2**](DomainAvailabilityApi.md#domain_availability_v2) | **GET** /v2.0/domain/availability | Domain Availability Check with Suggestions |
| [**domain_availability_v3**](DomainAvailabilityApi.md#domain_availability_v3) | **GET** /v3.0/domain/availability | Domain Availability Check with Lifecycle Stage (v3.0) |


## bulk_domain_availability_v2

> <BulkDomainAvailabilityResponse> bulk_domain_availability_v2(bulk_domain_availability_request, opts)

Bulk Domain Availability Check

Two bulk modes. Mode 1: POST domainNames array. Mode 2: POST tld array plus domain query param. Max 100 domains per request. 1 credit per domain checked.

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

api_instance = WhoisFreaks::DomainAvailabilityApi.new
bulk_domain_availability_request = WhoisFreaks::BulkDomainAvailabilityRequest.new # BulkDomainAvailabilityRequest | 
opts = {
  domain: 'google.com', # String | Required for TLD-mode bulk check (base domain).
  format: 'json' # String | 
}

begin
  # Bulk Domain Availability Check
  result = api_instance.bulk_domain_availability_v2(bulk_domain_availability_request, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DomainAvailabilityApi->bulk_domain_availability_v2: #{e}"
end
```

#### Using the bulk_domain_availability_v2_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BulkDomainAvailabilityResponse>, Integer, Hash)> bulk_domain_availability_v2_with_http_info(bulk_domain_availability_request, opts)

```ruby
begin
  # Bulk Domain Availability Check
  data, status_code, headers = api_instance.bulk_domain_availability_v2_with_http_info(bulk_domain_availability_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BulkDomainAvailabilityResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DomainAvailabilityApi->bulk_domain_availability_v2_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **bulk_domain_availability_request** | [**BulkDomainAvailabilityRequest**](BulkDomainAvailabilityRequest.md) |  |  |
| **domain** | **String** | Required for TLD-mode bulk check (base domain). | [optional] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**BulkDomainAvailabilityResponse**](BulkDomainAvailabilityResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## bulk_domain_availability_v3

> <BulkDomainAvailabilityResponseV3> bulk_domain_availability_v3(bulk_domain_availability_request, opts)

Bulk Domain Availability Check with Lifecycle Stage (v3.0)

Two bulk modes. Mode 1: POST domainNames array. Mode 2: POST tld array plus domain query param. Max 100 domains per request. Same request as v2.0; each UNAVAILABLE domain also returns lifecycle_stage, expiry_date and domain_status. 1 credit per domain checked.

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

api_instance = WhoisFreaks::DomainAvailabilityApi.new
bulk_domain_availability_request = WhoisFreaks::BulkDomainAvailabilityRequest.new # BulkDomainAvailabilityRequest | 
opts = {
  domain: 'whoisfreaks.com', # String | Required for TLD-mode bulk check (base domain).
  format: 'json' # String | 
}

begin
  # Bulk Domain Availability Check with Lifecycle Stage (v3.0)
  result = api_instance.bulk_domain_availability_v3(bulk_domain_availability_request, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DomainAvailabilityApi->bulk_domain_availability_v3: #{e}"
end
```

#### Using the bulk_domain_availability_v3_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BulkDomainAvailabilityResponseV3>, Integer, Hash)> bulk_domain_availability_v3_with_http_info(bulk_domain_availability_request, opts)

```ruby
begin
  # Bulk Domain Availability Check with Lifecycle Stage (v3.0)
  data, status_code, headers = api_instance.bulk_domain_availability_v3_with_http_info(bulk_domain_availability_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BulkDomainAvailabilityResponseV3>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DomainAvailabilityApi->bulk_domain_availability_v3_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **bulk_domain_availability_request** | [**BulkDomainAvailabilityRequest**](BulkDomainAvailabilityRequest.md) |  |  |
| **domain** | **String** | Required for TLD-mode bulk check (base domain). | [optional] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**BulkDomainAvailabilityResponseV3**](BulkDomainAvailabilityResponseV3.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## domain_availability_v2

> <DomainAvailabilityResponse> domain_availability_v2(domain, opts)

Domain Availability Check with Suggestions

Check availability of a single domain and optionally get suggestions across multiple TLDs. 1 credit per domain checked. sug=false checks only the queried domain; sug=true returns up to `count` (max 100) TLD suggestions.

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

api_instance = WhoisFreaks::DomainAvailabilityApi.new
domain = 'google.com' # String | The domain name to check
opts = {
  sug: true, # Boolean | Whether to return TLD suggestions alongside the queried domain.
  count: 56, # Integer | Number of TLD suggestions to return when sug=true. Maximum is 100.
  format: 'json' # String | 
}

begin
  # Domain Availability Check with Suggestions
  result = api_instance.domain_availability_v2(domain, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DomainAvailabilityApi->domain_availability_v2: #{e}"
end
```

#### Using the domain_availability_v2_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DomainAvailabilityResponse>, Integer, Hash)> domain_availability_v2_with_http_info(domain, opts)

```ruby
begin
  # Domain Availability Check with Suggestions
  data, status_code, headers = api_instance.domain_availability_v2_with_http_info(domain, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DomainAvailabilityResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DomainAvailabilityApi->domain_availability_v2_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain** | **String** | The domain name to check |  |
| **sug** | **Boolean** | Whether to return TLD suggestions alongside the queried domain. | [optional][default to false] |
| **count** | **Integer** | Number of TLD suggestions to return when sug&#x3D;true. Maximum is 100. | [optional][default to 5] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**DomainAvailabilityResponse**](DomainAvailabilityResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## domain_availability_v3

> <DomainAvailabilityResponseV3> domain_availability_v3(domain, opts)

Domain Availability Check with Lifecycle Stage (v3.0)

Check availability of a single domain and optionally get suggestions across multiple TLDs. Same request as v2.0; for each UNAVAILABLE domain v3.0 also returns lifecycle_stage, expiry_date and domain_status from the live WHOIS lookup, at the same credit cost. 1 credit per domain checked. sug=false checks only the queried domain; sug=true returns up to `count` (max 100) TLD suggestions.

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

api_instance = WhoisFreaks::DomainAvailabilityApi.new
domain = 'whoisfreaks.com' # String | The domain name to check
opts = {
  sug: true, # Boolean | Whether to return TLD suggestions alongside the queried domain.
  count: 56, # Integer | Number of TLD suggestions to return when sug=true, from 5 to 100. A value below 5 is treated as 5.
  format: 'json' # String | 
}

begin
  # Domain Availability Check with Lifecycle Stage (v3.0)
  result = api_instance.domain_availability_v3(domain, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DomainAvailabilityApi->domain_availability_v3: #{e}"
end
```

#### Using the domain_availability_v3_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DomainAvailabilityResponseV3>, Integer, Hash)> domain_availability_v3_with_http_info(domain, opts)

```ruby
begin
  # Domain Availability Check with Lifecycle Stage (v3.0)
  data, status_code, headers = api_instance.domain_availability_v3_with_http_info(domain, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DomainAvailabilityResponseV3>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DomainAvailabilityApi->domain_availability_v3_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain** | **String** | The domain name to check |  |
| **sug** | **Boolean** | Whether to return TLD suggestions alongside the queried domain. | [optional][default to false] |
| **count** | **Integer** | Number of TLD suggestions to return when sug&#x3D;true, from 5 to 100. A value below 5 is treated as 5. | [optional][default to 5] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**DomainAvailabilityResponseV3**](DomainAvailabilityResponseV3.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

