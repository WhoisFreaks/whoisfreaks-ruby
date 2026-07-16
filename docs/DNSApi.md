# WhoisFreaks::DNSApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**dns_bulk**](DNSApi.md#dns_bulk) | **POST** /v2.0/dns/bulk/live | Bulk DNS Lookup |
| [**dns_historical**](DNSApi.md#dns_historical) | **GET** /v2.0/dns/historical | Historical DNS Lookup |
| [**dns_live**](DNSApi.md#dns_live) | **GET** /v2.0/dns/live | Live DNS Lookup |
| [**dns_reverse**](DNSApi.md#dns_reverse) | **GET** /v2.1/dns/reverse | Reverse DNS Lookup |


## dns_bulk

> <BulkDnsResponse> dns_bulk(type, dns_bulk_request, opts)

Bulk DNS Lookup

Up to 100 domains + 100 IPs in one request.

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

api_instance = WhoisFreaks::DNSApi.new
type = 'type_example' # String | 
dns_bulk_request = WhoisFreaks::DnsBulkRequest.new # DnsBulkRequest | 
opts = {
  format: 'json' # String | 
}

begin
  # Bulk DNS Lookup
  result = api_instance.dns_bulk(type, dns_bulk_request, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_bulk: #{e}"
end
```

#### Using the dns_bulk_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<BulkDnsResponse>, Integer, Hash)> dns_bulk_with_http_info(type, dns_bulk_request, opts)

```ruby
begin
  # Bulk DNS Lookup
  data, status_code, headers = api_instance.dns_bulk_with_http_info(type, dns_bulk_request, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <BulkDnsResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_bulk_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** |  | [default to &#39;all&#39;] |
| **dns_bulk_request** | [**DnsBulkRequest**](DnsBulkRequest.md) |  |  |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**BulkDnsResponse**](BulkDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## dns_historical

> <HistoricalDnsResponse> dns_historical(domain_name, type, opts)

Historical DNS Lookup

All historical DNS records. 2 credits per page (100 records/page).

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

api_instance = WhoisFreaks::DNSApi.new
domain_name = 'domain_name_example' # String | 
type = 'type_example' # String | 
opts = {
  page: 56, # Integer | 
  format: 'json' # String | 
}

begin
  # Historical DNS Lookup
  result = api_instance.dns_historical(domain_name, type, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_historical: #{e}"
end
```

#### Using the dns_historical_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<HistoricalDnsResponse>, Integer, Hash)> dns_historical_with_http_info(domain_name, type, opts)

```ruby
begin
  # Historical DNS Lookup
  data, status_code, headers = api_instance.dns_historical_with_http_info(domain_name, type, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <HistoricalDnsResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_historical_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** |  |  |
| **type** | **String** |  | [default to &#39;all&#39;] |
| **page** | **Integer** |  | [optional][default to 1] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**HistoricalDnsResponse**](HistoricalDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## dns_live

> <DnsResponse> dns_live(type, opts)

Live DNS Lookup

Real-time DNS record lookup. 1 credit per query.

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

api_instance = WhoisFreaks::DNSApi.new
type = 'type_example' # String | all or comma-separated: A,MX,NS,TXT,SOA,SPF,AAAA,CNAME
opts = {
  domain_name: 'domain_name_example', # String | 
  ip_address: 'ip_address_example', # String | Use for PTR lookups
  format: 'json' # String | 
}

begin
  # Live DNS Lookup
  result = api_instance.dns_live(type, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_live: #{e}"
end
```

#### Using the dns_live_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<DnsResponse>, Integer, Hash)> dns_live_with_http_info(type, opts)

```ruby
begin
  # Live DNS Lookup
  data, status_code, headers = api_instance.dns_live_with_http_info(type, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <DnsResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_live_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | all or comma-separated: A,MX,NS,TXT,SOA,SPF,AAAA,CNAME | [default to &#39;all&#39;] |
| **domain_name** | **String** |  | [optional] |
| **ip_address** | **String** | Use for PTR lookups | [optional] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**DnsResponse**](DnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## dns_reverse

> <ReverseDnsResponse> dns_reverse(value, type, opts)

Reverse DNS Lookup

Search domains by IP or DNS value. 5 credits per page.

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

api_instance = WhoisFreaks::DNSApi.new
value = 'value_example' # String | IP, CIDR, or record value
type = 'a' # String | 
opts = {
  exact: true, # Boolean | 
  page: 56, # Integer | 
  format: 'json' # String | 
}

begin
  # Reverse DNS Lookup
  result = api_instance.dns_reverse(value, type, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_reverse: #{e}"
end
```

#### Using the dns_reverse_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ReverseDnsResponse>, Integer, Hash)> dns_reverse_with_http_info(value, type, opts)

```ruby
begin
  # Reverse DNS Lookup
  data, status_code, headers = api_instance.dns_reverse_with_http_info(value, type, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ReverseDnsResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_reverse_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **value** | **String** | IP, CIDR, or record value |  |
| **type** | **String** |  |  |
| **exact** | **Boolean** |  | [optional][default to true] |
| **page** | **Integer** |  | [optional][default to 1] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**ReverseDnsResponse**](ReverseDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

