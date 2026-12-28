# WhoisFreaks::DNSApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**dns_bulk**](DNSApi.md#dns_bulk) | **POST** /v2.0/dns/bulk/live | Bulk DNS Lookup |
| [**dns_historical**](DNSApi.md#dns_historical) | **GET** /v2.0/dns/historical | Historical DNS Lookup |
| [**dns_historical_v22**](DNSApi.md#dns_historical_v22) | **GET** /v2.2/dns/historical | Historical DNS Lookup (v2.2) |
| [**dns_historical_v23**](DNSApi.md#dns_historical_v23) | **GET** /v2.3/dns/historical | Historical DNS Lookup (v2.3) |
| [**dns_historical_v24**](DNSApi.md#dns_historical_v24) | **GET** /v2.4/dns/historical | Historical DNS Lookup (v2.4) |
| [**dns_live**](DNSApi.md#dns_live) | **GET** /v2.0/dns/live | Live DNS Lookup |
| [**dns_reverse**](DNSApi.md#dns_reverse) | **GET** /v2.1/dns/reverse | Reverse DNS Lookup |
| [**dns_reverse_v22**](DNSApi.md#dns_reverse_v22) | **GET** /v2.2/dns/reverse | Reverse DNS Lookup (v2.2) |
| [**dns_reverse_v23**](DNSApi.md#dns_reverse_v23) | **GET** /v2.3/dns/reverse | Reverse DNS Lookup (v2.3) |
| [**dns_reverse_v24**](DNSApi.md#dns_reverse_v24) | **GET** /v2.4/dns/reverse | Reverse DNS Lookup (v2.4) |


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
type = 'A,MX,TXT' # String | 
dns_bulk_request = WhoisFreaks::DnsBulkRequest.new # DnsBulkRequest | 
opts = {
  format: 'json', # String | 
  cname_depth: 56, # Integer | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set isAuthoritative=true to leave them out. Note the spelling: the single lookup endpoint names this cnameDepth.
  is_authoritative: true # Boolean | Set true to read the records from each zone's own nameservers instead of a recursive resolver, so every TTL is the zone's full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address; pass cname_depth to follow it. Answers read this way are not added to the DNS history database.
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
| **type** | **String** |  |  |
| **dns_bulk_request** | [**DnsBulkRequest**](DnsBulkRequest.md) |  |  |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |
| **cname_depth** | **Integer** | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set isAuthoritative&#x3D;true to leave them out. Note the spelling: the single lookup endpoint names this cnameDepth. | [optional][default to 0] |
| **is_authoritative** | **Boolean** | Set true to read the records from each zone&#39;s own nameservers instead of a recursive resolver, so every TTL is the zone&#39;s full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address; pass cname_depth to follow it. Answers read this way are not added to the DNS history database. | [optional][default to false] |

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
domain_name = 'whoisfreaks.com' # String | 
type = 'A,MX,TXT' # String | 
opts = {
  page: 1, # Integer | 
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
| **type** | **String** |  |  |
| **page** | **Integer** |  | [optional][default to 1] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**HistoricalDnsResponse**](HistoricalDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## dns_historical_v22

> <HistoricalDnsResponseV22> dns_historical_v22(domain_name, type, opts)

Historical DNS Lookup (v2.2)

Same records as /v2.0/dns/historical, with two differences. Each entry reports firstSeen and lastSeen instead of queryTime, and the results can be sorted. 2 credits per page (100 records/page).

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
domain_name = 'whoisfreaks.com' # String | Domain to look up.
type = 'A,MX,TXT' # String | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
opts = {
  page: 1, # Integer | Page of results to return. Defaults to 1.
  sort: 'asc', # String | Sort direction. Omit to leave the results unsorted.
  sort_by: 'firstSeen', # String | Field to sort on. Only applies when sort is given.
  format: 'json' # String | 
}

begin
  # Historical DNS Lookup (v2.2)
  result = api_instance.dns_historical_v22(domain_name, type, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_historical_v22: #{e}"
end
```

#### Using the dns_historical_v22_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<HistoricalDnsResponseV22>, Integer, Hash)> dns_historical_v22_with_http_info(domain_name, type, opts)

```ruby
begin
  # Historical DNS Lookup (v2.2)
  data, status_code, headers = api_instance.dns_historical_v22_with_http_info(domain_name, type, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <HistoricalDnsResponseV22>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_historical_v22_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** | Domain to look up. |  |
| **type** | **String** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. |  |
| **page** | **Integer** | Page of results to return. Defaults to 1. | [optional][default to 1] |
| **sort** | **String** | Sort direction. Omit to leave the results unsorted. | [optional] |
| **sort_by** | **String** | Field to sort on. Only applies when sort is given. | [optional][default to &#39;lastSeen&#39;] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**HistoricalDnsResponseV22**](HistoricalDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## dns_historical_v23

> <HistoricalDnsResponseV22> dns_historical_v23(domain_name, type, opts)

Historical DNS Lookup (v2.3)

Same response as /v2.2/dns/historical. The difference is in error handling. Up to v2.2 a query that failed or ran past the server time limit still returned HTTP 200 with totalRecords 0, which was indistinguishable from a domain with no history. From v2.3 that case returns HTTP 408 instead. 2 credits per page (100 records/page).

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
domain_name = 'whoisfreaks.com' # String | Domain to look up.
type = 'A,MX,TXT' # String | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
opts = {
  page: 1, # Integer | Page of results to return. Defaults to 1.
  sort: 'asc', # String | Sort direction. Omit to leave the results unsorted.
  sort_by: 'firstSeen', # String | Field to sort on. Only applies when sort is given.
  format: 'json' # String | 
}

begin
  # Historical DNS Lookup (v2.3)
  result = api_instance.dns_historical_v23(domain_name, type, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_historical_v23: #{e}"
end
```

#### Using the dns_historical_v23_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<HistoricalDnsResponseV22>, Integer, Hash)> dns_historical_v23_with_http_info(domain_name, type, opts)

```ruby
begin
  # Historical DNS Lookup (v2.3)
  data, status_code, headers = api_instance.dns_historical_v23_with_http_info(domain_name, type, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <HistoricalDnsResponseV22>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_historical_v23_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** | Domain to look up. |  |
| **type** | **String** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. |  |
| **page** | **Integer** | Page of results to return. Defaults to 1. | [optional][default to 1] |
| **sort** | **String** | Sort direction. Omit to leave the results unsorted. | [optional] |
| **sort_by** | **String** | Field to sort on. Only applies when sort is given. | [optional][default to &#39;lastSeen&#39;] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**HistoricalDnsResponseV22**](HistoricalDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## dns_historical_v24

> <HistoricalDnsResponseV24> dns_historical_v24(domain_name, type, opts)

Historical DNS Lookup (v2.4)

Every record carries its own firstSeen and lastSeen. An entry still groups the records last seen on the same day, and its firstSeen is the earliest one among them. Up to v2.3 only the entry had dates, so records that shared a last seen day also shared one firstSeen. A name without history and a page after the last one both return HTTP 404. 2 credits per page (100 records/page).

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
domain_name = 'whoisfreaks.com' # String | Domain to look up.
type = 'A,MX,TXT' # String | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
opts = {
  page: 1, # Integer | Page of results to return. Defaults to 1.
  sort: 'asc', # String | Sort direction. Omit to leave the results unsorted.
  sort_by: 'firstSeen', # String | Field to sort on. Only applies when sort is given.
  format: 'json' # String | 
}

begin
  # Historical DNS Lookup (v2.4)
  result = api_instance.dns_historical_v24(domain_name, type, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_historical_v24: #{e}"
end
```

#### Using the dns_historical_v24_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<HistoricalDnsResponseV24>, Integer, Hash)> dns_historical_v24_with_http_info(domain_name, type, opts)

```ruby
begin
  # Historical DNS Lookup (v2.4)
  data, status_code, headers = api_instance.dns_historical_v24_with_http_info(domain_name, type, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <HistoricalDnsResponseV24>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_historical_v24_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** | Domain to look up. |  |
| **type** | **String** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. |  |
| **page** | **Integer** | Page of results to return. Defaults to 1. | [optional][default to 1] |
| **sort** | **String** | Sort direction. Omit to leave the results unsorted. | [optional] |
| **sort_by** | **String** | Field to sort on. Only applies when sort is given. | [optional][default to &#39;lastSeen&#39;] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**HistoricalDnsResponseV24**](HistoricalDnsResponseV24.md)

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
type = 'A,MX,TXT' # String | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400.
opts = {
  domain_name: 'whoisfreaks.com', # String | 
  ip_address: '8.8.8.8', # String | Use for PTR lookups
  format: 'json', # String | 
  cname_depth: 1, # Integer | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set relativeRecords=false or isAuthoritative=true to leave them out.
  relative_records: true, # Boolean | Keeps the records picked up for other names along the way, such as a CNAME target's own records. Set false to return only the records whose name is the queried domain itself. PTR records are kept either way.
  is_authoritative: true # Boolean | Set true to read the records from the zone's own nameservers instead of a recursive resolver, so every TTL is the zone's full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address, because that is all the zone holds: pass cnameDepth to follow it. Answers read this way are not added to the DNS history database.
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
| **type** | **String** | all, or a comma separated list of A, AAAA, NS, MX, CNAME, TXT, SPF and SOA. A request without it is refused with 400. |  |
| **domain_name** | **String** |  | [optional] |
| **ip_address** | **String** | Use for PTR lookups | [optional] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |
| **cname_depth** | **Integer** | How many CNAME links to follow before returning the records they point at, from 0 (the default) to 15. Any other value is refused with 400. Even at 0, a normal lookup also returns the addresses at the end of an alias chain. Set relativeRecords&#x3D;false or isAuthoritative&#x3D;true to leave them out. | [optional][default to 0] |
| **relative_records** | **Boolean** | Keeps the records picked up for other names along the way, such as a CNAME target&#39;s own records. Set false to return only the records whose name is the queried domain itself. PTR records are kept either way. | [optional][default to true] |
| **is_authoritative** | **Boolean** | Set true to read the records from the zone&#39;s own nameservers instead of a recursive resolver, so every TTL is the zone&#39;s full value rather than what is left of a cached copy. A name that is an alias into another zone then returns its CNAME and no address, because that is all the zone holds: pass cnameDepth to follow it. Answers read this way are not added to the DNS history database. | [optional][default to false] |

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
value = '8.8.8.8' # String | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
type = 'a' # String | 
opts = {
  exact: true, # Boolean | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP.
  page: 1, # Integer | 
  format: 'json', # String | 
  sort: 'asc' # String | Sort direction. Omit to leave the results unsorted.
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
| **value** | **String** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. |  |
| **type** | **String** |  |  |
| **exact** | **Boolean** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional][default to false] |
| **page** | **Integer** |  | [optional][default to 1] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |
| **sort** | **String** | Sort direction. Omit to leave the results unsorted. | [optional] |

### Return type

[**ReverseDnsResponse**](ReverseDnsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## dns_reverse_v22

> <ReverseDnsResponseV22> dns_reverse_v22(value, type, opts)

Reverse DNS Lookup (v2.2)

Same search as /v2.1/dns/reverse. Each entry reports firstSeen and lastSeen instead of queryTime, and the results can be sorted. 5 credits per page.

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
value = '8.8.8.8' # String | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
type = 'a' # String | DNS record type to search by.
opts = {
  exact: true, # Boolean | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP.
  page: 1, # Integer | Page of results to return. Defaults to 1.
  sort: 'asc', # String | Sort direction. Omit to leave the results unsorted.
  sort_by: 'firstSeen', # String | Field to sort on. Only applies when sort is given.
  format: 'json' # String | 
}

begin
  # Reverse DNS Lookup (v2.2)
  result = api_instance.dns_reverse_v22(value, type, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_reverse_v22: #{e}"
end
```

#### Using the dns_reverse_v22_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ReverseDnsResponseV22>, Integer, Hash)> dns_reverse_v22_with_http_info(value, type, opts)

```ruby
begin
  # Reverse DNS Lookup (v2.2)
  data, status_code, headers = api_instance.dns_reverse_v22_with_http_info(value, type, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ReverseDnsResponseV22>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_reverse_v22_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **value** | **String** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. |  |
| **type** | **String** | DNS record type to search by. |  |
| **exact** | **Boolean** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional][default to false] |
| **page** | **Integer** | Page of results to return. Defaults to 1. | [optional][default to 1] |
| **sort** | **String** | Sort direction. Omit to leave the results unsorted. | [optional] |
| **sort_by** | **String** | Field to sort on. Only applies when sort is given. | [optional][default to &#39;lastSeen&#39;] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**ReverseDnsResponseV22**](ReverseDnsResponseV22.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## dns_reverse_v23

> <ReverseDnsResponseV23> dns_reverse_v23(value, type, opts)

Reverse DNS Lookup (v2.3)

Same search as /v2.2/dns/reverse, with a bounded total. Counting every match of a broad search can take minutes, so from v2.3 the count stops at 10,000 and totalRecordsCapped reports whether it did. When totalRecordsCapped is true the real total is higher than totalRecords and totalPages is capped with it. Earlier versions still return the exact total. A query that runs past the server time limit returns HTTP 408. 5 credits per page.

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
value = '8.8.8.8' # String | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
type = 'a' # String | DNS record type to search by.
opts = {
  exact: true, # Boolean | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP.
  page: 1, # Integer | Page of results to return. Defaults to 1.
  sort: 'asc', # String | Sort direction. Omit to leave the results unsorted.
  sort_by: 'firstSeen', # String | Field to sort on. Only applies when sort is given.
  format: 'json' # String | 
}

begin
  # Reverse DNS Lookup (v2.3)
  result = api_instance.dns_reverse_v23(value, type, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_reverse_v23: #{e}"
end
```

#### Using the dns_reverse_v23_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ReverseDnsResponseV23>, Integer, Hash)> dns_reverse_v23_with_http_info(value, type, opts)

```ruby
begin
  # Reverse DNS Lookup (v2.3)
  data, status_code, headers = api_instance.dns_reverse_v23_with_http_info(value, type, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ReverseDnsResponseV23>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_reverse_v23_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **value** | **String** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. |  |
| **type** | **String** | DNS record type to search by. |  |
| **exact** | **Boolean** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional][default to false] |
| **page** | **Integer** | Page of results to return. Defaults to 1. | [optional][default to 1] |
| **sort** | **String** | Sort direction. Omit to leave the results unsorted. | [optional] |
| **sort_by** | **String** | Field to sort on. Only applies when sort is given. | [optional][default to &#39;lastSeen&#39;] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**ReverseDnsResponseV23**](ReverseDnsResponseV23.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## dns_reverse_v24

> <ReverseDnsResponseV24> dns_reverse_v24(value, type, opts)

Reverse DNS Lookup (v2.4)

Same search as /v2.3/dns/reverse. Every record carries its own firstSeen and lastSeen, and the dates of an entry span all of its records. The total still stops at 10,000 and totalRecordsCapped reports whether it did. A search without matches and a page after the last one both return HTTP 404. 5 credits per page.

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
value = '8.8.8.8' # String | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server.
type = 'a' # String | DNS record type to search by.
opts = {
  exact: true, # Boolean | Set true to match value exactly. Defaults to false, where value is treated as a pattern and '*' matches any characters. Ignored for A and AAAA records, which always match the IP.
  page: 1, # Integer | Page of results to return. Defaults to 1.
  sort: 'asc', # String | Sort direction. Omit to leave the results unsorted.
  sort_by: 'firstSeen', # String | Field to sort on. Only applies when sort is given.
  format: 'json' # String | 
}

begin
  # Reverse DNS Lookup (v2.4)
  result = api_instance.dns_reverse_v24(value, type, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_reverse_v24: #{e}"
end
```

#### Using the dns_reverse_v24_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ReverseDnsResponseV24>, Integer, Hash)> dns_reverse_v24_with_http_info(value, type, opts)

```ruby
begin
  # Reverse DNS Lookup (v2.4)
  data, status_code, headers = api_instance.dns_reverse_v24_with_http_info(value, type, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ReverseDnsResponseV24>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DNSApi->dns_reverse_v24_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **value** | **String** | What to search for; what fits depends on type. For a and aaaa, an IP address or a CIDR range, from /16 to /32 for IPv4 and from /64 to /128 for IPv6. For ns, mx and cname, a host name. For txt and spf, the text of the record. For soa, the contact mailbox (the admin field) written as a host name, such as hostmaster.example.com, not the name server. |  |
| **type** | **String** | DNS record type to search by. |  |
| **exact** | **Boolean** | Set true to match value exactly. Defaults to false, where value is treated as a pattern and &#39;*&#39; matches any characters. Ignored for A and AAAA records, which always match the IP. | [optional][default to false] |
| **page** | **Integer** | Page of results to return. Defaults to 1. | [optional][default to 1] |
| **sort** | **String** | Sort direction. Omit to leave the results unsorted. | [optional] |
| **sort_by** | **String** | Field to sort on. Only applies when sort is given. | [optional][default to &#39;lastSeen&#39;] |
| **format** | **String** |  | [optional][default to &#39;json&#39;] |

### Return type

[**ReverseDnsResponseV24**](ReverseDnsResponseV24.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

