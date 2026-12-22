# WhoisFreaks::DomainAvailabilityItemV3

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain** | **String** |  | [optional] |
| **availability** | **String** | AVAILABLE, UNAVAILABLE or UNKNOWN (the lookup failed) | [optional] |
| **status** | **Boolean** | Bulk checks only. Whether this domain&#39;s result was fetched. | [optional] |
| **lifecycle_stage** | **String** | UNAVAILABLE domains only. Where the domain is in its lifecycle, read from its live WHOIS record: registered (within its registration period), expired (past its expiry date, in the registrar&#39;s grace period), redemption (deleted by the registrar, still restorable for a fee), pending_delete (no longer restorable, deleted by the registry within about 5 days) or restricted (reserved, blocked or not open for registration). | [optional] |
| **expiry_date** | **String** | UNAVAILABLE domains only. The expiry date from the live WHOIS record (the registry&#39;s when the registrar gives none). Left out when the record has none. | [optional] |
| **domain_status** | **Array&lt;String&gt;** | UNAVAILABLE domains only. The record&#39;s status codes, registrar and registry together, in lower case (clienttransferprohibited, redemptionperiod, pendingdelete). | [optional] |
| **message** | **String** | Restricted when the registry&#39;s WHOIS reports the name as reserved or blocked. | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::DomainAvailabilityItemV3.new(
  domain: null,
  availability: null,
  status: null,
  lifecycle_stage: registered,
  expiry_date: 2027-03-19,
  domain_status: null,
  message: null
)
```

