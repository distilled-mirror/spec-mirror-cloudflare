---
title: "Create a new Site WAN"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new Site WAN

Path: API Reference › Magic Transit › Sites › WANs

`POST /accounts/{account_id}/magic/sites/{site_id}/wans`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/sites/{site_id}/wans`

Creates a new Site WAN.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-site-wans-create-wan.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `site_id` (`magic-site-wans-create-wan.path.site_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `physport` (`magic-site-wans-create-wan.physport`; integer, required)
  - example: `1`
- `health_check_rate` (`magic-site-wans-create-wan.health_check_rate`; string, optional) — Magic WAN health check rate for tunnels created on this link. The default value is `mid`.
  - one of `"low"`, `"mid"`, `"high"` · default: `"mid"` · example: `"low"`
- `load_balance_inner_flows` (`magic-site-wans-create-wan.load_balance_inner_flows`; boolean, optional)
  - default: `true`
- `name` (`magic-site-wans-create-wan.name`; string, optional)
- `priority` (`magic-site-wans-create-wan.priority`; integer, optional)
- `provisioned_download_kbps` (`magic-site-wans-create-wan.provisioned_download_kbps`; integer, optional) — Provisioned download rate of the WAN circuit in kilobits per second.
  - maximum: `1000000000` · minimum: `1` · example: `500`
- `provisioned_upload_kbps` (`magic-site-wans-create-wan.provisioned_upload_kbps`; integer, optional) — Provisioned upload rate of the WAN circuit in kilobits per second.
  - maximum: `1000000000` · minimum: `1` · example: `100`
- `static_addressing` (`magic-site-wans-create-wan.static_addressing`; object, optional) — Static addressing configuration for a WAN. Omit to use DHCP. Submit secondary_address when the site is in high availability mode.
  - `address` (`magic-site-wans-create-wan.static_addressing.address`; string, required) — A valid CIDR notation representing an IP range.
    - example: `"192.0.2.0/24"`
  - `gateway_address` (`magic-site-wans-create-wan.static_addressing.gateway_address`; string, required) — A valid IPv4 address.
    - example: `"192.0.2.1"`
  - `secondary_address` (`magic-site-wans-create-wan.static_addressing.secondary_address`; string, optional) — A valid CIDR notation representing an IP range.
    - example: `"192.0.2.0/24"`
  - `secondary_gateway_address` (`magic-site-wans-create-wan.static_addressing.secondary_gateway_address`; string, optional) — Gateway address for the secondary connector of a high availability site.
    - example: `"192.0.2.1"`
- `vlan_tag` (`magic-site-wans-create-wan.vlan_tag`; integer, optional) — VLAN ID. Use zero for untagged.
  - example: `42`

## Example request

```json
{
  "health_check_rate": "low",
  "load_balance_inner_flows": true,
  "name": "string",
  "physport": 1,
  "priority": 0,
  "provisioned_download_kbps": 500,
  "provisioned_upload_kbps": 100,
  "static_addressing": {
    "address": "192.0.2.0/24",
    "gateway_address": "192.0.2.1",
    "secondary_address": "192.0.2.0/24",
    "secondary_gateway_address": "192.0.2.1"
  },
  "vlan_tag": 42
}
```

## Code samples

### cf CLI

```cf
cf magic-transit sites wans create <site-id> \
    --physport <physport>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/sites/$SITE_ID/wans \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"physport":1}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const wan of client.magicTransit.sites.wans.create('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  physport: 1,
})) {
  console.log(wan.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.magic_transit.sites.wans.create(
    site_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    physport=1,
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/magic_transit"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.MagicTransit.Sites.WANs.New(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    magic_transit.SiteWANNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Physport: cloudflare.F(int64(1)),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
resource "cloudflare_magic_transit_site_wan" "example_magic_transit_site_wan" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  site_id = "023e105f4ecef8ad9ca31a8372d0c353"
  physport = 1
  health_check_rate = "low"
  load_balance_inner_flows = true
  name = "name"
  priority = 0
  provisioned_download_kbps = 500
  provisioned_upload_kbps = 100
  static_addressing = {
    address = "192.0.2.0/24"
    gateway_address = "192.0.2.1"
    secondary_address = "192.0.2.0/24"
    secondary_gateway_address = "192.0.2.1"
  }
  vlan_tag = 42
}

# Import an existing cloudflare_magic_transit_site_wan:
# terraform import cloudflare_magic_transit_site_wan.example '<account_id>/<site_id>/<wan_id>'
```

