# WhoisFreaks::IPWHOISApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**ip_whois**](IPWHOISApi.md#ip_whois) | **GET** /v1.0/ip-whois | IP WHOIS Lookup |


## ip_whois

> <IpWhoisResponse> ip_whois(ip, opts)

IP WHOIS Lookup

WHOIS for an IP address. 1 credit.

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

api_instance = WhoisFreaks::IPWHOISApi.new
ip = 'ip_example' # String | 
opts = {
  format: 'json' # String | 
}

begin
  # IP WHOIS Lookup
  result = api_instance.ip_whois(ip, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling IPWHOISApi->ip_whois: #{e}"
end
```

#### Using the ip_whois_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<IpWhoisResponse>, Integer, Hash)> ip_whois_with_http_info(ip, opts)

```ruby
begin
  # IP WHOIS Lookup
  data, status_code, headers = api_instance.ip_whois_with_http_info(ip, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <IpWhoisResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling IPWHOISApi->ip_whois_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ip** | **String** |  |  |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**IpWhoisResponse**](IpWhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

