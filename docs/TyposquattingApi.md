# WhoisFreaks::TyposquattingApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**typosquatting**](TyposquattingApi.md#typosquatting) | **GET** /v3.0/domain/typos | Typosquatting Lookup |


## typosquatting

> <TyposquattingResponse> typosquatting(opts)

Typosquatting Lookup

Find typo variants of a brand. 5 credits per page.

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

api_instance = WhoisFreaks::TyposquattingApi.new
opts = {
  keyword: 'keyword_example', # String | 
  pattern: 'pattern_example', # String | 
  page_token: 'page_token_example' # String | 
}

begin
  # Typosquatting Lookup
  result = api_instance.typosquatting(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling TyposquattingApi->typosquatting: #{e}"
end
```

#### Using the typosquatting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TyposquattingResponse>, Integer, Hash)> typosquatting_with_http_info(opts)

```ruby
begin
  # Typosquatting Lookup
  data, status_code, headers = api_instance.typosquatting_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TyposquattingResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling TyposquattingApi->typosquatting_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **keyword** | **String** |  | [optional] |
| **pattern** | **String** |  | [optional] |
| **page_token** | **String** |  | [optional] |

### Return type

[**TyposquattingResponse**](TyposquattingResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

