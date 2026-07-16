# WhoisFreaks::NewlyStatus

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **gtld** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |
| **cctld** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |
| **dns** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |
| **cleaned_gtld** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |
| **cleaned_cctld** | [**DateRangeStatus**](DateRangeStatus.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::NewlyStatus.new(
  gtld: null,
  cctld: null,
  dns: null,
  cleaned_gtld: null,
  cleaned_cctld: null
)
```

