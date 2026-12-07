# WhoisFreaks::HistoricalDnsResponseV22

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total_records** | **Integer** |  | [optional] |
| **total_pages** | **Integer** |  | [optional] |
| **current_page** | **Integer** |  | [optional] |
| **historical_dns_records** | [**Array&lt;DnsEntryV22&gt;**](DnsEntryV22.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::HistoricalDnsResponseV22.new(
  total_records: null,
  total_pages: null,
  current_page: null,
  historical_dns_records: null
)
```

