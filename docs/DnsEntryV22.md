# WhoisFreaks::DnsEntryV22

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** |  | [optional] |
| **ip_address** | **String** |  | [optional] |
| **first_seen** | **String** | Date the record was first observed (yyyy-MM-dd) | [optional] |
| **last_seen** | **String** | Date the record was last observed (yyyy-MM-dd) | [optional] |
| **status** | **Boolean** |  | [optional] |
| **domain_registered** | **Boolean** |  | [optional] |
| **dns_types** | **Object** |  | [optional] |
| **dns_records** | [**Array&lt;DnsRecord&gt;**](DnsRecord.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::DnsEntryV22.new(
  domain_name: null,
  ip_address: null,
  first_seen: null,
  last_seen: null,
  status: null,
  domain_registered: null,
  dns_types: null,
  dns_records: null
)
```

