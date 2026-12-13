---
title: "Get a Cloudflare Tunnel management token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a Cloudflare Tunnel management token

Path: API Reference › Tunnels › Management Token

`POST /accounts/{account_id}/cfd_tunnel/{tunnel_id}/management`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cfd_tunnel/{tunnel_id}/management`

Creates a short-lived management token for the requested Tunnel management resources, such as streaming logs. Treat the token as a secret.

Accepted token permissions (at least one required): `Cloudflare One Connectors Write`, `Cloudflare One Connector: cloudflared Write`, `Cloudflare Tunnel Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
- `tunnel_id` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.path.tunnel_id`; string, required) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `resources` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.resources`; array of string, required)
  - one of `"logs"`

## Example request

```json
{
  "resources": [
    "logs"
  ]
}
```

## Code samples

### cf CLI

```cf
cf tunnels management-token create <tunnel-id> \
    --resources <resources>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cfd_tunnel/$TUNNEL_ID/management \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"resources":["logs"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const management = await client.zeroTrust.tunnels.cloudflared.management.create(
  'f70ff985-a4ef-4643-bbbc-4a0ed4fc8415',
  { account_id: '699d98642c564d2e855e9661899b7252', resources: ['logs'] },
);

console.log(management);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
management = client.zero_trust.tunnels.cloudflared.management.create(
    tunnel_id="f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
    resources=["logs"],
)
print(management)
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
  management, err := client.ZeroTrust.Tunnels.Cloudflared.Management.New(
    context.TODO(),
    "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    zero_trust.TunnelCloudflaredManagementNewParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
      Resources: cloudflare.F([]zero_trust.TunnelCloudflaredManagementNewParamsResource{zero_trust.TunnelCloudflaredManagementNewParamsResourceLogs}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", management)
}

```

## Responses

### 200

Get a Cloudflare Tunnel management token response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": "eyJhIjoiNWFiNGU5Z...",
  "success": true
}
```

- `errors` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.response.200.errors.message`; string, required)
  - `context` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.response.200.messages.message`; string, required)
  - `context` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.response.200.result`; string, required) — The Tunnel Token is used as a mechanism to authenticate the operation of a tunnel.
  - example: `"eyJhIjoiNWFiNGU5Z..."`
- `success` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Cloudflare API response failure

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

- `errors` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-tunnel-get-a-cloudflare-tunnel-management-token.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/tunnels/management-token/methods/create/index.md
