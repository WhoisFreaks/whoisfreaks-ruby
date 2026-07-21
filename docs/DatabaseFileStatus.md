# WhoisFreaks::DatabaseFileStatus

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **newly** | [**NewlyStatus**](NewlyStatus.md) |  | [optional] |
| **expired** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |
| **cleaned_expired** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |
| **dropped** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |
| **dropped_with_backlinks** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |
| **threat_feed** | [**ThreatFeedStatus**](ThreatFeedStatus.md) |  | [optional] |
| **database_updates** | [**DatabaseUpdates**](DatabaseUpdates.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::DatabaseFileStatus.new(
  newly: null,
  expired: null,
  cleaned_expired: null,
  dropped: null,
  dropped_with_backlinks: null,
  threat_feed: null,
  database_updates: null
)
```

