# WhoisFreaks::SignupFraudIp

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **address** | **String** | The IP as sent. | [optional] |
| **is_public** | **Boolean** | false for private or reserved IPs; then no IP lookup is made and private_ip is added. | [optional] |
| **country_code** | **String** | ISO 3166-1 alpha-2 country of the IP. | [optional] |
| **country_name** | **String** | Country name. | [optional] |
| **asn** | **String** | Autonomous system number. | [optional] |
| **as_organization** | **String** | Organization that owns the AS. | [optional] |
| **as_type** | **String** | Type of network, as reported by the IP Reputation API. | [optional] |
| **threat_score** | **Integer** | 0 to 100; 50 or more adds elevated_threat_ip, 75 or more high_threat_ip. | [optional] |
| **is_vpn** | **Boolean** | VPN service. | [optional] |
| **is_proxy** | **Boolean** | Proxy. | [optional] |
| **is_residential_proxy** | **Boolean** | Residential proxy network. | [optional] |
| **is_tor** | **Boolean** | Tor exit node. | [optional] |
| **is_relay** | **Boolean** | Privacy relay egress, such as iCloud Private Relay. | [optional] |
| **is_anonymous** | **Boolean** | Any anonymizer (VPN, proxy, Tor or relay). | [optional] |
| **is_known_attacker** | **Boolean** | Known source of attacks. | [optional] |
| **is_bot** | **Boolean** | Bot activity seen from this IP. | [optional] |
| **is_known_good_bot** | **Boolean** | A known good bot, such as a search engine crawler. | [optional] |
| **is_spam** | **Boolean** | Associated with spam. | [optional] |
| **is_cloud_provider** | **Boolean** | Cloud or hosting provider. | [optional] |
| **cloud_provider** | **String** | Name of the cloud provider, when known. | [optional] |
| **is_corporate_gateway** | **Boolean** | Corporate secure web gateway (Zscaler, Netskope...); lowers the score. | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::SignupFraudIp.new(
  address: null,
  is_public: null,
  country_code: null,
  country_name: null,
  asn: null,
  as_organization: null,
  as_type: null,
  threat_score: null,
  is_vpn: null,
  is_proxy: null,
  is_residential_proxy: null,
  is_tor: null,
  is_relay: null,
  is_anonymous: null,
  is_known_attacker: null,
  is_bot: null,
  is_known_good_bot: null,
  is_spam: null,
  is_cloud_provider: null,
  cloud_provider: null,
  is_corporate_gateway: null
)
```

