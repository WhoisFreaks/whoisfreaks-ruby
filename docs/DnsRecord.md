# WhoisFreaks::DnsRecord

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** |  | [optional] |
| **name** | **String** |  | [optional] |
| **ttl** | **Integer** |  | [optional] |
| **address** | **String** |  | [optional] |
| **priority** | **Integer** |  | [optional] |
| **exchange** | **String** |  | [optional] |
| **target** | **String** |  | [optional] |
| **strings** | **Array&lt;String&gt;** |  | [optional] |
| **host** | **String** |  | [optional] |
| **admin** | **String** |  | [optional] |
| **serial** | **Integer** |  | [optional] |
| **refresh** | **Integer** |  | [optional] |
| **_retry** | **Integer** |  | [optional] |
| **expire** | **Integer** |  | [optional] |
| **minimum** | **Integer** |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::DnsRecord.new(
  type: null,
  name: null,
  ttl: null,
  address: null,
  priority: null,
  exchange: null,
  target: null,
  strings: null,
  host: null,
  admin: null,
  serial: null,
  refresh: null,
  _retry: null,
  expire: null,
  minimum: null
)
```

