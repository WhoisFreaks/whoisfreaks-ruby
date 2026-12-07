# WhoisFreaks::WhoisRecordV3

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** |  | [optional] |
| **query_time** | **String** | yyyy-MM-dd HH:mm:ss | [optional] |
| **secure_dns** | **Boolean** |  | [optional] |
| **domain_handle** | **String** |  | [optional] |
| **create_date** | **String** |  | [optional] |
| **update_date** | **String** |  | [optional] |
| **expiry_date** | **String** |  | [optional] |
| **domain_registrar** | [**RegistrarInformationV3**](RegistrarInformationV3.md) |  | [optional] |
| **reseller_contact** | [**ResellerContactV3**](ResellerContactV3.md) |  | [optional] |
| **registrant_contact** | [**ContactV3**](ContactV3.md) |  | [optional] |
| **administrative_contact** | [**ContactV3**](ContactV3.md) |  | [optional] |
| **technical_contact** | [**ContactV3**](ContactV3.md) |  | [optional] |
| **billing_contact** | [**ContactV3**](ContactV3.md) |  | [optional] |
| **eligibility_info** | [**EligibilityInfoV3**](EligibilityInfoV3.md) |  | [optional] |
| **abuse_contact** | [**RegistrarInformationV3**](RegistrarInformationV3.md) |  | [optional] |
| **name_servers** | **Array&lt;String&gt;** |  | [optional] |
| **domain_status** | **Array&lt;String&gt;** |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::WhoisRecordV3.new(
  domain_name: null,
  query_time: null,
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
  domain_status: null
)
```

