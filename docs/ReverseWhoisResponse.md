# WhoisFreaks::ReverseWhoisResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total_result** | **Integer** |  | [optional] |
| **total_pages** | **Integer** |  | [optional] |
| **current_page** | **Integer** |  | [optional] |
| **whois_domains_historical** | [**Array&lt;WhoisHistoricalItem&gt;**](WhoisHistoricalItem.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::ReverseWhoisResponse.new(
  total_result: null,
  total_pages: null,
  current_page: null,
  whois_domains_historical: null
)
```

