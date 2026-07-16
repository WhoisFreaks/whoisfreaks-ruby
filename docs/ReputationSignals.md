# WhoisFreaks::ReputationSignals

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **positive** | [**Array&lt;ReputationSignal&gt;**](ReputationSignal.md) |  | [optional] |
| **negative** | [**Array&lt;ReputationSignal&gt;**](ReputationSignal.md) |  | [optional] |
| **neutral** | [**Array&lt;ReputationSignal&gt;**](ReputationSignal.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::ReputationSignals.new(
  positive: null,
  negative: null,
  neutral: null
)
```

