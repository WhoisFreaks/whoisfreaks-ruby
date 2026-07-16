# WhoisFreaks::SslCertificate

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **chain_order** | **String** |  | [optional] |
| **authentication_type** | **String** |  | [optional] |
| **validity_start_date** | **String** |  | [optional] |
| **validity_end_date** | **String** |  | [optional] |
| **serial_number** | **String** |  | [optional] |
| **signature_algorithm** | **String** |  | [optional] |
| **subject** | [**SslUnitInfo**](SslUnitInfo.md) |  | [optional] |
| **issuer** | [**SslUnitInfo**](SslUnitInfo.md) |  | [optional] |
| **public_key** | [**SslPublicKeyInfo**](SslPublicKeyInfo.md) |  | [optional] |
| **extensions** | [**SslExtensionsInfo**](SslExtensionsInfo.md) |  | [optional] |
| **pem_raw** | **String** |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::SslCertificate.new(
  chain_order: null,
  authentication_type: null,
  validity_start_date: null,
  validity_end_date: null,
  serial_number: null,
  signature_algorithm: null,
  subject: null,
  issuer: null,
  public_key: null,
  extensions: null,
  pem_raw: null
)
```

