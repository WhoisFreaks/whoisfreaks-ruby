# WhoisFreaks::SslResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** |  | [optional] |
| **query_time** | **String** |  | [optional] |
| **ssl_certificates** | [**Array&lt;SslCertificate&gt;**](SslCertificate.md) |  | [optional] |
| **ssl_raw** | **String** |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::SslResponse.new(
  domain_name: null,
  query_time: null,
  ssl_certificates: null,
  ssl_raw: null
)
```

