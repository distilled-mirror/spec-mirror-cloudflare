---
title: "Create Address Map"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Address Map

Path: API Reference › Addressing › Address Maps

`POST /accounts/{account_id}/addressing/address_maps`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/address_maps`

Create a new address map under the account.

Accepted token permissions (at least one required): `Address Maps Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ip-address-management-address-maps-create-address-map.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`

## Request body

_Required._

- `description` (`ip-address-management-address-maps-create-address-map.description`; string, optional, nullable) — An optional description field which may be used to describe the types of IPs or zones on the map.
  - example: `"My Ecommerce zones"`
- `enabled` (`ip-address-management-address-maps-create-address-map.enabled`; boolean, optional, nullable) — Whether the Address Map is enabled or not. Cloudflare's DNS will not respond with IP addresses on an Address Map until the map is enabled.
  - default: `false` · example: `true`
- `ips` (`ip-address-management-address-maps-create-address-map.ips`; array of string, optional)
  - example: `["192.0.2.1"]`
- `memberships` (`ip-address-management-address-maps-create-address-map.memberships`; array of object, optional) — Zones and Accounts which will be assigned IPs on this Address Map. A zone membership will take priority over an account membership.
  - example: `[{"identifier":"023e105f4ecef8ad9ca31a8372d0c353","kind":"zone"}]`
  - `identifier` (`ip-address-management-address-maps-create-address-map.memberships.identifier`; string, optional) — The identifier for the membership (eg. a zone or account tag).
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `kind` (`ip-address-management-address-maps-create-address-map.memberships.kind`; string, optional) — The type of the membership.
    - one of `"zone"`, `"account"` · example: `"zone"`

## Example request

```json
{
  "description": "My Ecommerce zones",
  "enabled": true,
  "ips": [
    "192.0.2.1"
  ],
  "memberships": [
    {
      "identifier": "023e105f4ecef8ad9ca31a8372d0c353",
      "kind": "zone"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf addressing address-maps create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/address_maps \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"description":"My Ecommerce zones","enabled":true,"ips":["192.0.2.1"],"memberships":[{"identifier":"023e105f4ecef8ad9ca31a8372d0c353","kind":"zone"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const addressMap = await client.addressing.addressMaps.create({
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
address_map = client.addressing.address_maps.create(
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
  addressMap, err := client.Addressing.AddressMaps.New(context.TODO(), addressing.AddressMapNewParams{
    AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
  })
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

### 201

Create Address Map response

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
    "modified_at": "2014-01-01T05:20:00.12345Z",
    "ips": [
      {
        "created_at": "2014-01-01T05:20:00.12345Z",
        "ip": "192.0.2.1"
      }
    ],
    "memberships": [
      {
        "can_delete": true,
        "created_at": "2014-01-01T05:20:00.12345Z",
        "identifier": "023e105f4ecef8ad9ca31a8372d0c353",
        "kind": "zone"
      }
    ]
  }
}
```

- `errors` (`ip-address-management-address-maps-create-address-map.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-address-maps-create-address-map.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-address-maps-create-address-map.response.201.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-address-maps-create-address-map.response.201.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-address-maps-create-address-map.response.201.errors.source`; object, optional)
    - `pointer` (`ip-address-management-address-maps-create-address-map.response.201.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-address-maps-create-address-map.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-address-maps-create-address-map.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-address-maps-create-address-map.response.201.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-address-maps-create-address-map.response.201.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-address-maps-create-address-map.response.201.messages.source`; object, optional)
    - `pointer` (`ip-address-management-address-maps-create-address-map.response.201.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-address-maps-create-address-map.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`ip-address-management-address-maps-create-address-map.response.201.result`; object, optional)
  - `can_delete` (`ip-address-management-address-maps-create-address-map.response.201.result.can_delete`; boolean, optional) — If set to false, then the Address Map cannot be deleted via API. This is true for Cloudflare-managed maps.
    - example: `true`
  - `can_modify_ips` (`ip-address-management-address-maps-create-address-map.response.201.result.can_modify_ips`; boolean, optional) — If set to false, then the IPs on the Address Map cannot be modified via the API. This is true for Cloudflare-managed maps.
    - example: `true`
  - `created_at` (`ip-address-management-address-maps-create-address-map.response.201.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `default_sni` (`ip-address-management-address-maps-create-address-map.response.201.result.default_sni`; string, optional, nullable) — If you have legacy TLS clients which do not send the TLS server name indicator, then you can specify one default SNI on the map. If Cloudflare receives a TLS handshake from a client without an SNI, it will respond with the default SNI on those IPs. The default SNI can be any valid zone or subdomain owned by the account.
    - example: `"*.example.com"`
  - `description` (`ip-address-management-address-maps-create-address-map.response.201.result.description`; string, optional, nullable) — An optional description field which may be used to describe the types of IPs or zones on the map.
    - example: `"My Ecommerce zones"`
  - `enabled` (`ip-address-management-address-maps-create-address-map.response.201.result.enabled`; boolean, optional, nullable) — Whether the Address Map is enabled or not. Cloudflare's DNS will not respond with IP addresses on an Address Map until the map is enabled.
    - default: `false` · example: `true`
  - `id` (`ip-address-management-address-maps-create-address-map.response.201.result.id`; string, optional) — Identifier of an Address Map.
    - maxLength: `32` · example: `"055817b111884e0227e1be16a0be6ee0"`
  - `modified_at` (`ip-address-management-address-maps-create-address-map.response.201.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `ips` (`ip-address-management-address-maps-create-address-map.response.201.result.ips`; array of object, optional) — The set of IPs on the Address Map.
    - `created_at` (`ip-address-management-address-maps-create-address-map.response.201.result.ips.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `ip` (`ip-address-management-address-maps-create-address-map.response.201.result.ips.ip`; string, optional) — An IPv4 or IPv6 address.
      - example: `"192.0.2.1"`
  - `memberships` (`ip-address-management-address-maps-create-address-map.response.201.result.memberships`; array of object, optional) — Zones and Accounts which will be assigned IPs on this Address Map. A zone membership will take priority over an account membership.
    - `can_delete` (`ip-address-management-address-maps-create-address-map.response.201.result.memberships.can_delete`; boolean, optional) — Controls whether the membership can be deleted via the API or not.
      - example: `true`
    - `created_at` (`ip-address-management-address-maps-create-address-map.response.201.result.memberships.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `identifier` (`ip-address-management-address-maps-create-address-map.response.201.result.memberships.identifier`; string, optional) — The identifier for the membership (eg. a zone or account tag).
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `kind` (`ip-address-management-address-maps-create-address-map.response.201.result.memberships.kind`; string, optional) — The type of the membership.
      - one of `"zone"`, `"account"` · example: `"zone"`

### 4XX

Create Address Map response failure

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
  "success": false,
  "result": null
}
```

- `errors` (`ip-address-management-address-maps-create-address-map.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-address-maps-create-address-map.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`ip-address-management-address-maps-create-address-map.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`ip-address-management-address-maps-create-address-map.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/address-maps/methods/create/index.md
