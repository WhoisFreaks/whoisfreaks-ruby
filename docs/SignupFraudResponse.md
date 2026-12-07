# WhoisFreaks::SignupFraudResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **request_id** | **String** | ID of this check. Quote it when you contact support about a result. | [optional] |
| **verdict** | **String** | The decision for this signup. allow: let it through. review: add a step (email verification, CAPTCHA, phone check, or hold free credits). block: refuse it, or create the account without trial credits. | [optional] |
| **risk_score** | **Integer** | Sum of the weights of the reasons that fired, capped to 0 to 100. Hard-block reasons set it to 100. | [optional] |
| **risk_level** | **String** | low (0 to 39), medium (40 to 69) or high (70 to 100). | [optional] |
| **reasons** | [**Array&lt;SignupFraudReason&gt;**](SignupFraudReason.md) | Every signal that fired, hard blocks first, then by weight. Empty when nothing fired. | [optional] |
| **email** | [**SignupFraudEmail**](SignupFraudEmail.md) |  | [optional] |
| **domain** | [**SignupFraudDomain**](SignupFraudDomain.md) |  | [optional] |
| **ip** | [**SignupFraudIp**](SignupFraudIp.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::SignupFraudResponse.new(
  request_id: null,
  verdict: null,
  risk_score: null,
  risk_level: null,
  reasons: null,
  email: null,
  domain: null,
  ip: null
)
```

