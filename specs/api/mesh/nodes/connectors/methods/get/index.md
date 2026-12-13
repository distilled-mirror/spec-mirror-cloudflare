---
title: "Get a Mesh node connector"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a Mesh node connector

Path: API Reference › Mesh › Nodes › Connectors

`GET /accounts/{account_id}/warp_connector/{tunnel_id}/connectors/{connector_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/warp_connector/{tunnel_id}/connectors/{connector_id}`

Fetches connector and connection details for a Mesh node.

Accepted token permissions (at least one required): `Cloudflare One Connectors Write`, `Cloudflare One Connectors Read`, `Cloudflare One Connector: WARP Write`, `Cloudflare One Connector: WARP Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
- `tunnel_id` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.path.tunnel_id`; string, required) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
- `connector_id` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.path.connector_id`; string, required) — UUID of the Cloudflare Tunnel connector.
  - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`

## Code samples

### cf CLI

```cf
cf mesh nodes connectors get <connector-id> \
    --node-id <node-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/warp_connector/$TUNNEL_ID/connectors/$CONNECTOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const connector = await client.zeroTrust.tunnels.warpConnector.connectors.get(
  '1bedc50d-42b3-473c-b108-ff3d10c0d925',
  {
    account_id: '699d98642c564d2e855e9661899b7252',
    tunnel_id: 'f70ff985-a4ef-4643-bbbc-4a0ed4fc8415',
  },
);

console.log(connector.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
connector = client.zero_trust.tunnels.warp_connector.connectors.get(
    connector_id="1bedc50d-42b3-473c-b108-ff3d10c0d925",
    account_id="699d98642c564d2e855e9661899b7252",
    tunnel_id="f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
)
print(connector.id)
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
  connector, err := client.ZeroTrust.Tunnels.WARPConnector.Connectors.Get(
    context.TODO(),
    "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    "1bedc50d-42b3-473c-b108-ff3d10c0d925",
    zero_trust.TunnelWARPConnectorConnectorGetParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", connector.ID)
}

```

## Responses

### 200

Get a Mesh node connector response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "arch": "linux_amd64",
    "conns": [
      {
        "client_id": "1bedc50d-42b3-473c-b108-ff3d10c0d925",
        "client_version": "2022.7.1",
        "colo_name": "DFW",
        "id": "1bedc50d-42b3-473c-b108-ff3d10c0d925",
        "opened_at": "2021-01-25T18:22:34.317854Z",
        "origin_ip": "10.1.0.137"
      }
    ],
    "features": [
      "ha-origin"
    ],
    "ha_status": "offline",
    "id": "1bedc50d-42b3-473c-b108-ff3d10c0d925",
    "run_at": "2009-11-10T23:00:00Z",
    "version": "2022.7.1"
  },
  "success": true
}
```

- `errors` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.errors.message`; string, required)
  - `context` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.messages.message`; string, required)
  - `context` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.result`; object, required) — A Mesh node connector that maintains a connection to a Cloudflare data center.
  - `arch` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.result.arch`; string, optional) — The cloudflared OS architecture used to establish this connection.
    - example: `"linux_amd64"`
  - `conns` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.result.conns`; array of object, optional) — The Mesh node connections between your origin and Cloudflare's edge.
    - `client_id` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.result.conns.client_id`; string, optional) — UUID of the Cloudflare Tunnel connector.
      - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
    - `client_version` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.result.conns.client_version`; string, optional) — The cloudflared version used to establish this connection.
      - example: `"2022.7.1"`
    - `colo_name` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.result.conns.colo_name`; string, optional) — The Cloudflare data center used for this connection.
      - example: `"DFW"`
    - `id` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.result.conns.id`; string, optional) — UUID of the Cloudflare Tunnel connection.
      - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
    - `opened_at` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.result.conns.opened_at`; string, optional) — Timestamp of when the connection was established.
      - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
    - `origin_ip` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.result.conns.origin_ip`; string, optional) — The public IP address of the host running the Mesh node connector.
      - example: `"10.1.0.137"`
  - `features` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.result.features`; array of string, optional) — Features enabled for the Cloudflare Tunnel.
  - `ha_status` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.result.ha_status`; string, optional) — The HA status of a Mesh node connector.
    - one of `"offline"`, `"passive"`, `"active"`
  - `id` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.result.id`; string, optional) — UUID of the Cloudflare Tunnel connector.
    - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
  - `run_at` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.result.run_at`; string, optional) — Timestamp of when the tunnel connection was started.
    - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
  - `version` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.result.version`; string, optional) — The cloudflared version used to establish this connection.
    - example: `"2022.7.1"`
- `success` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Get a Mesh node connector response failure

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

- `errors` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-get-warp-connector-tunnel-connector.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/mesh/nodes/connectors/methods/get/index.md
