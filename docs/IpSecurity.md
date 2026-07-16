# WhoisFreaks::IpSecurity

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **threat_score** | **Integer** |  | [optional] |
| **is_tor** | **Boolean** |  | [optional] |
| **is_proxy** | **Boolean** |  | [optional] |
| **proxy_provider_names** | **Array&lt;String&gt;** |  | [optional] |
| **proxy_confidence_score** | **Integer** |  | [optional] |
| **proxy_last_seen** | **String** |  | [optional] |
| **is_residential_proxy** | **Boolean** |  | [optional] |
| **is_vpn** | **Boolean** |  | [optional] |
| **vpn_provider_names** | **Array&lt;String&gt;** |  | [optional] |
| **vpn_confidence_score** | **Integer** |  | [optional] |
| **vpn_last_seen** | **String** |  | [optional] |
| **is_relay** | **Boolean** |  | [optional] |
| **relay_provider_name** | **String** |  | [optional] |
| **is_anonymous** | **Boolean** |  | [optional] |
| **is_known_attacker** | **Boolean** |  | [optional] |
| **is_bot** | **Boolean** |  | [optional] |
| **is_spam** | **Boolean** |  | [optional] |
| **is_cloud_provider** | **Boolean** |  | [optional] |
| **cloud_provider_name** | **String** |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::IpSecurity.new(
  threat_score: null,
  is_tor: null,
  is_proxy: null,
  proxy_provider_names: null,
  proxy_confidence_score: null,
  proxy_last_seen: null,
  is_residential_proxy: null,
  is_vpn: null,
  vpn_provider_names: null,
  vpn_confidence_score: null,
  vpn_last_seen: null,
  is_relay: null,
  relay_provider_name: null,
  is_anonymous: null,
  is_known_attacker: null,
  is_bot: null,
  is_spam: null,
  is_cloud_provider: null,
  cloud_provider_name: null
)
```

