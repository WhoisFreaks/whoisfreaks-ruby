# WhoisFreaks::ReverseDnsResponseV22

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total_records** | **Integer** |  | [optional] |
| **total_pages** | **Integer** |  | [optional] |
| **current_page** | **Integer** |  | [optional] |
| **reverse_dns_records** | [**Array&lt;DnsEntryV22&gt;**](DnsEntryV22.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::ReverseDnsResponseV22.new(
  total_records: null,
  total_pages: null,
  current_page: null,
  reverse_dns_records: null
)
```

