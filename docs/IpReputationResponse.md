# WhoisFreaks::IpReputationResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ip** | **String** |  | [optional] |
| **location** | [**IpLocation**](IpLocation.md) |  | [optional] |
| **network** | [**IpSecurityNetwork**](IpSecurityNetwork.md) |  | [optional] |
| **asn** | [**IpSecurityAsn**](IpSecurityAsn.md) |  | [optional] |
| **security** | [**IpSecurity**](IpSecurity.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::IpReputationResponse.new(
  ip: null,
  location: null,
  network: null,
  asn: null,
  security: null
)
```

