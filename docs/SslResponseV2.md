# WhoisFreaks::SslResponseV2

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** |  | [optional] |
| **query_time** | **String** | yyyy-MM-dd HH:mm:ss | [optional] |
| **ip_address** | **String** | IP address the non-SNI certificates were fetched from | [optional] |
| **sni_ssl_certificates** | [**Array&lt;SslCertificate&gt;**](SslCertificate.md) |  | [optional] |
| **non_sni_ssl_certificates** | [**Array&lt;SslCertificate&gt;**](SslCertificate.md) |  | [optional] |
| **sni_ssl_raw** | **String** | Raw PEM of the SNI certificates, with sslRaw&#x3D;true | [optional] |
| **non_sni_ssl_raw** | **String** | Raw PEM of the non-SNI certificates, with sslRaw&#x3D;true | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::SslResponseV2.new(
  domain_name: null,
  query_time: null,
  ip_address: null,
  sni_ssl_certificates: null,
  non_sni_ssl_certificates: null,
  sni_ssl_raw: null,
  non_sni_ssl_raw: null
)
```

