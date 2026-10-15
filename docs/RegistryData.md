# WhoisFreaks::RegistryData

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **domain_name** | **String** |  | [optional] |
| **query_time** | **String** |  | [optional] |
| **whois_server** | **String** |  | [optional] |
| **domain_registered** | **String** |  | [optional] |
| **create_date** | **String** |  | [optional] |
| **update_date** | **String** |  | [optional] |
| **expiry_date** | **String** |  | [optional] |
| **domain_registrar** | [**RegistrarInformation**](RegistrarInformation.md) |  | [optional] |
| **name_servers** | **Array&lt;String&gt;** |  | [optional] |
| **domain_status** | **Array&lt;String&gt;** |  | [optional] |
| **whois_raw_registery** | **String** | Raw registry WHOIS text (field name spelled as the API returns it) | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::RegistryData.new(
  domain_name: null,
  query_time: null,
  whois_server: null,
  domain_registered: null,
  create_date: null,
  update_date: null,
  expiry_date: null,
  domain_registrar: null,
  name_servers: null,
  domain_status: null,
  whois_raw_registery: null
)
```

