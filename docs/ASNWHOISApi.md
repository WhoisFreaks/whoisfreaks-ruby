# WhoisFreaks::ASNWHOISApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**asn_whois**](ASNWHOISApi.md#asn_whois) | **GET** /v2.0/asn-whois | ASN WHOIS Lookup |


## asn_whois

> <AsnWhoisResponse> asn_whois(asn, opts)

ASN WHOIS Lookup

WHOIS for an ASN. 1 credit.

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

api_instance = WhoisFreaks::ASNWHOISApi.new
asn = 'as15169' # String | 
opts = {
  format: 'json' # String | 
}

begin
  # ASN WHOIS Lookup
  result = api_instance.asn_whois(asn, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling ASNWHOISApi->asn_whois: #{e}"
end
```

#### Using the asn_whois_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<AsnWhoisResponse>, Integer, Hash)> asn_whois_with_http_info(asn, opts)

```ruby
begin
  # ASN WHOIS Lookup
  data, status_code, headers = api_instance.asn_whois_with_http_info(asn, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <AsnWhoisResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling ASNWHOISApi->asn_whois_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **asn** | **String** |  |  |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**AsnWhoisResponse**](AsnWhoisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

