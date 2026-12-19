---
title: "Update Address Map"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Address Map

Path: API Reference › Addressing › Address Maps

`PATCH /accounts/{account_id}/addressing/address_maps/{address_map_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/address_maps/{address_map_id}`

Modify properties of an address map owned by the account.

Accepted token permissions (at least one required): `Address Maps Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `address_map_id` (`ip-address-management-address-maps-update-address-map.path.address_map_id`; string, required) — Identifier of an Address Map.
  - maxLength: `32` · example: `"055817b111884e0227e1be16a0be6ee0"`
- `account_id` (`ip-address-management-address-maps-update-address-map.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`

## Request body

_Required._

- `default_sni` (`ip-address-management-address-maps-update-address-map.default_sni`; string, optional, nullable) — If you have legacy TLS clients which do not send the TLS server name indicator, then you can specify one default SNI on the map. If Cloudflare receives a TLS handshake from a client without an SNI, it will respond with the default SNI on those IPs. The default SNI can be any valid zone or subdomain owned by the account.
  - example: `"*.example.com"`
- `description` (`ip-address-management-address-maps-update-address-map.description`; string, optional, nullable) — An optional description field which may be used to describe the types of IPs or zones on the map.
  - example: `"My Ecommerce zones"`
- `enabled` (`ip-address-management-address-maps-update-address-map.enabled`; boolean, optional, nullable) — Whether the Address Map is enabled or not. Cloudflare's DNS will not respond with IP addresses on an Address Map until the map is enabled.
  - default: `false` · example: `true`

## Example request

```json
{
  "default_sni": "*.example.com",
  "description": "My Ecommerce zones",
  "enabled": true
}
```

## Code samples

### cf CLI

```cf
cf addressing address-maps edit <address-map-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/address_maps/$ADDRESS_MAP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"default_sni":"*.example.com","description":"My Ecommerce zones","enabled":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const addressMap = await client.addressing.addressMaps.edit('055817b111884e0227e1be16a0be6ee0', {
  account_id: '258def64c72dae45f3e4c8516e2111f2',
});

console.log(addressMap.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
address_map = client.addressing.address_maps.edit(
    address_map_id="055817b111884e0227e1be16a0be6ee0",
    account_id="258def64c72dae45f3e4c8516e2111f2",
)
print(address_map.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/addressing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  addressMap, err := client.Addressing.AddressMaps.Edit(
    context.TODO(),
    "055817b111884e0227e1be16a0be6ee0",
    addressing.AddressMapEditParams{
      AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", addressMap.ID)
}

```

### Terraform

```terraform
resource "cloudflare_address_map" "example_address_map" {
  account_id = "258def64c72dae45f3e4c8516e2111f2"
  description = "My Ecommerce zones"
  enabled = true
  ips = ["192.0.2.1"]
  memberships = [{
    identifier = "023e105f4ecef8ad9ca31a8372d0c353"
    kind = "zone"
  }]
}

# Import an existing cloudflare_address_map:
# terraform import cloudflare_address_map.example '<account_id>/<address_map_id>'
```

## Responses

### 200

Update Address Map response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "can_delete": true,
    "can_modify_ips": true,
    "created_at": "2014-01-01T05:20:00.12345Z",
    "default_sni": "*.example.com",
    "description": "My Ecommerce zones",
    "enabled": true,
    "id": "055817b111884e0227e1be16a0be6ee0",
    "modified_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`ip-address-management-address-maps-update-address-map.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-address-maps-update-address-map.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-address-maps-update-address-map.response.200.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-address-maps-update-address-map.response.200.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-address-maps-update-address-map.response.200.errors.source`; object, optional)
    - `pointer` (`ip-address-management-address-maps-update-address-map.response.200.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-address-maps-update-address-map.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-address-maps-update-address-map.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-address-maps-update-address-map.response.200.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-address-maps-update-address-map.response.200.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-address-maps-update-address-map.response.200.messages.source`; object, optional)
    - `pointer` (`ip-address-management-address-maps-update-address-map.response.200.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-address-maps-update-address-map.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`ip-address-management-address-maps-update-address-map.response.200.result`; object, optional)
  - `can_delete` (`ip-address-management-address-maps-update-address-map.response.200.result.can_delete`; boolean, optional) — If set to false, then the Address Map cannot be deleted via API. This is true for Cloudflare-managed maps.
    - example: `true`
  - `can_modify_ips` (`ip-address-management-address-maps-update-address-map.response.200.result.can_modify_ips`; boolean, optional) — If set to false, then the IPs on the Address Map cannot be modified via the API. This is true for Cloudflare-managed maps.
    - example: `true`
  - `created_at` (`ip-address-management-address-maps-update-address-map.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `default_sni` (`ip-address-management-address-maps-update-address-map.response.200.result.default_sni`; string, optional, nullable) — If you have legacy TLS clients which do not send the TLS server name indicator, then you can specify one default SNI on the map. If Cloudflare receives a TLS handshake from a client without an SNI, it will respond with the default SNI on those IPs. The default SNI can be any valid zone or subdomain owned by the account.
    - example: `"*.example.com"`
  - `description` (`ip-address-management-address-maps-update-address-map.response.200.result.description`; string, optional, nullable) — An optional description field which may be used to describe the types of IPs or zones on the map.
    - example: `"My Ecommerce zones"`
  - `enabled` (`ip-address-management-address-maps-update-address-map.response.200.result.enabled`; boolean, optional, nullable) — Whether the Address Map is enabled or not. Cloudflare's DNS will not respond with IP addresses on an Address Map until the map is enabled.
    - default: `false` · example: `true`
  - `id` (`ip-address-management-address-maps-update-address-map.response.200.result.id`; string, optional) — Identifier of an Address Map.
    - maxLength: `32` · example: `"055817b111884e0227e1be16a0be6ee0"`
  - `modified_at` (`ip-address-management-address-maps-update-address-map.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Update Address Map response failure

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`ip-address-management-address-maps-update-address-map.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-address-maps-update-address-map.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ip-address-management-address-maps-update-address-map.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ip-address-management-address-maps-update-address-map.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/address-maps/methods/edit/index.md
