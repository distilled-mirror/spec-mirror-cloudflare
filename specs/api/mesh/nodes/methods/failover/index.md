---
title: "Trigger a manual failover for a Mesh node"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Trigger a manual failover for a Mesh node

Path: API Reference › Mesh › Nodes

`PUT /accounts/{account_id}/warp_connector/{tunnel_id}/failover`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/warp_connector/{tunnel_id}/failover`

Triggers a manual failover for a specific Mesh node, setting the specified client as the active connector. The tunnel must be configured for high availability (HA) and the client must be linked to the tunnel.

Accepted token permissions (at least one required): `Cloudflare One Connectors Write`, `Cloudflare One Connector: WARP Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
- `tunnel_id` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.path.tunnel_id`; string, required) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `client_id` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.client_id`; string, required) — UUID of the Cloudflare Tunnel connector.
  - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`

## Example request

```json
{
  "client_id": "1bedc50d-42b3-473c-b108-ff3d10c0d925"
}
```

## Code samples

### cf CLI

```cf
cf mesh nodes failover <node-id> \
    --connector-id <connector-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/warp_connector/$TUNNEL_ID/failover \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"client_id":"1bedc50d-42b3-473c-b108-ff3d10c0d925"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const failover = await client.zeroTrust.tunnels.warpConnector.failover.update(
  'f70ff985-a4ef-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '699d98642c564d2e855e9661899b7252',
    client_id: '1bedc50d-42b3-473c-b108-ff3d10c0d925',
  },
);

console.log(failover);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
failover = client.zero_trust.tunnels.warp_connector.failover.update(
    tunnel_id="f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
    client_id="1bedc50d-42b3-473c-b108-ff3d10c0d925",
)
print(failover)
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
  failover, err := client.ZeroTrust.Tunnels.WARPConnector.Failover.Update(
    context.TODO(),
    "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    zero_trust.TunnelWARPConnectorFailoverUpdateParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
      ClientID: cloudflare.F("1bedc50d-42b3-473c-b108-ff3d10c0d925"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", failover)
}

```

## Responses

### 200

Manual failover response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": null,
  "success": true
}
```

- `errors` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.response.200.errors.message`; string, required)
  - `context` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.response.200.messages.message`; string, required)
  - `context` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.response.200.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Manual failover response failure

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

- `errors` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-manual-failover-warp-connector-tunnel.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/mesh/nodes/methods/failover/index.md
