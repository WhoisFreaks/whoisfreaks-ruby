# WhoisFreaks::SignupFraudDomainReputation

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **verdict** | **String** | Domain Reputation verdict. | [optional] |
| **severity** | **String** | Severity of the main threat. | [optional] |
| **confidence** | **Float** | Confidence of the verdict, 0 to 1. | [optional] |
| **trust_score** | **Integer** | 0 to 100; higher is more trustworthy. | [optional] |
| **trust_band** | **String** | Band of trust_score. | [optional] |
| **is_dga** | **Boolean** | The name looks algorithmically generated. | [optional] |
| **dga_score** | **Float** | 0 to 1 DGA likelihood. | [optional] |
| **threat_types** | **Array&lt;String&gt;** | Threat categories matched, such as phishing or spam. | [optional] |
| **pivot_matches** | [**Array&lt;SignupFraudDomainReputationPivotMatchesInner&gt;**](SignupFraudDomainReputationPivotMatchesInner.md) | Infrastructure shared with known malicious domains. | [optional] |
| **recommended_action** | **String** | Domain Reputation&#39;s own recommendation. | [optional] |
| **deliverability_score** | **Integer** | Email setup score, 0 to 100. | [optional] |
| **deliverability_grade** | **String** | Grade of deliverability_score. | [optional] |
| **dkim_found** | **Boolean** | A DKIM selector was found. | [optional] |
| **why_flagged** | **Array&lt;String&gt;** | Human-readable reasons from Domain Reputation. | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::SignupFraudDomainReputation.new(
  verdict: null,
  severity: null,
  confidence: null,
  trust_score: null,
  trust_band: null,
  is_dga: null,
  dga_score: null,
  threat_types: null,
  pivot_matches: null,
  recommended_action: null,
  deliverability_score: null,
  deliverability_grade: null,
  dkim_found: null,
  why_flagged: null
)
```

