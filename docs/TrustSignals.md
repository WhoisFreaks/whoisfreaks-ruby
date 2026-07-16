# WhoisFreaks::TrustSignals

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **trust_score** | **Integer** |  | [optional] |
| **trust_band** | **String** |  | [optional] |
| **signals** | [**ReputationSignals**](ReputationSignals.md) |  | [optional] |
| **indicators** | [**ReputationIndicators**](ReputationIndicators.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::TrustSignals.new(
  trust_score: null,
  trust_band: null,
  signals: null,
  indicators: null
)
```

