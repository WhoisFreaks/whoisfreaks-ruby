# WhoisFreaks::ThreatSource

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **source** | **String** |  | [optional] |
| **indicator** | **String** |  | [optional] |
| **threat_type** | **String** |  | [optional] |
| **confidence** | **Float** |  | [optional] |
| **first_seen** | **String** |  | [optional] |
| **last_seen** | **String** |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::ThreatSource.new(
  source: null,
  indicator: null,
  threat_type: null,
  confidence: null,
  first_seen: null,
  last_seen: null
)
```

