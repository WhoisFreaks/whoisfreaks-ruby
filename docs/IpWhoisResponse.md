# WhoisFreaks::IpWhoisResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **status** | **Boolean** |  | [optional] |
| **ip_address** | **String** |  | [optional] |
| **as_number** | **String** |  | [optional] |
| **query_time** | **String** |  | [optional] |
| **whois_server** | **String** |  | [optional] |
| **whois_raw_response** | **String** |  | [optional] |
| **r_whois_raw_response** | **String** |  | [optional] |
| **inet_nums** | [**Array&lt;InetNum&gt;**](InetNum.md) |  | [optional] |
| **organization** | [**WhoisOrganization**](WhoisOrganization.md) |  | [optional] |
| **irt** | [**Irt**](Irt.md) |  | [optional] |
| **administrative_contacts** | [**Array&lt;WhoisPerson&gt;**](WhoisPerson.md) |  | [optional] |
| **technical_contacts** | [**Array&lt;WhoisPerson&gt;**](WhoisPerson.md) |  | [optional] |
| **abuse_contacts** | [**Array&lt;WhoisPerson&gt;**](WhoisPerson.md) |  | [optional] |
| **routes** | [**Array&lt;Route&gt;**](Route.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::IpWhoisResponse.new(
  status: null,
  ip_address: null,
  as_number: null,
  query_time: null,
  whois_server: null,
  whois_raw_response: null,
  r_whois_raw_response: null,
  inet_nums: null,
  organization: null,
  irt: null,
  administrative_contacts: null,
  technical_contacts: null,
  abuse_contacts: null,
  routes: null
)
```

