# WhoisFreaks::DomainAvailabilityResponseV3

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain** | **String** |  | [optional] |
| **availability** | **String** | AVAILABLE, UNAVAILABLE or UNKNOWN (the lookup failed) | [optional] |
| **lifecycle_stage** | **String** | UNAVAILABLE domains only: registered, expired, redemption, pending_delete or restricted. See DomainAvailabilityItemV3. | [optional] |
| **expiry_date** | **String** | UNAVAILABLE domains only. The expiry date from the live WHOIS record. | [optional] |
| **domain_status** | **Array&lt;String&gt;** | UNAVAILABLE domains only. The record&#39;s status codes, in lower case. | [optional] |
| **message** | **String** | Restricted when the registry&#39;s WHOIS reports the name as reserved or blocked. | [optional] |
| **domain_available_response** | [**Array&lt;DomainAvailabilityItemV3&gt;**](DomainAvailabilityItemV3.md) | Returned instead of domain and availability when sug&#x3D;true. | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::DomainAvailabilityResponseV3.new(
  domain: null,
  availability: null,
  lifecycle_stage: null,
  expiry_date: null,
  domain_status: null,
  message: null,
  domain_available_response: null
)
```

