# WhoisFreaks::ThreatFeedStatus

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **phishing** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |
| **malware** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |
| **spam** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::ThreatFeedStatus.new(
  phishing: null,
  malware: null,
  spam: null
)
```

