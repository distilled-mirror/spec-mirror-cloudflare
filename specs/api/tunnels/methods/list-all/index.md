---
title: "List All Tunnels"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List All Tunnels

Path: API Reference › Tunnels

`GET /accounts/{account_id}/tunnels`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/tunnels`

Lists and filters all types of Tunnels in an account.

Accepted token permissions (at least one required): `Connectivity Directory Read`, `Connectivity Directory Bind`, `Connectivity Directory Admin`, `Cloudflare One Connectors Write`, `Cloudflare One Connectors Read`, `Cloudflare One Connector: cloudflared Write`, `Cloudflare One Connector: cloudflared Read`, `Cloudflare Tunnel Write`, `Cloudflare Tunnel Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`cloudflare-tunnel-list-all-tunnels.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `name` (`cloudflare-tunnel-list-all-tunnels.query.name`; string, optional) — A user-friendly name for the tunnel.
  - example: `"blog"`
- `is_deleted` (`cloudflare-tunnel-list-all-tunnels.query.is_deleted`; boolean, optional) — If `true`, only include deleted tunnels. If `false`, exclude deleted tunnels. If empty, all tunnels will be included.
  - example: `true`
- `existed_at` (`cloudflare-tunnel-list-all-tunnels.query.existed_at`; string, optional) — If provided, include only resources that were created (and not deleted) before this time. URL encoded.
  - format: `url-encoded-date-time` · example: `"2019-10-12T07%3A20%3A50.52Z"`
- `uuid` (`cloudflare-tunnel-list-all-tunnels.query.uuid`; string, optional) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
- `was_active_at` (`cloudflare-tunnel-list-all-tunnels.query.was_active_at`; string, optional)
  - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
- `was_inactive_at` (`cloudflare-tunnel-list-all-tunnels.query.was_inactive_at`; string, optional)
  - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
- `include_prefix` (`cloudflare-tunnel-list-all-tunnels.query.include_prefix`; string, optional)
  - example: `"vpc1-"`
- `exclude_prefix` (`cloudflare-tunnel-list-all-tunnels.query.exclude_prefix`; string, optional)
  - example: `"vpc1-"`
- `tun_types` (`cloudflare-tunnel-list-all-tunnels.query.tun_types`; array of string, optional) — The types of tunnels to filter by, separated by commas.
  - example: `"cfd_tunnel,warp_connector"`
- `status` (`cloudflare-tunnel-list-all-tunnels.query.status`; string, optional) — The status of the tunnel. Valid values are `inactive` (tunnel has never been run), `degraded` (tunnel is active and able to serve traffic but in an unhealthy state), `healthy` (tunnel is active and able to serve traffic), or `down` (tunnel can not serve traffic as it has no connections to the Cloudflare Edge).
  - one of `"inactive"`, `"degraded"`, `"healthy"`, `"down"` · example: `"healthy"`
- `per_page` (`cloudflare-tunnel-list-all-tunnels.query.per_page`; number, optional) — Number of results to display.
  - maximum: `1000` · minimum: `1`
- `page` (`cloudflare-tunnel-list-all-tunnels.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`

## Code samples

### cf CLI

```cf
cf tunnels list-all
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/tunnels \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const tunnelListResponse of client.zeroTrust.tunnels.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(tunnelListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.tunnels.list(
    account_id="699d98642c564d2e855e9661899b7252",
)
page = page.result[0]
print(page)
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
  page, err := client.ZeroTrust.Tunnels.List(context.TODO(), zero_trust.TunnelListParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List Tunnels response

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

- `errors` (`cloudflare-tunnel-list-all-tunnels.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-list-all-tunnels.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-list-all-tunnels.response.200.errors.message`; string, required)
  - `context` (`cloudflare-tunnel-list-all-tunnels.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`cloudflare-tunnel-list-all-tunnels.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-list-all-tunnels.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-list-all-tunnels.response.200.messages.message`; string, required)
  - `context` (`cloudflare-tunnel-list-all-tunnels.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`cloudflare-tunnel-list-all-tunnels.response.200.result`; array\<any of\>, required)
  - every option has:
    - `account_tag` (`<option>.account_tag`; string, optional) — Cloudflare account ID
      - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
    - `connections` (`<option>.connections`; array of object, optional, deprecated) — The Cloudflare Tunnel connections between your origin and Cloudflare's edge.
      - `client_id` (`<option>.connections.client_id`; string, optional) — UUID of the Cloudflare Tunnel connector.
        - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
      - `client_version` (`<option>.connections.client_version`; string, optional) — The cloudflared version used to establish this connection.
        - example: `"2022.7.1"`
      - `colo_name` (`<option>.connections.colo_name`; string, optional) — The Cloudflare data center used for this connection.
        - example: `"DFW"`
      - `id` (`<option>.connections.id`; string, optional) — UUID of the Cloudflare Tunnel connection.
        - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
      - `is_pending_reconnect` (`<option>.connections.is_pending_reconnect`; boolean, optional, deprecated) — Cloudflare continues to track connections for several minutes after they disconnect. This is an optimization to improve latency and reliability of reconnecting. If `true`, the connection has disconnected but is still being tracked. If `false`, the connection is actively serving traffic.
        - example: `false`
      - `opened_at` (`<option>.connections.opened_at`; string, optional) — Timestamp of when the connection was established.
        - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
      - `origin_ip` (`<option>.connections.origin_ip`; string, optional) — The public IP address of the host running cloudflared.
        - example: `"10.1.0.137"`
      - `uuid` (`<option>.connections.uuid`; string, optional) — UUID of the Cloudflare Tunnel connection.
        - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
    - `conns_active_at` (`<option>.conns_active_at`; string, optional) — Timestamp of when the tunnel established at least one connection to Cloudflare's edge. If `null`, the tunnel is inactive.
      - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
    - `conns_inactive_at` (`<option>.conns_inactive_at`; string, optional) — Timestamp of when the tunnel became inactive (no connections to Cloudflare's edge). If `null`, the tunnel is active.
      - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
    - `created_at` (`<option>.created_at`; string, optional) — Timestamp of when the resource was created.
      - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
    - `deleted_at` (`<option>.deleted_at`; string, optional) — Timestamp of when the resource was deleted. If `null`, the resource has not been deleted.
      - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
    - `id` (`<option>.id`; string, optional) — UUID of the tunnel.
      - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
    - `metadata` (`<option>.metadata`; object, optional) — Metadata associated with the tunnel.
      - example: `{}`
    - `name` (`<option>.name`; string, optional) — A user-friendly name for a tunnel.
      - example: `"blog"`
    - `status` (`<option>.status`; string, optional) — The status of the tunnel. Valid values are `inactive` (tunnel has never been run), `degraded` (tunnel is active and able to serve traffic but in an unhealthy state), `healthy` (tunnel is active and able to serve traffic), or `down` (tunnel can not serve traffic as it has no connections to the Cloudflare Edge).
      - one of `"inactive"`, `"degraded"`, `"healthy"`, `"down"` · example: `"healthy"`
    - `tun_type` (`<option>.tun_type`; string, optional) — The type of tunnel.
      - one of `"cfd_tunnel"`, `"warp_connector"`, `"warp"`, `"magic"`, `"ip_sec"`, `"gre"`, `"cni"` · example: `"cfd_tunnel"`
  - any of the following, each adding:
    - `tunnel_cfd_tunnel`
      - `config_src` (`tunnel_cfd_tunnel.config_src`; string, optional) — Indicates if this is a locally or remotely configured tunnel. If `local`, manage the tunnel using a YAML file on the origin machine. If `cloudflare`, manage the tunnel on the Zero Trust dashboard.
        - one of `"local"`, `"cloudflare"` · default: `"local"` · example: `"cloudflare"`
      - `remote_config` (`tunnel_cfd_tunnel.remote_config`; boolean, optional, deprecated) — If `true`, the tunnel can be configured remotely from the Zero Trust dashboard. If `false`, the tunnel must be configured locally on the origin machine.
        - example: `true`
    - `tunnel_warp_connector_tunnel`
- `success` (`cloudflare-tunnel-list-all-tunnels.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`cloudflare-tunnel-list-all-tunnels.response.200.result_info`; object, optional)
  - `count` (`cloudflare-tunnel-list-all-tunnels.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`cloudflare-tunnel-list-all-tunnels.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`cloudflare-tunnel-list-all-tunnels.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`cloudflare-tunnel-list-all-tunnels.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

### 4XX

List Tunnels response failure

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

- `errors` (`cloudflare-tunnel-list-all-tunnels.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-tunnel-list-all-tunnels.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-tunnel-list-all-tunnels.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-list-all-tunnels.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `result_info` (`cloudflare-tunnel-list-all-tunnels.response.4XX.result_info`; object, optional)
  - `count` (`cloudflare-tunnel-list-all-tunnels.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`cloudflare-tunnel-list-all-tunnels.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`cloudflare-tunnel-list-all-tunnels.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`cloudflare-tunnel-list-all-tunnels.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`


Source: https://docs.cf-api-docs.workers.dev/api/tunnels/methods/list-all/index.md
