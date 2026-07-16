# WhoisFreaks::ReputationIndicators

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **is_newly_registered** | **Boolean** |  | [optional] |
| **uses_free_extension** | **Boolean** |  | [optional] |
| **uses_free_ssl** | **Boolean** |  | [optional] |
| **has_privacy_whois** | **Boolean** |  | [optional] |
| **ssl_age_days** | **Integer** |  | [optional] |
| **has_dmarc** | **Boolean** |  | [optional] |
| **has_spf** | **Boolean** |  | [optional] |
| **redirects_externally** | **Boolean** |  | [optional] |
| **javascript_obfuscated** | **Boolean** |  | [optional] |
| **domain_age_days** | **Integer** |  | [optional] |
| **registrar** | **String** |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::ReputationIndicators.new(
  is_newly_registered: null,
  uses_free_extension: null,
  uses_free_ssl: null,
  has_privacy_whois: null,
  ssl_age_days: null,
  has_dmarc: null,
  has_spf: null,
  redirects_externally: null,
  javascript_obfuscated: null,
  domain_age_days: null,
  registrar: null
)
```

