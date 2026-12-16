---
title: "Create a Cloudflare Tunnel"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a Cloudflare Tunnel

Path: API Reference › Tunnels

`POST /accounts/{account_id}/cfd_tunnel`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cfd_tunnel`

Creates a remotely or locally managed Cloudflare Tunnel in an account. After creation, retrieve its token and run cloudflared to establish the connector connection.

Accepted token permissions (at least one required): `Cloudflare One Connectors Write`, `Cloudflare One Connector: cloudflared Write`, `Cloudflare Tunnel Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`cloudflare-tunnel-create-a-cloudflare-tunnel.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `name` (`cloudflare-tunnel-create-a-cloudflare-tunnel.name`; string, required) — A user-friendly name for a tunnel.
  - example: `"blog"`
- `config_src` (`cloudflare-tunnel-create-a-cloudflare-tunnel.config_src`; string, optional) — Indicates if this is a locally or remotely configured tunnel. If `local`, manage the tunnel using a YAML file on the origin machine. If `cloudflare`, manage the tunnel on the Zero Trust dashboard.
  - one of `"local"`, `"cloudflare"` · default: `"local"` · example: `"cloudflare"`
- `tunnel_secret` (`cloudflare-tunnel-create-a-cloudflare-tunnel.tunnel_secret`; string, optional) — Sets the password required to run a locally-managed tunnel. Must be at least 32 bytes and encoded as a base64 string.
  - example: `"AQIDBAUGBwgBAgMEBQYHCAECAwQFBgcIAQIDBAUGBwg="`

## Example request

```json
{
  "config_src": "cloudflare",
  "name": "blog",
  "tunnel_secret": "AQIDBAUGBwgBAgMEBQYHCAECAwQFBgcIAQIDBAUGBwg="
}
```

## Code samples

### cf CLI

```cf
cf tunnels create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cfd_tunnel \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"blog"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const cloudflareTunnel = await client.zeroTrust.tunnels.cloudflared.create({
  account_id: '699d98642c564d2e855e9661899b7252',
  name: 'blog',
});

