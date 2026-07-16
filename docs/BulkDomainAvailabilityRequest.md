# WhoisFreaks::BulkDomainAvailabilityRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_names** | **Array&lt;String&gt;** | Mode 1 — list of full domain names. Cannot be used with tld. | [optional] |
| **tld** | **Array&lt;String&gt;** | Mode 2 — TLDs to check against the domain query param. Cannot be used with domainNames. | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::BulkDomainAvailabilityRequest.new(
  domain_names: null,
  tld: null
)
```

