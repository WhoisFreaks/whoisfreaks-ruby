# WhoisFreaks::ContactDetailsApi

All URIs are relative to *https://api.whoisfreaks.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**contact_details**](ContactDetailsApi.md#contact_details) | **GET** /v1.0/contact-details | Contact Details Lookup |


## contact_details

> <ContactDetailsResponse> contact_details(domain_name, opts)

Contact Details Lookup

Returns the emails, phone numbers and fax numbers a website publishes for itself, each with the page it was found on and the dates it was first and last seen in our crawl. Phone and fax numbers are in E.164 form. Contacts that belong to someone else (other companies' emails, values from long lists and directories, values shared by many websites, and people-search or public-records sites) are filtered out. Up to 100 contacts per page.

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

api_instance = WhoisFreaks::ContactDetailsApi.new
domain_name = 'cloudflare.com' # String | The website to look up, e.g. cloudflare.com or shop.example.com. A full URL and internationalized names are accepted too. A leading www. is removed, so www.example.com and example.com return the same record; any other subdomain is looked up as its own record.
opts = {
  type: 'email', # String | Returns only that type (any case), best first, with only that type's total. Leave it out to get all three types in one list, with a total for each.
  page: 56 # Integer | Page number, starting at 1. Each page holds up to 100 contacts.
}

begin
  # Contact Details Lookup
  result = api_instance.contact_details(domain_name, opts)
  p result
rescue WhoisFreaks::ApiError => e
  puts "Error when calling ContactDetailsApi->contact_details: #{e}"
end
```

#### Using the contact_details_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ContactDetailsResponse>, Integer, Hash)> contact_details_with_http_info(domain_name, opts)

```ruby
begin
  # Contact Details Lookup
  data, status_code, headers = api_instance.contact_details_with_http_info(domain_name, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ContactDetailsResponse>
rescue WhoisFreaks::ApiError => e
  puts "Error when calling ContactDetailsApi->contact_details_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** | The website to look up, e.g. cloudflare.com or shop.example.com. A full URL and internationalized names are accepted too. A leading www. is removed, so www.example.com and example.com return the same record; any other subdomain is looked up as its own record. |  |
| **type** | **String** | Returns only that type (any case), best first, with only that type&#39;s total. Leave it out to get all three types in one list, with a total for each. | [optional] |
| **page** | **Integer** | Page number, starting at 1. Each page holds up to 100 contacts. | [optional][default to 1] |

### Return type

[**ContactDetailsResponse**](ContactDetailsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

