# WhoisFreaks::ReverseDnsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **total_records** | **Integer** |  | [optional] |
| **total_pages** | **Integer** |  | [optional] |
| **current_page** | **Integer** |  | [optional] |
| **reverse_dns_records** | [**Array&lt;DnsResponse&gt;**](DnsResponse.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::ReverseDnsResponse.new(
  total_records: null,
  total_pages: null,
  current_page: null,
  reverse_dns_records: null
)
```

