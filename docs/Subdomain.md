# WhoisFreaks::Subdomain

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **subdomain** | **String** |  | [optional] |
| **first_seen** | **String** |  | [optional] |
| **last_seen** | **String** |  | [optional] |
| **inactive_from** | **String** |  | [optional] |
| **dns_records** | [**DnsResponse**](DnsResponse.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::Subdomain.new(
  subdomain: null,
  first_seen: null,
  last_seen: null,
  inactive_from: null,
  dns_records: null
)
```

