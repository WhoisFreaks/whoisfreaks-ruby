# WhoisFreaks::DnsRecordV24

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **Integer** | Numeric DNS record type: 1 A, 2 NS, 5 CNAME, 6 SOA, 12 PTR, 15 MX, 16 TXT, 28 AAAA, 99 SPF. | [optional] |
| **dns_type** | **String** | Record type name, e.g. A, MX, TXT | [optional] |
| **name** | **String** |  | [optional] |
| **ttl** | **Integer** |  | [optional] |
| **raw_text** | **String** | The record in zone-file format | [optional] |
| **r_rset_type** | **Integer** |  | [optional] |
| **first_seen** | **String** | Date this record was first observed (yyyy-MM-dd). null for a few old records whose first day is not known | [optional] |
| **last_seen** | **String** | Date this record was last observed (yyyy-MM-dd) | [optional] |
| **single_name** | **String** | Target host for NS, CNAME and PTR records | [optional] |
| **address** | **String** |  | [optional] |
| **priority** | **Integer** |  | [optional] |
| **exchange** | **String** |  | [optional] |
| **target** | **String** |  | [optional] |
| **strings** | **Array&lt;String&gt;** |  | [optional] |
| **host** | **String** |  | [optional] |
| **admin** | **String** |  | [optional] |
| **serial** | **Integer** | SOA serial; values above 2^31 are common, so it is 64-bit | [optional] |
| **refresh** | **Integer** |  | [optional] |
| **_retry** | **Integer** |  | [optional] |
| **expire** | **Integer** |  | [optional] |
| **minimum** | **Integer** |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::DnsRecordV24.new(
  type: null,
  dns_type: null,
  name: null,
  ttl: null,
  raw_text: null,
  r_rset_type: null,
  first_seen: null,
  last_seen: null,
  single_name: null,
  address: null,
  priority: null,
  exchange: null,
  target: null,
  strings: null,
  host: null,
  admin: null,
  serial: null,
  refresh: null,
  _retry: null,
  expire: null,
  minimum: null
)
```

