# WhoisFreaks::DatabasesThreatFeedApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**download_threat_feed_malware**](DatabasesThreatFeedApi.md#download_threat_feed_malware) | **GET** /v3.4/download/threat-feed/malware | Download the daily malware threat feed (CSV) |
| [**download_threat_feed_malware_sample**](DatabasesThreatFeedApi.md#download_threat_feed_malware_sample) | **GET** /v3.4/download/threat-feed/malware/sample | Download a sample of the malware threat feed (CSV) |
| [**download_threat_feed_phishing**](DatabasesThreatFeedApi.md#download_threat_feed_phishing) | **GET** /v3.4/download/threat-feed/phishing | Download the daily phishing threat feed (CSV) |
| [**download_threat_feed_phishing_sample**](DatabasesThreatFeedApi.md#download_threat_feed_phishing_sample) | **GET** /v3.4/download/threat-feed/phishing/sample | Download a sample of the phishing threat feed (CSV) |
| [**download_threat_feed_spam**](DatabasesThreatFeedApi.md#download_threat_feed_spam) | **GET** /v3.4/download/threat-feed/spam | Download the daily spam threat feed (CSV) |
| [**download_threat_feed_spam_sample**](DatabasesThreatFeedApi.md#download_threat_feed_spam_sample) | **GET** /v3.4/download/threat-feed/spam/sample | Download a sample of the spam threat feed (CSV) |


## download_threat_feed_malware

> File download_threat_feed_malware(opts)

Download the daily malware threat feed (CSV)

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

api_instance = WhoisFreaks::DatabasesThreatFeedApi.new
opts = {
  date: '2026-10-01' # String | Feed date (yyyy-MM-dd); omit for the full dump of the feed
}

begin
  # Download the daily malware threat feed (CSV)
  result = api_instance.download_threat_feed_malware(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesThreatFeedApi->download_threat_feed_malware: #{e}"
end
```

#### Using the download_threat_feed_malware_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> download_threat_feed_malware_with_http_info(opts)

```ruby
begin
  # Download the daily malware threat feed (CSV)
  data, status_code, headers = api_instance.download_threat_feed_malware_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesThreatFeedApi->download_threat_feed_malware_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **String** | Feed date (yyyy-MM-dd); omit for the full dump of the feed | [optional] |

### Return type

**File**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream, application/json


## download_threat_feed_malware_sample

> File download_threat_feed_malware_sample

Download a sample of the malware threat feed (CSV)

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

api_instance = WhoisFreaks::DatabasesThreatFeedApi.new

begin
  # Download a sample of the malware threat feed (CSV)
  result = api_instance.download_threat_feed_malware_sample
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesThreatFeedApi->download_threat_feed_malware_sample: #{e}"
end
```

#### Using the download_threat_feed_malware_sample_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> download_threat_feed_malware_sample_with_http_info

```ruby
begin
  # Download a sample of the malware threat feed (CSV)
  data, status_code, headers = api_instance.download_threat_feed_malware_sample_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesThreatFeedApi->download_threat_feed_malware_sample_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**File**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream, application/json


## download_threat_feed_phishing

> File download_threat_feed_phishing(opts)

Download the daily phishing threat feed (CSV)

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

api_instance = WhoisFreaks::DatabasesThreatFeedApi.new
opts = {
  date: '2026-10-01' # String | Feed date (yyyy-MM-dd); omit for the full dump of the feed
}

begin
  # Download the daily phishing threat feed (CSV)
  result = api_instance.download_threat_feed_phishing(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesThreatFeedApi->download_threat_feed_phishing: #{e}"
end
```

#### Using the download_threat_feed_phishing_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> download_threat_feed_phishing_with_http_info(opts)

```ruby
begin
  # Download the daily phishing threat feed (CSV)
  data, status_code, headers = api_instance.download_threat_feed_phishing_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesThreatFeedApi->download_threat_feed_phishing_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **String** | Feed date (yyyy-MM-dd); omit for the full dump of the feed | [optional] |

### Return type

**File**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream, application/json


## download_threat_feed_phishing_sample

> File download_threat_feed_phishing_sample

Download a sample of the phishing threat feed (CSV)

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

api_instance = WhoisFreaks::DatabasesThreatFeedApi.new

begin
  # Download a sample of the phishing threat feed (CSV)
  result = api_instance.download_threat_feed_phishing_sample
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesThreatFeedApi->download_threat_feed_phishing_sample: #{e}"
end
```

#### Using the download_threat_feed_phishing_sample_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> download_threat_feed_phishing_sample_with_http_info

```ruby
begin
  # Download a sample of the phishing threat feed (CSV)
  data, status_code, headers = api_instance.download_threat_feed_phishing_sample_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesThreatFeedApi->download_threat_feed_phishing_sample_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**File**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream, application/json


## download_threat_feed_spam

> File download_threat_feed_spam(opts)

Download the daily spam threat feed (CSV)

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

api_instance = WhoisFreaks::DatabasesThreatFeedApi.new
opts = {
  date: '2026-10-01' # String | Feed date (yyyy-MM-dd); omit for the full dump of the feed
}

begin
  # Download the daily spam threat feed (CSV)
  result = api_instance.download_threat_feed_spam(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesThreatFeedApi->download_threat_feed_spam: #{e}"
end
```

#### Using the download_threat_feed_spam_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> download_threat_feed_spam_with_http_info(opts)

```ruby
begin
  # Download the daily spam threat feed (CSV)
  data, status_code, headers = api_instance.download_threat_feed_spam_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesThreatFeedApi->download_threat_feed_spam_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **date** | **String** | Feed date (yyyy-MM-dd); omit for the full dump of the feed | [optional] |

### Return type

**File**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream, application/json


## download_threat_feed_spam_sample

> File download_threat_feed_spam_sample

Download a sample of the spam threat feed (CSV)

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

api_instance = WhoisFreaks::DatabasesThreatFeedApi.new

begin
  # Download a sample of the spam threat feed (CSV)
  result = api_instance.download_threat_feed_spam_sample
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesThreatFeedApi->download_threat_feed_spam_sample: #{e}"
end
```

#### Using the download_threat_feed_spam_sample_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(File, Integer, Hash)> download_threat_feed_spam_sample_with_http_info

```ruby
begin
  # Download a sample of the spam threat feed (CSV)
  data, status_code, headers = api_instance.download_threat_feed_spam_sample_with_http_info
  p status_code # => 2xx
  p headers # => { ... }
  p data # => File
rescue WhoisFreaks::ApiError => e
  puts "Error when calling DatabasesThreatFeedApi->download_threat_feed_spam_sample_with_http_info: #{e}"
end
```

### Parameters

This endpoint does not need any parameter.

### Return type

**File**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/octet-stream, application/json

