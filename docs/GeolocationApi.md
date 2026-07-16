# WhoisFreaks::GeolocationApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**bulk_geolocation**](GeolocationApi.md#bulk_geolocation) | **POST** /v1.0/geolocation | Bulk IP Geolocation |
| [**geolocation**](GeolocationApi.md#geolocation) | **GET** /v1.0/geolocation | IP Geolocation Lookup |


## bulk_geolocation

> <Array<GeolocationResponse>> bulk_geolocation(bulk_geolocation_request)

Bulk IP Geolocation

Up to 100 IPs.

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

api_instance = WhoisFreaks::GeolocationApi.new
bulk_geolocation_request = WhoisFreaks::BulkGeolocationRequest.new({ips: ['ips_example']}) # BulkGeolocationRequest | 

begin
  # Bulk IP Geolocation
  result = api_instance.bulk_geolocation(bulk_geolocation_request)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling GeolocationApi->bulk_geolocation: #{e}"
end
```

#### Using the bulk_geolocation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Array<GeolocationResponse>>, Integer, Hash)> bulk_geolocation_with_http_info(bulk_geolocation_request)

```ruby
begin
  # Bulk IP Geolocation
  data, status_code, headers = api_instance.bulk_geolocation_with_http_info(bulk_geolocation_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Array<GeolocationResponse>>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling GeolocationApi->bulk_geolocation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **bulk_geolocation_request** | [**BulkGeolocationRequest**](BulkGeolocationRequest.md) |  |  |

### Return type

[**Array&lt;GeolocationResponse&gt;**](GeolocationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## geolocation

> <GeolocationResponse> geolocation(ip)

IP Geolocation Lookup

Get location, ASN, currency for an IP. 1 credit.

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

api_instance = WhoisFreaks::GeolocationApi.new
ip = 'ip_example' # String | 

begin
  # IP Geolocation Lookup
  result = api_instance.geolocation(ip)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling GeolocationApi->geolocation: #{e}"
end
```

#### Using the geolocation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GeolocationResponse>, Integer, Hash)> geolocation_with_http_info(ip)

```ruby
begin
  # IP Geolocation Lookup
  data, status_code, headers = api_instance.geolocation_with_http_info(ip)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GeolocationResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling GeolocationApi->geolocation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ip** | **String** |  |  |

### Return type

[**GeolocationResponse**](GeolocationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