## Responses

### 200

Create Site WAN response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "health_check_rate": "low",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "load_balance_inner_flows": true,
      "name": "string",
      "physport": 1,
      "priority": 0,
      "provisioned_download_kbps": 500,
      "provisioned_upload_kbps": 100,
      "site_id": "023e105f4ecef8ad9ca31a8372d0c353",
      "static_addressing": {
        "address": "192.0.2.0/24",
        "gateway_address": "192.0.2.1",
        "secondary_address": "192.0.2.0/24",
        "secondary_gateway_address": "192.0.2.1"
      },
      "vlan_tag": 42
    }
  ],
  "success": true
}
```

- `errors` (`magic-site-wans-create-wan.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-site-wans-create-wan.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-site-wans-create-wan.response.200.errors.message`; string, required)
- `messages` (`magic-site-wans-create-wan.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-site-wans-create-wan.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-site-wans-create-wan.response.200.messages.message`; string, required)
- `result` (`magic-site-wans-create-wan.response.200.result`; array of object, required)
  - `health_check_rate` (`magic-site-wans-create-wan.response.200.result.health_check_rate`; string, optional) — Magic WAN health check rate for tunnels created on this link. The default value is `mid`.
    - one of `"low"`, `"mid"`, `"high"` · default: `"mid"` · example: `"low"`
  - `id` (`magic-site-wans-create-wan.response.200.result.id`; string, optional) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `load_balance_inner_flows` (`magic-site-wans-create-wan.response.200.result.load_balance_inner_flows`; boolean, optional)
  - `name` (`magic-site-wans-create-wan.response.200.result.name`; string, optional)
  - `physport` (`magic-site-wans-create-wan.response.200.result.physport`; integer, optional)
    - example: `1`
  - `priority` (`magic-site-wans-create-wan.response.200.result.priority`; integer, optional) — Priority of WAN for traffic loadbalancing.
  - `provisioned_download_kbps` (`magic-site-wans-create-wan.response.200.result.provisioned_download_kbps`; integer, optional) — Provisioned download rate of the WAN circuit in kilobits per second.
    - maximum: `1000000000` · minimum: `1` · example: `500`
  - `provisioned_upload_kbps` (`magic-site-wans-create-wan.response.200.result.provisioned_upload_kbps`; integer, optional) — Provisioned upload rate of the WAN circuit in kilobits per second.
    - maximum: `1000000000` · minimum: `1` · example: `100`
  - `site_id` (`magic-site-wans-create-wan.response.200.result.site_id`; string, optional) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `static_addressing` (`magic-site-wans-create-wan.response.200.result.static_addressing`; object, optional) — (optional) if omitted, use DHCP. Submit secondary_address when site is in high availability mode.
    - `address` (`magic-site-wans-create-wan.response.200.result.static_addressing.address`; string, required) — A valid CIDR notation representing an IP range.
      - example: `"192.0.2.0/24"`
    - `gateway_address` (`magic-site-wans-create-wan.response.200.result.static_addressing.gateway_address`; string, required) — A valid IPv4 address.
      - example: `"192.0.2.1"`
    - `secondary_address` (`magic-site-wans-create-wan.response.200.result.static_addressing.secondary_address`; string, optional) — A valid CIDR notation representing an IP range.
      - example: `"192.0.2.0/24"`
    - `secondary_gateway_address` (`magic-site-wans-create-wan.response.200.result.static_addressing.secondary_gateway_address`; string, optional) — Gateway address for the secondary connector of a high availability site.
      - example: `"192.0.2.1"`
  - `vlan_tag` (`magic-site-wans-create-wan.response.200.result.vlan_tag`; integer, optional) — VLAN ID. Use zero for untagged.
    - example: `42`
- `success` (`magic-site-wans-create-wan.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create Site WAN response failure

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

- `errors` (`magic-site-wans-create-wan.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-site-wans-create-wan.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-site-wans-create-wan.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-site-wans-create-wan.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/sites/wans/methods/create/index.md
