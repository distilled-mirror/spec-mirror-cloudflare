---
title: "Sync MCP Server Capabilities"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Sync MCP Server Capabilities

Path: API Reference › MCP › Servers

`POST /accounts/{account_id}/access/ai-controls/mcp/servers/{id}/sync`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/ai-controls/mcp/servers/{id}/sync`

Syncs an MCP server's capabilities and returns the updated server state, including any connection errors.

Accepted token permissions (at least one required): `MCP Portals Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`mcp-portals-api-sync-server.path.id`; string, required) — Unique identifier for the MCP server.
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-mcp-server"`
- `account_id` (`mcp-portals-api-sync-server.path.account_id`; string, required)
  - example: `"a86a8f5c339544d7bdc89926de14fb8c"`

## Code samples

### cf CLI

```cf
cf mcp servers sync <id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/ai-controls/mcp/servers/$ID/sync \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.access.aiControls.mcp.servers.sync('my-mcp-server', {
  account_id: 'a86a8f5c339544d7bdc89926de14fb8c',
});

console.log(response.error);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.access.ai_controls.mcp.servers.sync(
    id="my-mcp-server",
    account_id="a86a8f5c339544d7bdc89926de14fb8c",
)
print(response.error)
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
  response, err := client.ZeroTrust.Access.AIControls.Mcp.Servers.Sync(
    context.TODO(),
    "my-mcp-server",
    zero_trust.AccessAIControlMcpServerSyncParams{
      AccountID: cloudflare.F("a86a8f5c339544d7bdc89926de14fb8c"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Error)
}

```

## Responses

### 200

Sync completed. Check result.status and result.error_details for outcome.

#### Example

```json
{
  "result": {
    "error": "string",
    "error_details": {
      "cause": "string",
      "is_upstream": true,
      "mcp_code": 0,
      "retryable": true,
      "status_code": 0
    },
    "status": "waiting"
  },
  "success": true
}
```

- `result` (`mcp-portals-api-sync-server.response.200.result`; object, required)
  - `error` (`mcp-portals-api-sync-server.response.200.result.error`; string, optional)
  - `error_details` (`mcp-portals-api-sync-server.response.200.result.error_details`; object, optional)
    - `cause` (`mcp-portals-api-sync-server.response.200.result.error_details.cause`; string, optional) — Underlying error message
    - `is_upstream` (`mcp-portals-api-sync-server.response.200.result.error_details.is_upstream`; boolean, optional) — True = MCP server returned an error. False = couldn't reach the server
    - `mcp_code` (`mcp-portals-api-sync-server.response.200.result.error_details.mcp_code`; number, optional) — MCP protocol error code
    - `retryable` (`mcp-portals-api-sync-server.response.200.result.error_details.retryable`; boolean, optional) — Whether the error is transient and worth retrying
    - `status_code` (`mcp-portals-api-sync-server.response.200.result.error_details.status_code`; number, optional) — HTTP status code from the server
  - `status` (`mcp-portals-api-sync-server.response.200.result.status`; string, optional)
    - one of `"waiting"`, `"ready"`, `"stale"`, `"error"`
- `success` (`mcp-portals-api-sync-server.response.200.success`; boolean, required)

### 404

Not Found

#### Example

```json
{
  "errors": [
    {
      "code": 7002,
      "message": "Not Found"
    }
  ],
  "success": false
}
```

- `errors` (`mcp-portals-api-sync-server.response.404.errors`; array of object, required)
  - `code` (`mcp-portals-api-sync-server.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`mcp-portals-api-sync-server.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`mcp-portals-api-sync-server.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/mcp/servers/methods/sync/index.md
