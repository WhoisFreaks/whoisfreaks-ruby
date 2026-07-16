# WhoisFreaks::SslExtensionsInfo

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **authority_key_identifier** | **String** |  | [optional] |
| **subject_key_identifier** | **String** |  | [optional] |
| **key_usages** | **Array&lt;String&gt;** |  | [optional] |
| **extended_key_usages** | **Array&lt;String&gt;** |  | [optional] |
| **crl_distribution_points** | **Array&lt;String&gt;** |  | [optional] |
| **authority_info_access** | [**SslAuthorityInfo**](SslAuthorityInfo.md) |  | [optional] |
| **subject_alternative_names** | [**SslAlternateNames**](SslAlternateNames.md) |  | [optional] |
| **certificate_policies** | [**Array&lt;SslCertificatePolicy&gt;**](SslCertificatePolicy.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::SslExtensionsInfo.new(
  authority_key_identifier: null,
  subject_key_identifier: null,
  key_usages: null,
  extended_key_usages: null,
  crl_distribution_points: null,
  authority_info_access: null,
  subject_alternative_names: null,
  certificate_policies: null
)
```

