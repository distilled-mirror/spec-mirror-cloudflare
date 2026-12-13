---
title: "Clean up Cloudflare Tunnel connections"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Clean up Cloudflare Tunnel connections

Path: API Reference › Tunnels › Connections

`DELETE /accounts/{account_id}/cfd_tunnel/{tunnel_id}/connections`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cfd_tunnel/{tunnel_id}/connections`

Removes a connection (aka Cloudflare Tunnel Connector) from a Cloudflare Tunnel independently of its current state. If no connector id (client_id) is provided all connectors will be removed. We recommend running this command after rotating tokens.

Accepted token permissions (at least one required): `Cloudflare One Connectors Write`, `Cloudflare One Connector: cloudflared Write`, `Cloudflare Tunnel Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
- `tunnel_id` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.path.tunnel_id`; string, required) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`

## Query parameters

- `client_id` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.query.client_id`; string, optional) — UUID of the Cloudflare Tunnel connector.
  - format: `uuid` · maxLength: `36` · example: `"1bedc50d-42b3-473c-b108-ff3d10c0d925"`

## Code samples

### cf CLI

```cf
cf tunnels connections cleanup <tunnel-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cfd_tunnel/$TUNNEL_ID/connections \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const connection = await client.zeroTrust.tunnels.cloudflared.connections.delete(
  'f70ff985-a4ef-4643-bbbc-4a0ed4fc8415',
  { account_id: '699d98642c564d2e855e9661899b7252' },
);

console.log(connection);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
connection = client.zero_trust.tunnels.cloudflared.connections.delete(
    tunnel_id="f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(connection)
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
  connection, err := client.ZeroTrust.Tunnels.Cloudflared.Connections.Delete(
    context.TODO(),
    "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    zero_trust.TunnelCloudflaredConnectionDeleteParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", connection)
}

```

## Responses

### 200

Clean up Cloudflare Tunnel connections response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": null,
  "success": true
}
```

- `errors` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.response.200.errors.message`; string, required)
  - `context` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.response.200.messages.message`; string, required)
  - `context` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.response.200.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Clean up Cloudflare Tunnel connections response failure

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

- `errors` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-clean-up-cloudflare-tunnel-connections.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/tunnels/connections/methods/cleanup/index.md
