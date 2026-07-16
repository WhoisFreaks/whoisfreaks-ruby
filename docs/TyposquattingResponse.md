# WhoisFreaks::TyposquattingResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **Boolean** |  | [optional] |
| **total_records** | **Integer** |  | [optional] |
| **current_page** | **Integer** |  | [optional] |
| **total_pages** | **Integer** |  | [optional] |
| **has_next_page** | **Boolean** |  | [optional] |
| **next_page_token** | **String** |  | [optional] |
| **domains** | [**Array&lt;TyposquattingDomain&gt;**](TyposquattingDomain.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::TyposquattingResponse.new(
  status: null,
  total_records: null,
  current_page: null,
  total_pages: null,
  has_next_page: null,
  next_page_token: null,
  domains: null
)
```

