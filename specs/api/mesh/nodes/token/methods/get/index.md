---
title: "Get a Mesh node token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a Mesh node token

Path: API Reference › Mesh › Nodes › Token

`GET /accounts/{account_id}/warp_connector/{tunnel_id}/token`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/warp_connector/{tunnel_id}/token`

Gets the token used to associate a WARP device with a specific Mesh node.

Accepted token permissions (at least one required): `Cloudflare One Connectors Write`, `Cloudflare One Connector: cloudflared Write`, `Cloudflare Tunnel Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
- `tunnel_id` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.path.tunnel_id`; string, required) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf mesh nodes token get <node-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/warp_connector/$TUNNEL_ID/token \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const token = await client.zeroTrust.tunnels.warpConnector.token.get(
  'f70ff985-a4ef-4643-bbbc-4a0ed4fc8415',
  { account_id: '699d98642c564d2e855e9661899b7252' },
);

console.log(token);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
token = client.zero_trust.tunnels.warp_connector.token.get(
    tunnel_id="f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(token)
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
  token, err := client.ZeroTrust.Tunnels.WARPConnector.Token.Get(
    context.TODO(),
    "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    zero_trust.TunnelWARPConnectorTokenGetParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", token)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_tunnel_warp_connector_token" "example_zero_trust_tunnel_warp_connector_token" {
  account_id = "699d98642c564d2e855e9661899b7252"
  tunnel_id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
}
```

## Responses

### 200

Get a Mesh node token response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": "eyJhIjoiNWFiNGU5Z...",
  "success": true
}
```

- `errors` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.response.200.errors.message`; string, required)
  - `context` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.response.200.messages.message`; string, required)
  - `context` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.response.200.result`; string, required) — The Tunnel Token is used as a mechanism to authenticate the operation of a tunnel.
  - example: `"eyJhIjoiNWFiNGU5Z..."`
- `success` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Get a Mesh node token response failure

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

- `errors` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-get-a-warp-connector-tunnel-token.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/mesh/nodes/token/methods/get/index.md
