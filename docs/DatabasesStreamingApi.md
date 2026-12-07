# WhoisFreaks::DatabasesStreamingApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**stream_domainer_cctld**](DatabasesStreamingApi.md#stream_domainer_cctld) | **GET** /v3.3/stream/domainer/cctld | Stream newly registered ccTLD domains (CSV) |
| [**stream_domainer_cctld_cleaned**](DatabasesStreamingApi.md#stream_domainer_cctld_cleaned) | **GET** /v3.3/stream/domainer/cctld/cleaned | Stream cleaned newly registered ccTLD domains (CSV) |
| [**stream_domainer_cctld_cleaned_email**](DatabasesStreamingApi.md#stream_domainer_cctld_cleaned_email) | **GET** /v3.3/stream/domainer/cctld/cleaned/email | Stream cleaned newly registered ccTLD domains with an email (CSV) |
| [**stream_domainer_cctld_cleaned_phone**](DatabasesStreamingApi.md#stream_domainer_cctld_cleaned_phone) | **GET** /v3.3/stream/domainer/cctld/cleaned/phone | Stream cleaned newly registered ccTLD domains with a phone (CSV) |
| [**stream_domainer_cctld_cleaned_sample**](DatabasesStreamingApi.md#stream_domainer_cctld_cleaned_sample) | **GET** /v3.3/stream/domainer/sample/cctld/cleaned | Stream a sample of cleaned newly registered ccTLD domains (CSV) |
| [**stream_domainer_cctld_sample**](DatabasesStreamingApi.md#stream_domainer_cctld_sample) | **GET** /v3.3/stream/domainer/sample/cctld | Stream a sample of newly registered ccTLD domains (CSV) |
| [**stream_domainer_dropped**](DatabasesStreamingApi.md#stream_domainer_dropped) | **GET** /v3.3/stream/domainer/dropped | Stream dropped domains (CSV) |
| [**stream_domainer_dropped_backlinks**](DatabasesStreamingApi.md#stream_domainer_dropped_backlinks) | **GET** /v3.3/stream/domainer/dropped/backlinks | Stream dropped domains with backlinks (CSV) |
| [**stream_domainer_dropped_backlinks_sample**](DatabasesStreamingApi.md#stream_domainer_dropped_backlinks_sample) | **GET** /v3.3/stream/domainer/sample/dropped/backlinks | Stream a sample of dropped domains with backlinks (CSV) |
| [**stream_domainer_dropped_sample**](DatabasesStreamingApi.md#stream_domainer_dropped_sample) | **GET** /v3.3/stream/domainer/sample/dropped | Stream a sample of dropped domains (CSV) |
| [**stream_domainer_expired**](DatabasesStreamingApi.md#stream_domainer_expired) | **GET** /v3.3/stream/domainer/expired | Stream expiring domains (CSV) |
| [**stream_domainer_expired_cleaned**](DatabasesStreamingApi.md#stream_domainer_expired_cleaned) | **GET** /v3.3/stream/domainer/expired/cleaned | Stream cleaned expiring domains (CSV) |
| [**stream_domainer_expired_cleaned_email**](DatabasesStreamingApi.md#stream_domainer_expired_cleaned_email) | **GET** /v3.3/stream/domainer/expired/cleaned/email | Stream cleaned expiring domains with an email (CSV) |
| [**stream_domainer_expired_cleaned_phone**](DatabasesStreamingApi.md#stream_domainer_expired_cleaned_phone) | **GET** /v3.3/stream/domainer/expired/cleaned/phone | Stream cleaned expiring domains with a phone (CSV) |
| [**stream_domainer_expired_cleaned_sample**](DatabasesStreamingApi.md#stream_domainer_expired_cleaned_sample) | **GET** /v3.3/stream/domainer/sample/expired/cleaned | Stream a sample of cleaned expiring domains (CSV) |
| [**stream_domainer_expired_sample**](DatabasesStreamingApi.md#stream_domainer_expired_sample) | **GET** /v3.3/stream/domainer/sample/expired | Stream a sample of expiring domains (CSV) |
| [**stream_domainer_gtld**](DatabasesStreamingApi.md#stream_domainer_gtld) | **GET** /v3.3/stream/domainer/gtld | Stream newly registered gTLD domains (CSV) |
| [**stream_domainer_gtld_cleaned**](DatabasesStreamingApi.md#stream_domainer_gtld_cleaned) | **GET** /v3.3/stream/domainer/gtld/cleaned | Stream cleaned newly registered gTLD domains (CSV) |
| [**stream_domainer_gtld_cleaned_email**](DatabasesStreamingApi.md#stream_domainer_gtld_cleaned_email) | **GET** /v3.3/stream/domainer/gtld/cleaned/email | Stream cleaned newly registered gTLD domains with an email (CSV) |
| [**stream_domainer_gtld_cleaned_phone**](DatabasesStreamingApi.md#stream_domainer_gtld_cleaned_phone) | **GET** /v3.3/stream/domainer/gtld/cleaned/phone | Stream cleaned newly registered gTLD domains with a phone (CSV) |
| [**stream_domainer_gtld_cleaned_sample**](DatabasesStreamingApi.md#stream_domainer_gtld_cleaned_sample) | **GET** /v3.3/stream/domainer/sample/gtld/cleaned | Stream a sample of cleaned newly registered gTLD domains (CSV) |
| [**stream_domainer_gtld_sample**](DatabasesStreamingApi.md#stream_domainer_gtld_sample) | **GET** /v3.3/stream/domainer/sample/gtld | Stream a sample of newly registered gTLD domains (CSV) |
| [**stream_threat_feed_malware**](DatabasesStreamingApi.md#stream_threat_feed_malware) | **GET** /v3.4/stream/threat-feed/malware | Stream the daily malware threat feed (CSV) |
| [**stream_threat_feed_malware_sample**](DatabasesStreamingApi.md#stream_threat_feed_malware_sample) | **GET** /v3.4/stream/threat-feed/malware/sample | Stream a sample of the malware threat feed (CSV) |
| [**stream_threat_feed_phishing**](DatabasesStreamingApi.md#stream_threat_feed_phishing) | **GET** /v3.4/stream/threat-feed/phishing | Stream the daily phishing threat feed (CSV) |
| [**stream_threat_feed_phishing_sample**](DatabasesStreamingApi.md#stream_threat_feed_phishing_sample) | **GET** /v3.4/stream/threat-feed/phishing/sample | Stream a sample of the phishing threat feed (CSV) |
| [**stream_threat_feed_spam**](DatabasesStreamingApi.md#stream_threat_feed_spam) | **GET** /v3.4/stream/threat-feed/spam | Stream the daily spam threat feed (CSV) |
| [**stream_threat_feed_spam_sample**](DatabasesStreamingApi.md#stream_threat_feed_spam_sample) | **GET** /v3.4/stream/threat-feed/spam/sample | Stream a sample of the spam threat feed (CSV) |


## stream_domainer_cctld

> String stream_domainer_cctld(date, opts)

Stream newly registered ccTLD domains (CSV)

Streams the daily file of newly registered ccTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream newly registered ccTLD domains (CSV)
  result = api_instance.stream_domainer_cctld(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_cctld: #{e}"
end
```

#### Using the stream_domainer_cctld_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_cctld_with_http_info(date, opts)

```ruby
begin
  # Stream newly registered ccTLD domains (CSV)
  data, status_code, headers = api_instance.stream_domainer_cctld_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_cctld_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_cctld_cleaned

> String stream_domainer_cctld_cleaned(date, opts)

Stream cleaned newly registered ccTLD domains (CSV)

Streams the daily file of cleaned newly registered ccTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream cleaned newly registered ccTLD domains (CSV)
  result = api_instance.stream_domainer_cctld_cleaned(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_cctld_cleaned: #{e}"
end
```

#### Using the stream_domainer_cctld_cleaned_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_cctld_cleaned_with_http_info(date, opts)

```ruby
begin
  # Stream cleaned newly registered ccTLD domains (CSV)
  data, status_code, headers = api_instance.stream_domainer_cctld_cleaned_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_cctld_cleaned_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_cctld_cleaned_email

> String stream_domainer_cctld_cleaned_email(date, opts)

Stream cleaned newly registered ccTLD domains with an email (CSV)

Streams the daily file of cleaned newly registered ccTLD domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream cleaned newly registered ccTLD domains with an email (CSV)
  result = api_instance.stream_domainer_cctld_cleaned_email(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_cctld_cleaned_email: #{e}"
end
```

#### Using the stream_domainer_cctld_cleaned_email_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_cctld_cleaned_email_with_http_info(date, opts)

```ruby
begin
  # Stream cleaned newly registered ccTLD domains with an email (CSV)
  data, status_code, headers = api_instance.stream_domainer_cctld_cleaned_email_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_cctld_cleaned_email_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_cctld_cleaned_phone

> String stream_domainer_cctld_cleaned_phone(date, opts)

Stream cleaned newly registered ccTLD domains with a phone (CSV)

Streams the daily file of cleaned newly registered ccTLD domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream cleaned newly registered ccTLD domains with a phone (CSV)
  result = api_instance.stream_domainer_cctld_cleaned_phone(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_cctld_cleaned_phone: #{e}"
end
```

#### Using the stream_domainer_cctld_cleaned_phone_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_cctld_cleaned_phone_with_http_info(date, opts)

```ruby
begin
  # Stream cleaned newly registered ccTLD domains with a phone (CSV)
  data, status_code, headers = api_instance.stream_domainer_cctld_cleaned_phone_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_cctld_cleaned_phone_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_cctld_cleaned_sample

> String stream_domainer_cctld_cleaned_sample(opts)

Stream a sample of cleaned newly registered ccTLD domains (CSV)

Streams a fixed sample of cleaned newly registered ccTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Examples

```ruby
require 'time'
require 'whoisfreaks'

api_instance = WhoisFreaks::DatabasesStreamingApi.new
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream a sample of cleaned newly registered ccTLD domains (CSV)
  result = api_instance.stream_domainer_cctld_cleaned_sample(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_cctld_cleaned_sample: #{e}"
end
```

#### Using the stream_domainer_cctld_cleaned_sample_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_cctld_cleaned_sample_with_http_info(opts)

```ruby
begin
  # Stream a sample of cleaned newly registered ccTLD domains (CSV)
  data, status_code, headers = api_instance.stream_domainer_cctld_cleaned_sample_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_cctld_cleaned_sample_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_cctld_sample

> String stream_domainer_cctld_sample(opts)

Stream a sample of newly registered ccTLD domains (CSV)

Streams a fixed sample of newly registered ccTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Examples

```ruby
require 'time'
require 'whoisfreaks'

api_instance = WhoisFreaks::DatabasesStreamingApi.new
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream a sample of newly registered ccTLD domains (CSV)
  result = api_instance.stream_domainer_cctld_sample(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_cctld_sample: #{e}"
end
```

#### Using the stream_domainer_cctld_sample_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_cctld_sample_with_http_info(opts)

```ruby
begin
  # Stream a sample of newly registered ccTLD domains (CSV)
  data, status_code, headers = api_instance.stream_domainer_cctld_sample_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_cctld_sample_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_dropped

> String stream_domainer_dropped(date, opts)

Stream dropped domains (CSV)

Streams the daily file of dropped domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream dropped domains (CSV)
  result = api_instance.stream_domainer_dropped(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_dropped: #{e}"
end
```

#### Using the stream_domainer_dropped_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_dropped_with_http_info(date, opts)

```ruby
begin
  # Stream dropped domains (CSV)
  data, status_code, headers = api_instance.stream_domainer_dropped_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_dropped_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_dropped_backlinks

> String stream_domainer_dropped_backlinks(date, opts)

Stream dropped domains with backlinks (CSV)

Streams the daily file of dropped domains with backlinks for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream dropped domains with backlinks (CSV)
  result = api_instance.stream_domainer_dropped_backlinks(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_dropped_backlinks: #{e}"
end
```

#### Using the stream_domainer_dropped_backlinks_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_dropped_backlinks_with_http_info(date, opts)

```ruby
begin
  # Stream dropped domains with backlinks (CSV)
  data, status_code, headers = api_instance.stream_domainer_dropped_backlinks_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_dropped_backlinks_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_dropped_backlinks_sample

> String stream_domainer_dropped_backlinks_sample(opts)

Stream a sample of dropped domains with backlinks (CSV)

Streams a fixed sample of dropped domains with backlinks. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Examples

```ruby
require 'time'
require 'whoisfreaks'

api_instance = WhoisFreaks::DatabasesStreamingApi.new
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream a sample of dropped domains with backlinks (CSV)
  result = api_instance.stream_domainer_dropped_backlinks_sample(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_dropped_backlinks_sample: #{e}"
end
```

#### Using the stream_domainer_dropped_backlinks_sample_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_dropped_backlinks_sample_with_http_info(opts)

```ruby
begin
  # Stream a sample of dropped domains with backlinks (CSV)
  data, status_code, headers = api_instance.stream_domainer_dropped_backlinks_sample_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_dropped_backlinks_sample_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_dropped_sample

> String stream_domainer_dropped_sample(opts)

Stream a sample of dropped domains (CSV)

Streams a fixed sample of dropped domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Examples

```ruby
require 'time'
require 'whoisfreaks'

api_instance = WhoisFreaks::DatabasesStreamingApi.new
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream a sample of dropped domains (CSV)
  result = api_instance.stream_domainer_dropped_sample(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_dropped_sample: #{e}"
end
```

#### Using the stream_domainer_dropped_sample_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_dropped_sample_with_http_info(opts)

```ruby
begin
  # Stream a sample of dropped domains (CSV)
  data, status_code, headers = api_instance.stream_domainer_dropped_sample_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_dropped_sample_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_expired

> String stream_domainer_expired(date, opts)

Stream expiring domains (CSV)

Streams the daily file of expiring domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream expiring domains (CSV)
  result = api_instance.stream_domainer_expired(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_expired: #{e}"
end
```

#### Using the stream_domainer_expired_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_expired_with_http_info(date, opts)

```ruby
begin
  # Stream expiring domains (CSV)
  data, status_code, headers = api_instance.stream_domainer_expired_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_expired_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_expired_cleaned

> String stream_domainer_expired_cleaned(date, opts)

Stream cleaned expiring domains (CSV)

Streams the daily file of cleaned expiring domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream cleaned expiring domains (CSV)
  result = api_instance.stream_domainer_expired_cleaned(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_expired_cleaned: #{e}"
end
```

#### Using the stream_domainer_expired_cleaned_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_expired_cleaned_with_http_info(date, opts)

```ruby
begin
  # Stream cleaned expiring domains (CSV)
  data, status_code, headers = api_instance.stream_domainer_expired_cleaned_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_expired_cleaned_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_expired_cleaned_email

> String stream_domainer_expired_cleaned_email(date, opts)

Stream cleaned expiring domains with an email (CSV)

Streams the daily file of cleaned expiring domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream cleaned expiring domains with an email (CSV)
  result = api_instance.stream_domainer_expired_cleaned_email(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_expired_cleaned_email: #{e}"
end
```

#### Using the stream_domainer_expired_cleaned_email_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_expired_cleaned_email_with_http_info(date, opts)

```ruby
begin
  # Stream cleaned expiring domains with an email (CSV)
  data, status_code, headers = api_instance.stream_domainer_expired_cleaned_email_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_expired_cleaned_email_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_expired_cleaned_phone

> String stream_domainer_expired_cleaned_phone(date, opts)

Stream cleaned expiring domains with a phone (CSV)

Streams the daily file of cleaned expiring domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream cleaned expiring domains with a phone (CSV)
  result = api_instance.stream_domainer_expired_cleaned_phone(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_expired_cleaned_phone: #{e}"
end
```

#### Using the stream_domainer_expired_cleaned_phone_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_expired_cleaned_phone_with_http_info(date, opts)

```ruby
begin
  # Stream cleaned expiring domains with a phone (CSV)
  data, status_code, headers = api_instance.stream_domainer_expired_cleaned_phone_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_expired_cleaned_phone_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_expired_cleaned_sample

> String stream_domainer_expired_cleaned_sample(opts)

Stream a sample of cleaned expiring domains (CSV)

Streams a fixed sample of cleaned expiring domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Examples

```ruby
require 'time'
require 'whoisfreaks'

api_instance = WhoisFreaks::DatabasesStreamingApi.new
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream a sample of cleaned expiring domains (CSV)
  result = api_instance.stream_domainer_expired_cleaned_sample(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_expired_cleaned_sample: #{e}"
end
```

#### Using the stream_domainer_expired_cleaned_sample_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_expired_cleaned_sample_with_http_info(opts)

```ruby
begin
  # Stream a sample of cleaned expiring domains (CSV)
  data, status_code, headers = api_instance.stream_domainer_expired_cleaned_sample_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_expired_cleaned_sample_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_expired_sample

> String stream_domainer_expired_sample(opts)

Stream a sample of expiring domains (CSV)

Streams a fixed sample of expiring domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Examples

```ruby
require 'time'
require 'whoisfreaks'

api_instance = WhoisFreaks::DatabasesStreamingApi.new
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream a sample of expiring domains (CSV)
  result = api_instance.stream_domainer_expired_sample(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_expired_sample: #{e}"
end
```

#### Using the stream_domainer_expired_sample_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_expired_sample_with_http_info(opts)

```ruby
begin
  # Stream a sample of expiring domains (CSV)
  data, status_code, headers = api_instance.stream_domainer_expired_sample_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_expired_sample_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_gtld

> String stream_domainer_gtld(date, opts)

Stream newly registered gTLD domains (CSV)

Streams the daily file of newly registered gTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream newly registered gTLD domains (CSV)
  result = api_instance.stream_domainer_gtld(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_gtld: #{e}"
end
```

#### Using the stream_domainer_gtld_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_gtld_with_http_info(date, opts)

```ruby
begin
  # Stream newly registered gTLD domains (CSV)
  data, status_code, headers = api_instance.stream_domainer_gtld_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_gtld_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_gtld_cleaned

> String stream_domainer_gtld_cleaned(date, opts)

Stream cleaned newly registered gTLD domains (CSV)

Streams the daily file of cleaned newly registered gTLD domains for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream cleaned newly registered gTLD domains (CSV)
  result = api_instance.stream_domainer_gtld_cleaned(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_gtld_cleaned: #{e}"
end
```

#### Using the stream_domainer_gtld_cleaned_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_gtld_cleaned_with_http_info(date, opts)

```ruby
begin
  # Stream cleaned newly registered gTLD domains (CSV)
  data, status_code, headers = api_instance.stream_domainer_gtld_cleaned_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_gtld_cleaned_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_gtld_cleaned_email

> String stream_domainer_gtld_cleaned_email(date, opts)

Stream cleaned newly registered gTLD domains with an email (CSV)

Streams the daily file of cleaned newly registered gTLD domains with an email for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream cleaned newly registered gTLD domains with an email (CSV)
  result = api_instance.stream_domainer_gtld_cleaned_email(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_gtld_cleaned_email: #{e}"
end
```

#### Using the stream_domainer_gtld_cleaned_email_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_gtld_cleaned_email_with_http_info(date, opts)

```ruby
begin
  # Stream cleaned newly registered gTLD domains with an email (CSV)
  data, status_code, headers = api_instance.stream_domainer_gtld_cleaned_email_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_gtld_cleaned_email_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_gtld_cleaned_phone

> String stream_domainer_gtld_cleaned_phone(date, opts)

Stream cleaned newly registered gTLD domains with a phone (CSV)

Streams the daily file of cleaned newly registered gTLD domains with a phone for a given date. Pass whois=true for the full WHOIS record with a CSV header, or whois=false for domain names only. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream cleaned newly registered gTLD domains with a phone (CSV)
  result = api_instance.stream_domainer_gtld_cleaned_phone(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_gtld_cleaned_phone: #{e}"
end
```

#### Using the stream_domainer_gtld_cleaned_phone_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_gtld_cleaned_phone_with_http_info(date, opts)

```ruby
begin
  # Stream cleaned newly registered gTLD domains with a phone (CSV)
  data, status_code, headers = api_instance.stream_domainer_gtld_cleaned_phone_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_gtld_cleaned_phone_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_gtld_cleaned_sample

> String stream_domainer_gtld_cleaned_sample(opts)

Stream a sample of cleaned newly registered gTLD domains (CSV)

Streams a fixed sample of cleaned newly registered gTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Examples

```ruby
require 'time'
require 'whoisfreaks'

api_instance = WhoisFreaks::DatabasesStreamingApi.new
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream a sample of cleaned newly registered gTLD domains (CSV)
  result = api_instance.stream_domainer_gtld_cleaned_sample(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_gtld_cleaned_sample: #{e}"
end
```

#### Using the stream_domainer_gtld_cleaned_sample_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_gtld_cleaned_sample_with_http_info(opts)

```ruby
begin
  # Stream a sample of cleaned newly registered gTLD domains (CSV)
  data, status_code, headers = api_instance.stream_domainer_gtld_cleaned_sample_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_gtld_cleaned_sample_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_domainer_gtld_sample

> String stream_domainer_gtld_sample(opts)

Stream a sample of newly registered gTLD domains (CSV)

Streams a fixed sample of newly registered gTLD domains. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Examples

```ruby
require 'time'
require 'whoisfreaks'

api_instance = WhoisFreaks::DatabasesStreamingApi.new
opts = {
  whois: true, # Boolean | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those.
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream a sample of newly registered gTLD domains (CSV)
  result = api_instance.stream_domainer_gtld_sample(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_gtld_sample: #{e}"
end
```

#### Using the stream_domainer_gtld_sample_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_domainer_gtld_sample_with_http_info(opts)

```ruby
begin
  # Stream a sample of newly registered gTLD domains (CSV)
  data, status_code, headers = api_instance.stream_domainer_gtld_sample_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_domainer_gtld_sample_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **whois** | **Boolean** | true streams the full WHOIS record per domain with a CSV header row; false streams only the domain names, one per line and with no header. The cleaned file types exist only in the WHOIS form, so pass true for those. | [optional][default to false] |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_threat_feed_malware

> String stream_threat_feed_malware(date, opts)

Stream the daily malware threat feed (CSV)

Streams the daily malware threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream the daily malware threat feed (CSV)
  result = api_instance.stream_threat_feed_malware(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_threat_feed_malware: #{e}"
end
```

#### Using the stream_threat_feed_malware_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_threat_feed_malware_with_http_info(date, opts)

```ruby
begin
  # Stream the daily malware threat feed (CSV)
  data, status_code, headers = api_instance.stream_threat_feed_malware_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_threat_feed_malware_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_threat_feed_malware_sample

> String stream_threat_feed_malware_sample(opts)

Stream a sample of the malware threat feed (CSV)

Streams a fixed sample of the malware threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Examples

```ruby
require 'time'
require 'whoisfreaks'

api_instance = WhoisFreaks::DatabasesStreamingApi.new
opts = {
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream a sample of the malware threat feed (CSV)
  result = api_instance.stream_threat_feed_malware_sample(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_threat_feed_malware_sample: #{e}"
end
```

#### Using the stream_threat_feed_malware_sample_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_threat_feed_malware_sample_with_http_info(opts)

```ruby
begin
  # Stream a sample of the malware threat feed (CSV)
  data, status_code, headers = api_instance.stream_threat_feed_malware_sample_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_threat_feed_malware_sample_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_threat_feed_phishing

> String stream_threat_feed_phishing(date, opts)

Stream the daily phishing threat feed (CSV)

Streams the daily phishing threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream the daily phishing threat feed (CSV)
  result = api_instance.stream_threat_feed_phishing(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_threat_feed_phishing: #{e}"
end
```

#### Using the stream_threat_feed_phishing_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_threat_feed_phishing_with_http_info(date, opts)

```ruby
begin
  # Stream the daily phishing threat feed (CSV)
  data, status_code, headers = api_instance.stream_threat_feed_phishing_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_threat_feed_phishing_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_threat_feed_phishing_sample

> String stream_threat_feed_phishing_sample(opts)

Stream a sample of the phishing threat feed (CSV)

Streams a fixed sample of the phishing threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Examples

```ruby
require 'time'
require 'whoisfreaks'

api_instance = WhoisFreaks::DatabasesStreamingApi.new
opts = {
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream a sample of the phishing threat feed (CSV)
  result = api_instance.stream_threat_feed_phishing_sample(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_threat_feed_phishing_sample: #{e}"
end
```

#### Using the stream_threat_feed_phishing_sample_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_threat_feed_phishing_sample_with_http_info(opts)

```ruby
begin
  # Stream a sample of the phishing threat feed (CSV)
  data, status_code, headers = api_instance.stream_threat_feed_phishing_sample_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_threat_feed_phishing_sample_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_threat_feed_spam

> String stream_threat_feed_spam(date, opts)

Stream the daily spam threat feed (CSV)

Streams the daily spam threat feed for a given date. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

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

api_instance = WhoisFreaks::DatabasesStreamingApi.new
date = Date.parse('2026-10-01') # Date | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints.
opts = {
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream the daily spam threat feed (CSV)
  result = api_instance.stream_threat_feed_spam(date, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_threat_feed_spam: #{e}"
end
```

#### Using the stream_threat_feed_spam_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_threat_feed_spam_with_http_info(date, opts)

```ruby
begin
  # Stream the daily spam threat feed (CSV)
  data, status_code, headers = api_instance.stream_threat_feed_spam_with_http_info(date, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_threat_feed_spam_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **Date** | yyyy-MM-dd. Streaming always requires a date, unlike the download endpoints. |  |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json


## stream_threat_feed_spam_sample

> String stream_threat_feed_spam_sample(opts)

Stream a sample of the spam threat feed (CSV)

Streams a fixed sample of the spam threat feed. No API key and no date are needed, so it is the quickest way to check the schema. Rows are streamed as plain uncompressed CSV text, so a parser can start on the first row while the rest is still arriving. Use offset and limit to walk the file in pages.

### Examples

```ruby
require 'time'
require 'whoisfreaks'

api_instance = WhoisFreaks::DatabasesStreamingApi.new
opts = {
  offset: 0, # Integer | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one.
  limit: 100 # Integer | Maximum data rows to return. Omit for the whole file. limit=0 returns the header row on its own.
}

begin
  # Stream a sample of the spam threat feed (CSV)
  result = api_instance.stream_threat_feed_spam_sample(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_threat_feed_spam_sample: #{e}"
end
```

#### Using the stream_threat_feed_spam_sample_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(String, Integer, Hash)> stream_threat_feed_spam_sample_with_http_info(opts)

```ruby
begin
  # Stream a sample of the spam threat feed (CSV)
  data, status_code, headers = api_instance.stream_threat_feed_spam_sample_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => String
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesStreamingApi->stream_threat_feed_spam_sample_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **offset** | **Integer** | Data rows to skip from the start of the file. The header row is never counted. Rows are skipped by reading forward, so a large offset costs more than a small one. | [optional] |
| **limit** | **Integer** | Maximum data rows to return. Omit for the whole file. limit&#x3D;0 returns the header row on its own. | [optional] |

### Return type

**String**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain, application/json

