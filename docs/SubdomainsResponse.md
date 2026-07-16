# WhoisFreaks::SubdomainsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain** | **String** |  | [optional] |
| **status** | **Boolean** |  | [optional] |
| **current_page** | **Integer** |  | [optional] |
| **total_pages** | **Integer** |  | [optional] |
| **query_time** | **String** |  | [optional] |
| **total_records** | **Integer** |  | [optional] |
| **subdomains** | [**Array&lt;Subdomain&gt;**](Subdomain.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::SubdomainsResponse.new(
  domain: null,
  status: null,
  current_page: null,
  total_pages: null,
  query_time: null,
  total_records: null,
  subdomains: null
)
```

