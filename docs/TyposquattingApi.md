# WhoisFreaks::TyposquattingApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**subdomain_typosquatting**](TyposquattingApi.md#subdomain_typosquatting) | **GET** /v3.0/subdomains/typos | Subdomain Typosquatting Lookup |
| [**typosquatting**](TyposquattingApi.md#typosquatting) | **GET** /v3.0/domain/typos | Typosquatting Lookup |
| [**typosquatting_v31**](TyposquattingApi.md#typosquatting_v31) | **GET** /v3.1/domain/typos | Typosquatting Lookup with Variant Type (v3.1) |


## subdomain_typosquatting

> <TyposquatSubdomainsResponse> subdomain_typosquatting(opts)

Subdomain Typosquatting Lookup

Find subdomains that carry a typo variant of a brand as one of their labels, such as login.paypa1.example.com. Phishing pages often hide the brand in the subdomain of an unrelated domain, so these hosts never show up in a domain typosquatting search. Pass either keyword or pattern, not both. 5 credits per page.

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
  keyword: 'paypal', # String | Brand or label to find typo variants for. 3 to 63 characters, letters, digits and hyphens, a single label with no dots, and it cannot start or end with a hyphen.
  pattern: 'paypa*', # String | Wildcard search string, where '*' matches any characters and '?' matches one. At most 2 wildcards, at least 5 characters besides the wildcards, and no more than 63 characters in total.
  page_token: 'page_token_example', # String | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern.
  fetch_size: 56 # Integer | Subdomains per page. 100 when the parameter is left out, and values above 10000 are capped at 10000.
}

begin
  # Subdomain Typosquatting Lookup
  result = api_instance.subdomain_typosquatting(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling TyposquattingApi->subdomain_typosquatting: #{e}"
end
```

#### Using the subdomain_typosquatting_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TyposquatSubdomainsResponse>, Integer, Hash)> subdomain_typosquatting_with_http_info(opts)

```ruby
begin
  # Subdomain Typosquatting Lookup
  data, status_code, headers = api_instance.subdomain_typosquatting_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TyposquatSubdomainsResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling TyposquattingApi->subdomain_typosquatting_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **keyword** | **String** | Brand or label to find typo variants for. 3 to 63 characters, letters, digits and hyphens, a single label with no dots, and it cannot start or end with a hyphen. | [optional] |
| **pattern** | **String** | Wildcard search string, where &#39;*&#39; matches any characters and &#39;?&#39; matches one. At most 2 wildcards, at least 5 characters besides the wildcards, and no more than 63 characters in total. | [optional] |
| **page_token** | **String** | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern. | [optional] |
| **fetch_size** | **Integer** | Subdomains per page. 100 when the parameter is left out, and values above 10000 are capped at 10000. | [optional][default to 100] |

### Return type

[**TyposquatSubdomainsResponse**](TyposquatSubdomainsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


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
  keyword: 'whoisfreaks', # String | 
  pattern: 'whois*', # String | 
  page_token: 'page_token_example', # String | 
  include_combos: true # Boolean | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page.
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
| **include_combos** | **Boolean** | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page. | [optional][default to false] |

### Return type

[**TyposquattingResponse**](TyposquattingResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## typosquatting_v31

> <TyposquattingResponseV31> typosquatting_v31(opts)

Typosquatting Lookup with Variant Type (v3.1)

Find registered domains that look like a brand. Same request, results and price as v3.0; v3.1 also returns variantType for each domain, which says what kind of lookalike it is. Pass either keyword or pattern, not both. 5 credits per page.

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
  keyword: 'whoisfreaks', # String | Brand or label to find lookalike domains for. Pass either keyword or pattern, not both.
  pattern: 'whois*', # String | Wildcard search string, where '*' matches any characters. Pass either keyword or pattern, not both.
  page_token: 'page_token_example', # String | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern, and send includeCombos again if the first request used it.
  include_combos: true # Boolean | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page.
}

begin
  # Typosquatting Lookup with Variant Type (v3.1)
  result = api_instance.typosquatting_v31(opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling TyposquattingApi->typosquatting_v31: #{e}"
end
```

#### Using the typosquatting_v31_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<TyposquattingResponseV31>, Integer, Hash)> typosquatting_v31_with_http_info(opts)

```ruby
begin
  # Typosquatting Lookup with Variant Type (v3.1)
  data, status_code, headers = api_instance.typosquatting_v31_with_http_info(opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <TyposquattingResponseV31>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling TyposquattingApi->typosquatting_v31_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **keyword** | **String** | Brand or label to find lookalike domains for. Pass either keyword or pattern, not both. | [optional] |
| **pattern** | **String** | Wildcard search string, where &#39;*&#39; matches any characters. Pass either keyword or pattern, not both. | [optional] |
| **page_token** | **String** | Token from nextPageToken in the previous response, needed from page 2 onward. Send it with the original keyword or pattern, and send includeCombos again if the first request used it. | [optional] |
| **include_combos** | **Boolean** | Set true to also return registered domains whose name starts with the keyword, such as googlepay.net for google. Works only with keyword and is ignored with pattern. Send it again with pageToken on every page. | [optional][default to false] |

### Return type

[**TyposquattingResponseV31**](TyposquattingResponseV31.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

