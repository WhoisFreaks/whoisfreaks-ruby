# WhoisFreaks::RiskCategory

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **verdict** | **String** |  | [optional] |
| **confidence** | **Float** |  | [optional] |
| **primary_threat** | **String** |  | [optional] |
| **severity** | **String** |  | [optional] |
| **threat_types** | **Array&lt;String&gt;** |  | [optional] |
| **sources** | [**Array&lt;ThreatSource&gt;**](ThreatSource.md) |  | [optional] |
| **pivot_matches** | [**Array&lt;PivotMatch&gt;**](PivotMatch.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::RiskCategory.new(
  verdict: null,
  confidence: null,
  primary_threat: null,
  severity: null,
  threat_types: null,
  sources: null,
  pivot_matches: null
)
```

