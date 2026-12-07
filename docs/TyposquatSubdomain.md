# WhoisFreaks::TyposquatSubdomain

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **subdomain** | **String** | The matching hostname. | [optional] |
| **domain** | **String** | The registrable domain the subdomain belongs to. | [optional] |
| **status** | **String** | Whether the subdomain is still resolving. | [optional] |
| **first_seen** | **String** | Date the subdomain was first seen, in YYYY-MM-DD format. | [optional] |
| **last_seen** | **String** | Date the subdomain was last seen, in YYYY-MM-DD format. | [optional] |
| **inactive_from** | **String** | Date the subdomain stopped resolving, absent while it is active. | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::TyposquatSubdomain.new(
  subdomain: null,
  domain: null,
  status: null,
  first_seen: null,
  last_seen: null,
  inactive_from: null
)
```

