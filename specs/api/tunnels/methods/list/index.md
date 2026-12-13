---
title: "List Cloudflare Tunnels"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Cloudflare Tunnels

Path: API Reference › Tunnels

`GET /accounts/{account_id}/cfd_tunnel`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cfd_tunnel`

Lists and filters Cloudflare Tunnels in an account.

Accepted token permissions (at least one required): `Connectivity Directory Read`, `Connectivity Directory Bind`, `Connectivity Directory Admin`, `Cloudflare One Connectors Write`, `Cloudflare One Connectors Read`, `Cloudflare One Connector: cloudflared Write`, `Cloudflare One Connector: cloudflared Read`, `Cloudflare Tunnel Write`, `Cloudflare Tunnel Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`cloudflare-tunnel-list-cloudflare-tunnels.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `name` (`cloudflare-tunnel-list-cloudflare-tunnels.query.name`; string, optional) — A user-friendly name for a tunnel.
  - example: `"blog"`
- `is_deleted` (`cloudflare-tunnel-list-cloudflare-tunnels.query.is_deleted`; boolean, optional) — If `true`, only include deleted tunnels. If `false`, exclude deleted tunnels. If empty, all tunnels will be included.
  - example: `true`
- `existed_at` (`cloudflare-tunnel-list-cloudflare-tunnels.query.existed_at`; string, optional) — If provided, include only resources that were created (and not deleted) before this time. URL encoded.
  - format: `url-encoded-date-time` · example: `"2019-10-12T07%3A20%3A50.52Z"`
- `uuid` (`cloudflare-tunnel-list-cloudflare-tunnels.query.uuid`; string, optional) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
- `was_active_at` (`cloudflare-tunnel-list-cloudflare-tunnels.query.was_active_at`; string, optional)
  - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
- `was_inactive_at` (`cloudflare-tunnel-list-cloudflare-tunnels.query.was_inactive_at`; string, optional)
  - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
- `include_prefix` (`cloudflare-tunnel-list-cloudflare-tunnels.query.include_prefix`; string, optional)
  - example: `"vpc1-"`
- `exclude_prefix` (`cloudflare-tunnel-list-cloudflare-tunnels.query.exclude_prefix`; string, optional)
  - example: `"vpc1-"`
- `status` (`cloudflare-tunnel-list-cloudflare-tunnels.query.status`; string, optional) — The status of the tunnel. Valid values are `inactive` (tunnel has never been run), `degraded` (tunnel is active and able to serve traffic but in an unhealthy state), `healthy` (tunnel is active and able to serve traffic), or `down` (tunnel can not serve traffic as it has no connections to the Cloudflare Edge).
  - one of `"inactive"`, `"degraded"`, `"healthy"`, `"down"` · example: `"healthy"`
- `per_page` (`cloudflare-tunnel-list-cloudflare-tunnels.query.per_page`; number, optional) — Number of results to display.
  - maximum: `1000` · minimum: `1`
- `page` (`cloudflare-tunnel-list-cloudflare-tunnels.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`

## Code samples

### cf CLI

```cf
cf tunnels list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cfd_tunnel \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const cloudflareTunnel of client.zeroTrust.tunnels.cloudflared.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(cloudflareTunnel.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.tunnels.cloudflared.list(
    account_id="699d98642c564d2e855e9661899b7252",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Tunnels.Cloudflared.List(context.TODO(), zero_trust.TunnelCloudflaredListParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_tunnel_cloudflared" "example_zero_trust_tunnel_cloudflared" {
  account_id = "699d98642c564d2e855e9661899b7252"
  tunnel_id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
}

data "cloudflare_zero_trust_tunnel_cloudflareds" "example_zero_trust_tunnel_cloudflareds" {
  account_id = "699d98642c564d2e855e9661899b7252"
  exclude_prefix = "vpc1-"
  existed_at = "2019-10-12T07%3A20%3A50.52Z"
  include_prefix = "vpc1-"
  is_deleted = true
  name = "blog"
  status = "healthy"
  uuid = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
  was_active_at = "2009-11-10T23:00:00Z"
  was_inactive_at = "2009-11-10T23:00:00Z"
}
```

## Responses

### 200

List Cloudflare Tunnels response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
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
      "deleted_at": "2009-11-10T23:00:00Z",
      "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
      "metadata": {},
      "name": "blog",
      "remote_config": true,
      "status": "healthy",
      "tun_type": "cfd_tunnel"
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.errors.message`; string, required)
  - `context` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.messages.message`; string, required)
  - `context` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result`; array of object, required)
  - `account_tag` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.account_tag`; string, optional) — Cloudflare account ID
    - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
  - `config_src` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.config_src`; string, optional) — Indicates if this is a locally or remotely configured tunnel. If `local`, manage the tunnel using a YAML file on the origin machine. If `cloudflare`, manage the tunnel on the Zero Trust dashboard.
    - one of `"local"`, `"cloudflare"` · default: `"local"` · example: `"cloudflare"`
  - `connections` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.connections`; array of object, optional, deprecated) — The Cloudflare Tunnel connections between your origin and Cloudflare's edge.
    - `client_id` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.connections.client_id`; string, optional) — UUID of the Cloudflare Tunnel connector.
      - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
    - `client_version` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.connections.client_version`; string, optional) — The cloudflared version used to establish this connection.
      - example: `"2022.7.1"`
    - `colo_name` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.connections.colo_name`; string, optional) — The Cloudflare data center used for this connection.
      - example: `"DFW"`
    - `id` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.connections.id`; string, optional) — UUID of the Cloudflare Tunnel connection.
      - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
    - `is_pending_reconnect` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.connections.is_pending_reconnect`; boolean, optional, deprecated) — Cloudflare continues to track connections for several minutes after they disconnect. This is an optimization to improve latency and reliability of reconnecting. If `true`, the connection has disconnected but is still being tracked. If `false`, the connection is actively serving traffic.
      - example: `false`
    - `opened_at` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.connections.opened_at`; string, optional) — Timestamp of when the connection was established.
      - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
    - `origin_ip` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.connections.origin_ip`; string, optional) — The public IP address of the host running cloudflared.
      - example: `"10.1.0.137"`
    - `uuid` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.connections.uuid`; string, optional) — UUID of the Cloudflare Tunnel connection.
      - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
  - `conns_active_at` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.conns_active_at`; string, optional) — Timestamp of when the tunnel established at least one connection to Cloudflare's edge. If `null`, the tunnel is inactive.
    - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
  - `conns_inactive_at` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.conns_inactive_at`; string, optional) — Timestamp of when the tunnel became inactive (no connections to Cloudflare's edge). If `null`, the tunnel is active.
    - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
  - `created_at` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.created_at`; string, optional) — Timestamp of when the resource was created.
    - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
  - `deleted_at` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.deleted_at`; string, optional) — Timestamp of when the resource was deleted. If `null`, the resource has not been deleted.
    - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
  - `id` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.id`; string, optional) — UUID of the tunnel.
    - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `metadata` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.metadata`; object, optional) — Metadata associated with the tunnel.
    - example: `{}`
  - `name` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.name`; string, optional) — A user-friendly name for a tunnel.
    - example: `"blog"`
  - `remote_config` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.remote_config`; boolean, optional, deprecated) — If `true`, the tunnel can be configured remotely from the Zero Trust dashboard. If `false`, the tunnel must be configured locally on the origin machine.
    - example: `true`
  - `status` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.status`; string, optional) — The status of the tunnel. Valid values are `inactive` (tunnel has never been run), `degraded` (tunnel is active and able to serve traffic but in an unhealthy state), `healthy` (tunnel is active and able to serve traffic), or `down` (tunnel can not serve traffic as it has no connections to the Cloudflare Edge).
    - one of `"inactive"`, `"degraded"`, `"healthy"`, `"down"` · example: `"healthy"`
  - `tun_type` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result.tun_type`; string, optional) — The type of tunnel.
    - one of `"cfd_tunnel"`, `"warp_connector"`, `"warp"`, `"magic"`, `"ip_sec"`, `"gre"`, `"cni"` · example: `"cfd_tunnel"`
- `success` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result_info`; object, optional)
  - `count` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`cloudflare-tunnel-list-cloudflare-tunnels.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

### 4XX

List Cloudflare Tunnels response failure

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`cloudflare-tunnel-list-cloudflare-tunnels.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-tunnel-list-cloudflare-tunnels.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-tunnel-list-cloudflare-tunnels.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-list-cloudflare-tunnels.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `result_info` (`cloudflare-tunnel-list-cloudflare-tunnels.response.4XX.result_info`; object, optional)
  - `count` (`cloudflare-tunnel-list-cloudflare-tunnels.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`cloudflare-tunnel-list-cloudflare-tunnels.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`cloudflare-tunnel-list-cloudflare-tunnels.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`cloudflare-tunnel-list-cloudflare-tunnels.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`


Source: https://docs.cf-api-docs.workers.dev/api/tunnels/methods/list/index.md
