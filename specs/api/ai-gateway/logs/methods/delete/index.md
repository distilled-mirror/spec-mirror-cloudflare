---
title: "Delete Gateway Logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Gateway Logs

Path: API Reference › AI Gateway › Logs

`DELETE /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs`

Deletes gateway log entries matching the specified criteria.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-delete-gateway-logs.path.account_id`; string, required)
  - example: `"0d37909e38d3e99c29fa2cd343ac421a"`
- `gateway_id` (`aig-config-delete-gateway-logs.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`

## Query parameters

- `order_by` (`aig-config-delete-gateway-logs.query.order_by`; string, optional)
  - one of `"created_at"`, `"provider"`, `"model"`, `"model_type"`, `"success"`, `"cached"`, `"cost"`, `"tokens_in"`, `"tokens_out"`, `"duration"`, `"feedback"` · default: `"created_at"`
- `order_by_direction` (`aig-config-delete-gateway-logs.query.order_by_direction`; string, optional)
  - one of `"asc"`, `"desc"` · default: `"asc"`
- `filters` (`aig-config-delete-gateway-logs.query.filters`; array of object, optional)
  - `key` (`aig-config-delete-gateway-logs.query.filters.key`; string, required)
    - one of `"id"`, `"created_at"`, `"request_content_type"`, `"response_content_type"`, `"request_type"`, `"success"`, `"cached"`, `"provider"`, `"model"`, `"model_type"`, `"cost"`, `"tokens"`, `"tokens_in"`, `"tokens_out"`, `"duration"`, `"feedback"`, `"event_id"`, `"metadata.key"`, `"metadata.value"`, `"authentication"`, `"wholesale"`, `"compatibilityMode"`, `"dlp_action"`, `"user_agent"`
  - `operator` (`aig-config-delete-gateway-logs.query.filters.operator`; string, required)
    - one of `"eq"`, `"neq"`, `"contains"`, `"lt"`, `"gt"`
  - `value` (`aig-config-delete-gateway-logs.query.filters.value`; array\<any of\>, required) — Filter values.
    - any of the following: `string`, `number`, `boolean`
- `limit` (`aig-config-delete-gateway-logs.query.limit`; integer, optional)
  - maximum: `10000` · minimum: `1` · default: `10000`

## Code samples

### cf CLI

```cf
cf ai-gateway logs delete <gateway-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/logs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const log = await client.aiGateway.logs.delete('my-gateway', {
  account_id: '0d37909e38d3e99c29fa2cd343ac421a',
});

console.log(log.success);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
log = client.ai_gateway.logs.delete(
    gateway_id="my-gateway",
    account_id="0d37909e38d3e99c29fa2cd343ac421a",
)
print(log.success)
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
  log, err := client.AIGateway.Logs.Delete(
    context.TODO(),
    "my-gateway",
    ai_gateway.LogDeleteParams{
      AccountID: cloudflare.F("0d37909e38d3e99c29fa2cd343ac421a"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", log.Success)
}

```

## Responses

### 200

Returns if the delete was successful

#### Example

```json
{
  "success": true
}
```

- `success` (`aig-config-delete-gateway-logs.response.200.success`; boolean, required)

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`aig-config-delete-gateway-logs.response.400.errors`; array of object, required)
  - `message` (`aig-config-delete-gateway-logs.response.400.errors.message`; string, required)
- `result` (`aig-config-delete-gateway-logs.response.400.result`; object, required)
- `success` (`aig-config-delete-gateway-logs.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/logs/methods/delete/index.md
