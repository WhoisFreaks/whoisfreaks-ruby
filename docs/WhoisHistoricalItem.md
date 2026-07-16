# WhoisFreaks::WhoisHistoricalItem

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **num** | **Integer** |  | [optional] |
| **status** | **Boolean** |  | [optional] |
| **domain_name** | **String** |  | [optional] |
| **query_time** | **String** |  | [optional] |
| **whois_server** | **String** |  | [optional] |
| **domain_registered** | **String** |  | [optional] |
| **secure_dns** | **Boolean** |  | [optional] |
| **domain_handle** | **String** |  | [optional] |
| **create_date** | **String** |  | [optional] |
| **update_date** | **String** |  | [optional] |
| **expiry_date** | **String** |  | [optional] |
| **domain_registrar** | [**RegistrarInformation**](RegistrarInformation.md) |  | [optional] |
| **reseller_contact** | [**ResellerContact**](ResellerContact.md) |  | [optional] |
| **registrant_contact** | [**PersonalInformation**](PersonalInformation.md) |  | [optional] |
| **administrative_contact** | [**PersonalInformation**](PersonalInformation.md) |  | [optional] |
| **technical_contact** | [**PersonalInformation**](PersonalInformation.md) |  | [optional] |
| **billing_contact** | [**PersonalInformation**](PersonalInformation.md) |  | [optional] |
| **eligibility_info** | [**EligibilityInfo**](EligibilityInfo.md) |  | [optional] |
| **abuse_contact** | [**RegistrarInformation**](RegistrarInformation.md) |  | [optional] |
| **name_servers** | **Array&lt;String&gt;** |  | [optional] |
| **domain_status** | **Array&lt;String&gt;** |  | [optional] |
| **whois_raw_domain** | **String** |  | [optional] |
| **registry_data** | [**RegistryData**](RegistryData.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::WhoisHistoricalItem.new(
  num: null,
  status: null,
  domain_name: null,
  query_time: null,
  whois_server: null,
  domain_registered: null,
  secure_dns: null,
  domain_handle: null,
  create_date: null,
  update_date: null,
  expiry_date: null,
  domain_registrar: null,
  reseller_contact: null,
  registrant_contact: null,
  administrative_contact: null,
  technical_contact: null,
  billing_contact: null,
  eligibility_info: null,
  abuse_contact: null,
  name_servers: null,
  domain_status: null,
  whois_raw_domain: null,
  registry_data: null
)
```

