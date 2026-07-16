# WhoisFreaks::WhoisHistoricalResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **Boolean** |  | [optional] |
| **whois** | **String** |  | [optional] |
| **total_records** | **String** |  | [optional] |
| **whois_domains_historical** | [**Array&lt;WhoisHistoricalItem&gt;**](WhoisHistoricalItem.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::WhoisHistoricalResponse.new(
  status: null,
  whois: null,
  total_records: null,
  whois_domains_historical: null
)
```

