# WhoisFreaks::ReverseDnsResponseV24

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total_records** | **Integer** | Matching records. When totalRecordsCapped is true this is the cap, not the real total. | [optional] |
| **total_records_capped** | **Boolean** | True when counting stopped at the 10,000 cap, so the real total is higher. Present from v2.3 onwards. | [optional] |
| **total_pages** | **Integer** |  | [optional] |
| **current_page** | **Integer** |  | [optional] |
| **reverse_dns_records** | [**Array&lt;DnsEntryV24&gt;**](DnsEntryV24.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::ReverseDnsResponseV24.new(
  total_records: null,
  total_records_capped: null,
  total_pages: null,
  current_page: null,
  reverse_dns_records: null
)
```

