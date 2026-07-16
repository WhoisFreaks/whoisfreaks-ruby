# WhoisFreaks::DnsResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** |  | [optional] |
| **ip_address** | **String** |  | [optional] |
| **query_time** | **String** |  | [optional] |
| **status** | **Boolean** |  | [optional] |
| **domain_registered** | **Boolean** |  | [optional] |
| **dns_types** | **Object** |  | [optional] |
| **dns_records** | [**Array&lt;DnsRecord&gt;**](DnsRecord.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::DnsResponse.new(
  domain_name: null,
  ip_address: null,
  query_time: null,
  status: null,
  domain_registered: null,
  dns_types: null,
  dns_records: null
)
```

