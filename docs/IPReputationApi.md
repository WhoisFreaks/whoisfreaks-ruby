# WhoisFreaks::IPReputationApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**bulk_ip_reputation**](IPReputationApi.md#bulk_ip_reputation) | **POST** /v1.0/security | Bulk IP Reputation |
| [**bulk_ip_reputation_v2**](IPReputationApi.md#bulk_ip_reputation_v2) | **POST** /v2.0/security | Bulk IP Reputation (v2.0) |
| [**ip_reputation**](IPReputationApi.md#ip_reputation) | **GET** /v1.0/security | IP Reputation Lookup |
| [**ip_reputation_v2**](IPReputationApi.md#ip_reputation_v2) | **GET** /v2.0/security | IP Reputation Lookup (v2.0) |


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


## bulk_ip_reputation_v2

> <Array<IpReputationResponse>> bulk_ip_reputation_v2(bulk_ip_reputation_v2_request)

Bulk IP Reputation (v2.0)

Up to 100 IPs, returning the same entry as GET /v2.0/security for each one. An invalid IP returns an error object for that entry only; the rest are still returned. 1 credit per IP.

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
bulk_ip_reputation_v2_request = WhoisFreaks::BulkIpReputationV2Request.new({ips: ['ips_example']}) # BulkIpReputationV2Request | 

begin
  # Bulk IP Reputation (v2.0)
  result = api_instance.bulk_ip_reputation_v2(bulk_ip_reputation_v2_request)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling IPReputationApi->bulk_ip_reputation_v2: #{e}"
end
```

#### Using the bulk_ip_reputation_v2_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<Array<IpReputationResponse>>, Integer, Hash)> bulk_ip_reputation_v2_with_http_info(bulk_ip_reputation_v2_request)

```ruby
begin
  # Bulk IP Reputation (v2.0)
  data, status_code, headers = api_instance.bulk_ip_reputation_v2_with_http_info(bulk_ip_reputation_v2_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <Array<IpReputationResponse>>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling IPReputationApi->bulk_ip_reputation_v2_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **bulk_ip_reputation_v2_request** | [**BulkIpReputationV2Request**](BulkIpReputationV2Request.md) |  |  |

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

Threat intel for IP: VPN, proxy, Tor, bots. 1 credit.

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
ip = '8.8.8.8' # String | 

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


## ip_reputation_v2

> <IpReputationResponse> ip_reputation_v2(ip)

IP Reputation Lookup (v2.0)

Same lookup as /v1.0/security on a restructured response. The ASN block moves to the top level as asn, network gains the announced route prefix with the anycast and CDN flags, and the security block uses the newer field names with the added VPN, relay, residential proxy, bot and corporate gateway signals. Note that asn_name, allocation_status, num_of_ipv4_routes, num_of_ipv6_routes and network.company are only in v1.0. 1 credit.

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
ip = '8.8.8.8' # String | IP address to look up.

begin
  # IP Reputation Lookup (v2.0)
  result = api_instance.ip_reputation_v2(ip)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling IPReputationApi->ip_reputation_v2: #{e}"
end
```

#### Using the ip_reputation_v2_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<IpReputationResponse>, Integer, Hash)> ip_reputation_v2_with_http_info(ip)

```ruby
begin
  # IP Reputation Lookup (v2.0)
  data, status_code, headers = api_instance.ip_reputation_v2_with_http_info(ip)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <IpReputationResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling IPReputationApi->ip_reputation_v2_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ip** | **String** | IP address to look up. |  |

### Return type

[**IpReputationResponse**](IpReputationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

