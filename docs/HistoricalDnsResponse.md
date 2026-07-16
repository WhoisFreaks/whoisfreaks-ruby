# WhoisFreaks::HistoricalDnsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total_pages** | **Integer** |  | [optional] |
| **curren_page** | **Integer** |  | [optional] |
| **total_records** | **Integer** |  | [optional] |
| **historical_dns** | [**Array&lt;DnsResponse&gt;**](DnsResponse.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::HistoricalDnsResponse.new(
  total_pages: null,
  curren_page: null,
  total_records: null,
  historical_dns: null
)
```

