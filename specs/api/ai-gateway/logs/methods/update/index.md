---
title: "Patch Gateway Log"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Patch Gateway Log

Path: API Reference › AI Gateway › Logs

`PATCH /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs/{id}`

Updates metadata for an AI Gateway log entry.

Accepted token permissions (at least one required): `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`aig-config-patch-gateway-log.path.id`; string, required)
- `gateway_id` (`aig-config-patch-gateway-log.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
- `account_id` (`aig-config-patch-gateway-log.path.account_id`; string, required)
  - example: `"0d37909e38d3e99c29fa2cd343ac421a"`

## Request body

- `feedback` (`aig-config-patch-gateway-log.feedback`; number, optional, nullable)
  - maximum: `1` · minimum: `-1`
- `metadata` (`aig-config-patch-gateway-log.metadata`; map of any of, optional, nullable)
- `score` (`aig-config-patch-gateway-log.score`; number, optional, nullable)
  - maximum: `100` · minimum: `0`

## Example request

```json
{
  "feedback": -1,
  "metadata": {
    "property1": "string",
    "property2": "string"
  },
  "score": 100
}
```

## Code samples

### cf CLI

```cf
cf ai-gateway logs update <id> \
    --gateway-id <gateway-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/logs/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiGateway.logs.edit('id', {
  account_id: '0d37909e38d3e99c29fa2cd343ac421a',
  gateway_id: 'my-gateway',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ai_gateway.logs.edit(
    id="id",
    account_id="0d37909e38d3e99c29fa2cd343ac421a",
    gateway_id="my-gateway",
)
print(response)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.AIGateway.Logs.Edit(
    context.TODO(),
    "my-gateway",
    "id",
    ai_gateway.LogEditParams{
      AccountID: cloudflare.F("0d37909e38d3e99c29fa2cd343ac421a"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Returns the log details

#### Example

```json
{
  "result": {},
  "success": true
}
```

- `result` (`aig-config-patch-gateway-log.response.200.result`; object, required)
- `success` (`aig-config-patch-gateway-log.response.200.success`; boolean, required)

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
  "success": true
}
```

- `errors` (`aig-config-patch-gateway-log.response.404.errors`; array of object, required)
  - `code` (`aig-config-patch-gateway-log.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-patch-gateway-log.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-patch-gateway-log.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/logs/methods/update/index.md
