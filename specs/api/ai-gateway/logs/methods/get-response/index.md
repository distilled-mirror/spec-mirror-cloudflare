---
title: "Get Gateway Log Response"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Gateway Log Response

Path: API Reference › AI Gateway › Logs

`GET /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs/{id}/response`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs/{id}/response`

Retrieves the response payload for an AI Gateway log entry.

Accepted token permissions (at least one required): `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`aig-config-get-gateway-log-response.path.id`; string, required)
- `gateway_id` (`aig-config-get-gateway-log-response.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
- `account_id` (`aig-config-get-gateway-log-response.path.account_id`; string, required)
  - example: `"0d37909e38d3e99c29fa2cd343ac421a"`

## Code samples

### cf CLI

```cf
cf ai-gateway logs get-response <id> \
    --gateway-id <gateway-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/logs/$ID/response \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiGateway.logs.response('id', {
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
response = client.ai_gateway.logs.response(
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
  response, err := client.AIGateway.Logs.Response(
    context.TODO(),
    "my-gateway",
    "id",
    ai_gateway.LogResponseParams{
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

Returns the response body from a specific log

#### Example

```json
{}
```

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

- `errors` (`aig-config-get-gateway-log-response.response.404.errors`; array of object, required)
  - `code` (`aig-config-get-gateway-log-response.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-get-gateway-log-response.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-get-gateway-log-response.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/logs/methods/get-response/index.md
