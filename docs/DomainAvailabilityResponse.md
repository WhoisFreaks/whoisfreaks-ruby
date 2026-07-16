# WhoisFreaks::DomainAvailabilityResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain** | **String** |  | [optional] |
| **availability** | **String** |  | [optional] |
| **message** | **String** |  | [optional] |
| **domain_available_response** | [**Array&lt;DomainAvailabilityItem&gt;**](DomainAvailabilityItem.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::DomainAvailabilityResponse.new(
  domain: null,
  availability: null,
  message: null,
  domain_available_response: null
)
```