console.log(cloudflareTunnel.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
cloudflare_tunnel = client.zero_trust.tunnels.cloudflared.create(
    account_id="699d98642c564d2e855e9661899b7252",
    name="blog",
)
print(cloudflare_tunnel.id)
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
  cloudflareTunnel, err := client.ZeroTrust.Tunnels.Cloudflared.New(context.TODO(), zero_trust.TunnelCloudflaredNewParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    Name: cloudflare.F("blog"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", cloudflareTunnel.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_tunnel_cloudflared" "example_zero_trust_tunnel_cloudflared" {
  account_id = "699d98642c564d2e855e9661899b7252"
  name = "blog"
  config_src = "cloudflare"
  tunnel_secret = "AQIDBAUGBwgBAgMEBQYHCAECAwQFBgcIAQIDBAUGBwg="
}

# Import an existing cloudflare_zero_trust_tunnel_cloudflared:
# terraform import cloudflare_zero_trust_tunnel_cloudflared.example '<account_id>/<tunnel_id>'
```

## Responses

### 200

Create a Cloudflare Tunnel response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "account_tag": "699d98642c564d2e855e9661899b7252",
    "config_src": "cloudflare",
    "connections": [
      {
        "client_id": "1bedc50d-42b3-473c-b108-ff3d10c0d925",
        "client_version": "2022.7.1",
        "colo_name": "DFW",
        "id": "1bedc50d-42b3-473c-b108-ff3d10c0d925",
        "is_pending_reconnect": false,
        "opened_at": "2021-01-25T18:22:34.317854Z",
        "origin_ip": "10.1.0.137",
        "uuid": "1bedc50d-42b3-473c-b108-ff3d10c0d925"
      }
    ],
    "conns_active_at": "2009-11-10T23:00:00Z",
    "conns_inactive_at": "2009-11-10T23:00:00Z",
    "created_at": "2021-01-25T18:22:34.317854Z",
    "deleted_at": "2009-11-10T23:00:00.000000Z",
    "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    "metadata": {},
    "name": "blog",
    "remote_config": true,
    "status": "healthy",
    "tun_type": "cfd_tunnel"
  },
  "success": true
}
```

- `errors` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.errors.message`; string, required)
  - `context` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.messages.message`; string, required)
  - `context` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result`; object, required) — A Cloudflare Tunnel that connects your origin to Cloudflare's edge.
  - `account_tag` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.account_tag`; string, optional) — Cloudflare account ID
    - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
  - `config_src` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.config_src`; string, optional) — Indicates if this is a locally or remotely configured tunnel. If `local`, manage the tunnel using a YAML file on the origin machine. If `cloudflare`, manage the tunnel on the Zero Trust dashboard.
    - one of `"local"`, `"cloudflare"` · default: `"local"` · example: `"cloudflare"`
  - `connections` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.connections`; array of object, optional, deprecated) — The Cloudflare Tunnel connections between your origin and Cloudflare's edge.
    - `client_id` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.connections.client_id`; string, optional) — UUID of the Cloudflare Tunnel connector.
      - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
    - `client_version` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.connections.client_version`; string, optional) — The cloudflared version used to establish this connection.
      - example: `"2022.7.1"`
    - `colo_name` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.connections.colo_name`; string, optional) — The Cloudflare data center used for this connection.
      - example: `"DFW"`
    - `id` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.connections.id`; string, optional) — UUID of the Cloudflare Tunnel connection.
      - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
    - `is_pending_reconnect` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.connections.is_pending_reconnect`; boolean, optional, deprecated) — Cloudflare continues to track connections for several minutes after they disconnect. This is an optimization to improve latency and reliability of reconnecting. If `true`, the connection has disconnected but is still being tracked. If `false`, the connection is actively serving traffic.
      - example: `false`
    - `opened_at` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.connections.opened_at`; string, optional) — Timestamp of when the connection was established.
      - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
    - `origin_ip` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.connections.origin_ip`; string, optional) — The public IP address of the host running cloudflared.
      - example: `"10.1.0.137"`
    - `uuid` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.connections.uuid`; string, optional) — UUID of the Cloudflare Tunnel connection.
      - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
  - `conns_active_at` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.conns_active_at`; string, optional) — Timestamp of when the tunnel established at least one connection to Cloudflare's edge. If `null`, the tunnel is inactive.
    - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
  - `conns_inactive_at` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.conns_inactive_at`; string, optional) — Timestamp of when the tunnel became inactive (no connections to Cloudflare's edge). If `null`, the tunnel is active.
    - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
  - `created_at` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.created_at`; string, optional) — Timestamp of when the resource was created.
    - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
  - `deleted_at` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.deleted_at`; string, optional) — Timestamp of when the resource was deleted. If `null`, the resource has not been deleted.
    - format: `date-time` · example: `"2009-11-10T23:00:00.000000Z"`
  - `id` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.id`; string, optional) — UUID of the tunnel.
    - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `metadata` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.metadata`; object, optional) — Metadata associated with the tunnel.
    - example: `{}`
  - `name` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.name`; string, optional) — A user-friendly name for a tunnel.
    - example: `"blog"`
  - `remote_config` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.remote_config`; boolean, optional, deprecated) — If `true`, the tunnel can be configured remotely from the Zero Trust dashboard. If `false`, the tunnel must be configured locally on the origin machine.
    - example: `true`
  - `status` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.status`; string, optional) — The status of the tunnel. Valid values are `inactive` (tunnel has never been run), `degraded` (tunnel is active and able to serve traffic but in an unhealthy state), `healthy` (tunnel is active and able to serve traffic), or `down` (tunnel can not serve traffic as it has no connections to the Cloudflare Edge).
    - one of `"inactive"`, `"degraded"`, `"healthy"`, `"down"` · example: `"healthy"`
  - `tun_type` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.result.tun_type`; string, optional) — The type of tunnel.
    - one of `"cfd_tunnel"`, `"warp_connector"`, `"warp"`, `"magic"`, `"ip_sec"`, `"gre"`, `"cni"` · example: `"cfd_tunnel"`
- `success` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create a Cloudflare Tunnel response failure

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

- `errors` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-create-a-cloudflare-tunnel.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/tunnels/methods/create/index.md
