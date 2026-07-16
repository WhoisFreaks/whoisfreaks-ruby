# WhoisFreaks::DatabaseUpdates

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_whois** | [**UpdateFrequencies**](UpdateFrequencies.md) |  | [optional] |
| **dns** | [**UpdateFrequencies**](UpdateFrequencies.md) |  | [optional] |
| **subdomains** | [**UpdateFrequencies**](UpdateFrequencies.md) |  | [optional] |
| **ip_whois** | [**UpdateFrequencies**](UpdateFrequencies.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::DatabaseUpdates.new(
  domain_whois: null,
  dns: null,
  subdomains: null,
  ip_whois: null
)
```

