# WhoisFreaks::ContactDetail

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | What the value is. | [optional] |
| **value** | **String** | The email address in lowercase, or the phone or fax number in E.164 form. | [optional] |
| **source_page** | **String** | A page of the site the value was found on. | [optional] |
| **first_seen** | **Date** | Date of the first crawl the value was seen in. | [optional] |
| **last_seen** | **Date** | Date of the latest crawl the value was seen in. An old date means the site may no longer show it. | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::ContactDetail.new(
  type: null,
  value: null,
  source_page: null,
  first_seen: null,
  last_seen: null
)
```

