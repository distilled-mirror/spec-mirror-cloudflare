---
title: "Get Cloudflare Tunnel connector"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Cloudflare Tunnel connector

Path: API Reference › Tunnels › Connectors

`GET /accounts/{account_id}/cfd_tunnel/{tunnel_id}/connectors/{connector_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cfd_tunnel/{tunnel_id}/connectors/{connector_id}`

Retrieves a connector and its connection details for a Cloudflare Tunnel, including its cloudflared version, architecture, and connected Cloudflare locations.

Accepted token permissions (at least one required): `Connectivity Directory Read`, `Connectivity Directory Bind`, `Connectivity Directory Admin`, `Cloudflare One Connectors Write`, `Cloudflare One Connectors Read`, `Cloudflare One Connector: cloudflared Write`, `Cloudflare One Connector: cloudflared Read`, `Cloudflare Tunnel Write`, `Cloudflare Tunnel Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
- `tunnel_id` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.path.tunnel_id`; string, required) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
- `connector_id` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.path.connector_id`; string, required) — UUID of the Cloudflare Tunnel connector.
  - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`

## Code samples

### cf CLI

```cf
cf tunnels connectors get <connector-id> \
    --tunnel-id <tunnel-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cfd_tunnel/$TUNNEL_ID/connectors/$CONNECTOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const client = await client.zeroTrust.tunnels.cloudflared.connectors.get(
  '1bedc50d-42b3-473c-b108-ff3d10c0d925',
  {
    account_id: '699d98642c564d2e855e9661899b7252',
    tunnel_id: 'f70ff985-a4ef-4643-bbbc-4a0ed4fc8415',
  },
);

console.log(client.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client = client.zero_trust.tunnels.cloudflared.connectors.get(
    connector_id="1bedc50d-42b3-473c-b108-ff3d10c0d925",
    account_id="699d98642c564d2e855e9661899b7252",
    tunnel_id="f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
)
print(client.id)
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
  client, err := client.ZeroTrust.Tunnels.Cloudflared.Connectors.Get(
    context.TODO(),
    "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    "1bedc50d-42b3-473c-b108-ff3d10c0d925",
    zero_trust.TunnelCloudflaredConnectorGetParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", client.ID)
}

```

## Responses

### 200

Get Cloudflare Tunnel connector response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "arch": "linux_amd64",
    "config_version": 0,
    "conns": [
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
    "features": [
      "ha-origin"
    ],
    "id": "1bedc50d-42b3-473c-b108-ff3d10c0d925",
    "run_at": "2009-11-10T23:00:00Z",
    "version": "2022.7.1"
  },
  "success": true
}
```

- `errors` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.errors.message`; string, required)
  - `context` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.messages.message`; string, required)
  - `context` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result`; object, required) — A client (typically cloudflared) that maintains connections to a Cloudflare data center.
  - `arch` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.arch`; string, optional) — The cloudflared OS architecture used to establish this connection.
    - example: `"linux_amd64"`
  - `config_version` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.config_version`; integer, optional) — The version of the remote tunnel configuration. Used internally to sync cloudflared with the Zero Trust dashboard.
  - `conns` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.conns`; array of object, optional) — The Cloudflare Tunnel connections between your origin and Cloudflare's edge.
    - `client_id` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.conns.client_id`; string, optional) — UUID of the Cloudflare Tunnel connector.
      - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
    - `client_version` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.conns.client_version`; string, optional) — The cloudflared version used to establish this connection.
      - example: `"2022.7.1"`
    - `colo_name` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.conns.colo_name`; string, optional) — The Cloudflare data center used for this connection.
      - example: `"DFW"`
    - `id` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.conns.id`; string, optional) — UUID of the Cloudflare Tunnel connection.
      - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
    - `is_pending_reconnect` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.conns.is_pending_reconnect`; boolean, optional, deprecated) — Cloudflare continues to track connections for several minutes after they disconnect. This is an optimization to improve latency and reliability of reconnecting. If `true`, the connection has disconnected but is still being tracked. If `false`, the connection is actively serving traffic.
      - example: `false`
    - `opened_at` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.conns.opened_at`; string, optional) — Timestamp of when the connection was established.
      - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
    - `origin_ip` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.conns.origin_ip`; string, optional) — The public IP address of the host running cloudflared.
      - example: `"10.1.0.137"`
    - `uuid` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.conns.uuid`; string, optional) — UUID of the Cloudflare Tunnel connection.
      - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
  - `features` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.features`; array of string, optional) — Features enabled for the Cloudflare Tunnel.
  - `id` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.id`; string, optional) — UUID of the Cloudflare Tunnel connection.
    - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`
  - `run_at` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.run_at`; string, optional) — Timestamp of when the tunnel connection was started.
    - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
  - `version` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.result.version`; string, optional) — The cloudflared version used to establish this connection.
    - example: `"2022.7.1"`
- `success` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Get Cloudflare Tunnel connector response failure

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

- `errors` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-get-cloudflare-tunnel-connector.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/tunnels/connectors/methods/get/index.md
