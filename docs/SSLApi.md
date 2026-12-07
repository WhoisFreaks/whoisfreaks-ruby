# WhoisFreaks::SSLApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**ssl_lookup**](SSLApi.md#ssl_lookup) | **GET** /v1.0/ssl/live | SSL Certificate Lookup |
| [**ssl_lookup_v2**](SSLApi.md#ssl_lookup_v2) | **GET** /v2.0/ssl/live | SSL certificate lookup (v2.0) |


## ssl_lookup

> <SslResponse> ssl_lookup(domain_name, opts)

SSL Certificate Lookup

Real-time SSL cert with optional chain.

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

api_instance = WhoisFreaks::SSLApi.new
domain_name = 'whoisfreaks.com' # String | 
opts = {
  chain: true, # Boolean | 
  ssl_raw: true, # Boolean | 
  format: 'json' # String | 
}

begin
  # SSL Certificate Lookup
  result = api_instance.ssl_lookup(domain_name, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling SSLApi->ssl_lookup: #{e}"
end
```

#### Using the ssl_lookup_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SslResponse>, Integer, Hash)> ssl_lookup_with_http_info(domain_name, opts)

```ruby
begin
  # SSL Certificate Lookup
  data, status_code, headers = api_instance.ssl_lookup_with_http_info(domain_name, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SslResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling SSLApi->ssl_lookup_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** |  |  |
| **chain** | **Boolean** |  | [optional][default to false] |
| **ssl_raw** | **Boolean** |  | [optional][default to false] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**SslResponse**](SslResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## ssl_lookup_v2

> <SslResponseV2> ssl_lookup_v2(domain_name, opts)

SSL certificate lookup (v2.0)

Real-time SSL certificates for a domain, fetched both with SNI and without SNI from the domain's IP address. 1 credit per certificate returned, or 0.5 per certificate with chain=true.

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

api_instance = WhoisFreaks::SSLApi.new
domain_name = 'whoisfreaks.com' # String | Domain to fetch the certificates for
opts = {
  chain: true, # Boolean | Set true to include the full certificate chain, up to the root.
  ssl_raw: true, # Boolean | Set true to include the raw PEM text of the certificates.
  format: 'json' # String | 
}

begin
  # SSL certificate lookup (v2.0)
  result = api_instance.ssl_lookup_v2(domain_name, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling SSLApi->ssl_lookup_v2: #{e}"
end
```

#### Using the ssl_lookup_v2_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<SslResponseV2>, Integer, Hash)> ssl_lookup_v2_with_http_info(domain_name, opts)

```ruby
begin
  # SSL certificate lookup (v2.0)
  data, status_code, headers = api_instance.ssl_lookup_v2_with_http_info(domain_name, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <SslResponseV2>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling SSLApi->ssl_lookup_v2_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** | Domain to fetch the certificates for |  |
| **chain** | **Boolean** | Set true to include the full certificate chain, up to the root. | [optional][default to false] |
| **ssl_raw** | **Boolean** | Set true to include the raw PEM text of the certificates. | [optional][default to false] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**SslResponseV2**](SslResponseV2.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

