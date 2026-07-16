# WhoisFreaks::UpdateFrequencies

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **daily** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |
| **weekly** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |
| **monthly** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::UpdateFrequencies.new(
  daily: null,
  weekly: null,
  monthly: null
)
```

