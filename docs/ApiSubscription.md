# WhoisFreaks::ApiSubscription

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **request_limit** | **Integer** |  | [optional] |
| **served_requests** | **Integer** |  | [optional] |
| **subscription_status** | **String** |  | [optional] |
| **surcharge_request_limit** | **Integer** |  | [optional] |
| **served_surcharge_requests** | **Integer** |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::ApiSubscription.new(
  request_limit: null,
  served_requests: null,
  subscription_status: null,
  surcharge_request_limit: null,
  served_surcharge_requests: null
)
```

