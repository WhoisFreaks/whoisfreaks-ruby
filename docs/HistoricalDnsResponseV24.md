# WhoisFreaks::HistoricalDnsResponseV24

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total_records** | **Integer** |  | [optional] |
| **total_pages** | **Integer** |  | [optional] |
| **current_page** | **Integer** |  | [optional] |
| **historical_dns_records** | [**Array&lt;DnsEntryV24&gt;**](DnsEntryV24.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::HistoricalDnsResponseV24.new(
  total_records: null,
  total_pages: null,
  current_page: null,
  historical_dns_records: null
)
```

