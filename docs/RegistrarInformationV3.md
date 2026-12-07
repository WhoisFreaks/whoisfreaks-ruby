# WhoisFreaks::RegistrarInformationV3

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  | [optional] |
| **id_type** | **String** |  | [optional] |
| **iana_id** | **String** |  | [optional] |
| **registry_id** | **String** |  | [optional] |
| **handle** | **String** |  | [optional] |
| **status** | **String** |  | [optional] |
| **registrar_name** | **String** |  | [optional] |
| **normalized_name** | **String** |  | [optional] |
| **whois_server** | **String** |  | [optional] |
| **rdap_server** | **String** |  | [optional] |
| **website_url** | **String** |  | [optional] |
| **email_address** | **String** |  | [optional] |
| **phone_number** | **String** |  | [optional] |
| **authoritative_registry_name** | **String** |  | [optional] |
| **organization_number** | **String** |  | [optional] |
| **is_sponsor** | **Boolean** |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::RegistrarInformationV3.new(
  id: null,
  id_type: null,
  iana_id: null,
  registry_id: null,
  handle: null,
  status: null,
  registrar_name: null,
  normalized_name: null,
  whois_server: null,
  rdap_server: null,
  website_url: null,
  email_address: null,
  phone_number: null,
  authoritative_registry_name: null,
  organization_number: null,
  is_sponsor: null
)
```

