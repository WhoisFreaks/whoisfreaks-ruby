# WhoisFreaks::GeolocationResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **ip** | **String** |  | [optional] |
| **location** | [**IpLocation**](IpLocation.md) |  | [optional] |
| **country_metadata** | [**CountryMetadata**](CountryMetadata.md) |  | [optional] |
| **network** | [**GeoNetwork**](GeoNetwork.md) |  | [optional] |
| **currency** | [**Currency**](Currency.md) |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::GeolocationResponse.new(
  ip: null,
  location: null,
  country_metadata: null,
  network: null,
  currency: null
)
```

