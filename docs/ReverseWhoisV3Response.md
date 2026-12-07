# WhoisFreaks::ReverseWhoisV3Response

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **Boolean** |  | [optional] |
| **total_records** | **Integer** | Approximate number of distinct matching domains | [optional] |
| **current_page** | **Integer** |  | [optional] |
| **total_pages** | **Integer** |  | [optional] |
| **has_next_page** | **Boolean** | True when nextPageToken is set. The page after the last full page can come back empty. | [optional] |
| **next_page_token** | **String** | Pass as pageToken to get the next page | [optional] |
| **data** | [**Array&lt;WhoisRecordV3&gt;**](WhoisRecordV3.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::ReverseWhoisV3Response.new(
  status: null,
  total_records: null,
  current_page: null,
  total_pages: null,
  has_next_page: null,
  next_page_token: null,
  data: null
)
```

