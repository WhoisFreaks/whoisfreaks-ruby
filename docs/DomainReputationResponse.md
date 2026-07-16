# WhoisFreaks::DomainReputationResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **input** | [**DomainReputationInput**](DomainReputationInput.md) |  | [optional] |
| **assessed_at** | **String** |  | [optional] |
| **version** | **String** |  | [optional] |
| **processing_time_ms** | **Integer** |  | [optional] |
| **risk_category** | [**RiskCategory**](RiskCategory.md) |  | [optional] |
| **dga_score** | [**DgaScore**](DgaScore.md) |  | [optional] |
| **trust_signals** | [**TrustSignals**](TrustSignals.md) |  | [optional] |
| **intelligence** | [**ReputationIntelligence**](ReputationIntelligence.md) |  | [optional] |
| **evidence_summary** | [**EvidenceSummary**](EvidenceSummary.md) |  | [optional] |
| **errors** | **Array&lt;String&gt;** |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::DomainReputationResponse.new(
  input: null,
  assessed_at: null,
  version: null,
  processing_time_ms: null,
  risk_category: null,
  dga_score: null,
  trust_signals: null,
  intelligence: null,
  evidence_summary: null,
  errors: null
)
```

