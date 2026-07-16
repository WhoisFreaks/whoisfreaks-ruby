# WhoisFreaks::ReputationIntelligence

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ioc_type** | **String** |  | [optional] |
| **ioc_value** | **String** |  | [optional] |
| **related_iocs** | [**Array&lt;RelatedIoc&gt;**](RelatedIoc.md) |  | [optional] |
| **feed_tags** | **Array&lt;String&gt;** |  | [optional] |
| **stix_pattern** | **String** |  | [optional] |
| **recommended_action** | **String** |  | [optional] |
| **first_seen** | **String** |  | [optional] |
| **last_seen** | **String** |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::ReputationIntelligence.new(
  ioc_type: null,
  ioc_value: null,
  related_iocs: null,
  feed_tags: null,
  stix_pattern: null,
  recommended_action: null,
  first_seen: null,
  last_seen: null
)
```

