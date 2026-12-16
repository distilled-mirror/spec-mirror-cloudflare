---
title: "Get tunnel route by IP"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get tunnel route by IP

Path: API Reference › Network › Routes

`GET /accounts/{account_id}/teamnet/routes/ip/{ip}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/teamnet/routes/ip/{ip}`

Fetches routes that contain the given IP address.

Accepted token permissions (at least one required): `Cloudflare One Networks Write`, `Cloudflare One Networks Read`, `Cloudflare Tunnel Write`, `Cloudflare Tunnel Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `ip` (`tunnel-route-get-tunnel-route-by-ip.path.ip`; string, required)
  - example: `"10.1.0.137"`
- `account_id` (`tunnel-route-get-tunnel-route-by-ip.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `virtual_network_id` (`tunnel-route-get-tunnel-route-by-ip.query.virtual_network_id`; string, optional) — UUID of the virtual network.
  - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
- `default_virtual_network_fallback` (`tunnel-route-get-tunnel-route-by-ip.query.default_virtual_network_fallback`; boolean, optional) — When the virtual_network_id parameter is not provided the request filter will default search routes that are in the default virtual network for the account. If this parameter is set to false, the search will include routes that do not have a virtual network.
  - default: `true`

## Code samples

### cf CLI

```cf
cf network routes resolve <ip>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/teamnet/routes/ip/$IP \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const teamnet = await client.zeroTrust.networks.routes.ips.get('10.1.0.137', {
  account_id: '699d98642c564d2e855e9661899b7252',
});

console.log(teamnet.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
teamnet = client.zero_trust.networks.routes.ips.get(
    ip="10.1.0.137",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(teamnet.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  teamnet, err := client.ZeroTrust.Networks.Routes.IPs.Get(
    context.TODO(),
    "10.1.0.137",
    zero_trust.NetworkRouteIPGetParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", teamnet.ID)
}

```

## Responses

### 200

Get tunnel route by IP response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "comment": "Example comment for this route.",
    "created_at": "2021-01-25T18:22:34.317854Z",
    "deleted_at": "2009-11-10T23:00:00.000000Z",
    "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    "network": "172.16.0.0/16",
    "tun_type": "cfd_tunnel",
    "tunnel_id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    "tunnel_name": "blog",
    "virtual_network_id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    "virtual_network_name": "us-east-1-vpc"
  },
  "success": true
}
```

- `errors` (`tunnel-route-get-tunnel-route-by-ip.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`tunnel-route-get-tunnel-route-by-ip.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`tunnel-route-get-tunnel-route-by-ip.response.200.errors.message`; string, required)
  - `context` (`tunnel-route-get-tunnel-route-by-ip.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`tunnel-route-get-tunnel-route-by-ip.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`tunnel-route-get-tunnel-route-by-ip.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`tunnel-route-get-tunnel-route-by-ip.response.200.messages.message`; string, required)
  - `context` (`tunnel-route-get-tunnel-route-by-ip.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`tunnel-route-get-tunnel-route-by-ip.response.200.result`; object, required)
  - `comment` (`tunnel-route-get-tunnel-route-by-ip.response.200.result.comment`; string, optional) — Optional remark describing the route.
    - maxLength: `100` · default: `""` · example: `"Example comment for this route."`
  - `created_at` (`tunnel-route-get-tunnel-route-by-ip.response.200.result.created_at`; string, optional) — Timestamp of when the resource was created.
    - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
  - `deleted_at` (`tunnel-route-get-tunnel-route-by-ip.response.200.result.deleted_at`; string, optional) — Timestamp of when the resource was deleted. If `null`, the resource has not been deleted.
    - format: `date-time` · example: `"2009-11-10T23:00:00.000000Z"`
  - `id` (`tunnel-route-get-tunnel-route-by-ip.response.200.result.id`; string, optional) — UUID of the route.
    - maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `network` (`tunnel-route-get-tunnel-route-by-ip.response.200.result.network`; string, optional) — The private IPv4 or IPv6 range connected by the route, in CIDR notation.
    - example: `"172.16.0.0/16"`
  - `tun_type` (`tunnel-route-get-tunnel-route-by-ip.response.200.result.tun_type`; string, optional) — The type of tunnel.
    - one of `"cfd_tunnel"`, `"warp_connector"`, `"warp"`, `"magic"`, `"ip_sec"`, `"gre"`, `"cni"` · example: `"cfd_tunnel"`
  - `tunnel_id` (`tunnel-route-get-tunnel-route-by-ip.response.200.result.tunnel_id`; string, optional) — UUID of the tunnel.
    - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `tunnel_name` (`tunnel-route-get-tunnel-route-by-ip.response.200.result.tunnel_name`; string, optional) — A user-friendly name for a tunnel.
    - example: `"blog"`
  - `virtual_network_id` (`tunnel-route-get-tunnel-route-by-ip.response.200.result.virtual_network_id`; string, optional) — UUID of the virtual network.
    - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `virtual_network_name` (`tunnel-route-get-tunnel-route-by-ip.response.200.result.virtual_network_name`; string, optional) — A user-friendly name for the virtual network.
    - maxLength: `256` · example: `"us-east-1-vpc"`
- `success` (`tunnel-route-get-tunnel-route-by-ip.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Get tunnel route by IP response failure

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

- `errors` (`tunnel-route-get-tunnel-route-by-ip.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tunnel-route-get-tunnel-route-by-ip.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tunnel-route-get-tunnel-route-by-ip.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tunnel-route-get-tunnel-route-by-ip.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/network/routes/methods/resolve/index.md
