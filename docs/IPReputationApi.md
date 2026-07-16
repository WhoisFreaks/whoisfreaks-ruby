# WhoisFreaks::IPReputationApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**bulk_ip_reputation**](IPReputationApi.md#bulk_ip_reputation) | **POST** /v1.0/security | Bulk IP Reputation |
| [**ip_reputation**](IPReputationApi.md#ip_reputation) | **GET** /v1.0/security | IP Reputation Lookup |


## bulk_ip_reputation

> <Array<IpReputationResponse>> bulk_ip_reputation(bulk_geolocation_request)

Bulk IP Reputation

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

api_instance = WhoisFreaks::IPReputationApi.new
bulk_geolocation_request = WhoisFreaks::BulkGeolocationRequest.new({ips: ['ips_example']}) # BulkGeolocationRequest | 

begin
  # Bulk IP Reputation
  result = api_instance.bulk_ip_reputation(bulk_geolocation_request)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling IPReputationApi->bulk_ip_reputation: #{e}"
end
```

#### Using the bulk_ip_reputation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Array<IpReputationResponse>>, Integer, Hash)> bulk_ip_reputation_with_http_info(bulk_geolocation_request)

```ruby
begin
  # Bulk IP Reputation
  data, status_code, headers = api_instance.bulk_ip_reputation_with_http_info(bulk_geolocation_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Array<IpReputationResponse>>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling IPReputationApi->bulk_ip_reputation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **bulk_geolocation_request** | [**BulkGeolocationRequest**](BulkGeolocationRequest.md) |  |  |

### Return type

[**Array&lt;IpReputationResponse&gt;**](IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## ip_reputation

> <IpReputationResponse> ip_reputation(ip)

IP Reputation Lookup

Threat intel for IP — VPN, proxy, Tor, bots. 1 credit.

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

api_instance = WhoisFreaks::IPReputationApi.new
ip = 'ip_example' # String | 

begin
  # IP Reputation Lookup
  result = api_instance.ip_reputation(ip)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling IPReputationApi->ip_reputation: #{e}"
end
```

#### Using the ip_reputation_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<IpReputationResponse>, Integer, Hash)> ip_reputation_with_http_info(ip)

```ruby
begin
  # IP Reputation Lookup
  data, status_code, headers = api_instance.ip_reputation_with_http_info(ip)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <IpReputationResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling IPReputationApi->ip_reputation_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ip** | **String** |  |  |

### Return type

[**IpReputationResponse**](IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

