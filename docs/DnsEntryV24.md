# WhoisFreaks::DnsEntryV24

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** |  | [optional] |
| **ip_address** | **String** |  | [optional] |
| **first_seen** | **String** | Earliest firstSeen among dnsRecords (yyyy-MM-dd). null when none of them has one | [optional] |
| **last_seen** | **String** | Latest lastSeen among dnsRecords (yyyy-MM-dd) | [optional] |
| **status** | **Boolean** |  | [optional] |
| **domain_registered** | **Boolean** |  | [optional] |
| **dns_types** | **Object** |  | [optional] |
| **dns_records** | [**Array&lt;DnsRecordV24&gt;**](DnsRecordV24.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::DnsEntryV24.new(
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

