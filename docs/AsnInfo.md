# WhoisFreaks::AsnInfo

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **as_number** | **String** |  | [optional] |
| **organization** | **String** |  | [optional] |
| **country** | **String** |  | [optional] |
| **type** | **String** |  | [optional] |
| **domain** | **String** |  | [optional] |
| **date_allocated** | **String** |  | [optional] |
| **asn_name** | **String** |  | [optional] |
| **allocation_status** | **String** |  | [optional] |
| **num_of_ipv4_routes** | **String** |  | [optional] |
| **num_of_ipv6_routes** | **String** |  | [optional] |
| **rir** | **String** |  | [optional] |
| **routes** | **Array&lt;String&gt;** |  | [optional] |
| **downstreams** | [**Array&lt;AsnPeer&gt;**](AsnPeer.md) |  | [optional] |
| **upstreams** | [**Array&lt;AsnPeer&gt;**](AsnPeer.md) |  | [optional] |
| **peers** | [**Array&lt;AsnPeer&gt;**](AsnPeer.md) |  | [optional] |
| **whois_response** | **String** |  | [optional] |

## Example

```ruby
require 'whoisfreaks'

instance = WhoisFreaks::AsnInfo.new(
  as_number: null,
  organization: null,
  country: null,
  type: null,
  domain: null,
  date_allocated: null,
  asn_name: null,
  allocation_status: null,
  num_of_ipv4_routes: null,
  num_of_ipv6_routes: null,
  rir: null,
  routes: null,
  downstreams: null,
  upstreams: null,
  peers: null,
  whois_response: null
)
```

