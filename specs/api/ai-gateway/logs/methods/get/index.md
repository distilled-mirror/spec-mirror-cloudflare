---
title: "Get Gateway Log Detail"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Gateway Log Detail

Path: API Reference › AI Gateway › Logs

`GET /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs/{id}`

Retrieves detailed information for a specific AI Gateway log entry.

Accepted token permissions (at least one required): `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`aig-config-get-gateway-log-detail.path.id`; string, required)
- `gateway_id` (`aig-config-get-gateway-log-detail.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
- `account_id` (`aig-config-get-gateway-log-detail.path.account_id`; string, required)
  - example: `"0d37909e38d3e99c29fa2cd343ac421a"`

## Code samples

### cf CLI

```cf
cf ai-gateway logs get <id> \
    --gateway-id <gateway-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/logs/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const log = await client.aiGateway.logs.get('id', {
  account_id: '0d37909e38d3e99c29fa2cd343ac421a',
  gateway_id: 'my-gateway',
});

console.log(log.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
log = client.ai_gateway.logs.get(
    id="id",
    account_id="0d37909e38d3e99c29fa2cd343ac421a",
    gateway_id="my-gateway",
)
print(log.id)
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
  log, err := client.AIGateway.Logs.Get(
    context.TODO(),
    "my-gateway",
    "id",
    ai_gateway.LogGetParams{
      AccountID: cloudflare.F("0d37909e38d3e99c29fa2cd343ac421a"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", log.ID)
}

```

## Responses

### 200

Returns the log details

#### Example

```json
{
  "result": {
    "cached": true,
    "collect_log_payload": true,
    "cost": 0,
    "created_at": "2019-08-24T14:15:22Z",
    "custom_cost": true,
    "duration": 0,
    "id": "string",
    "metadata": "string",
    "model": "string",
    "model_type": "string",
    "path": "string",
    "provider": "string",
    "request_content_type": "string",
    "request_head": "string",
    "request_head_complete": true,
    "request_size": 0,
    "request_type": "string",
    "response_content_type": "string",
    "response_head": "string",
    "response_head_complete": true,
    "response_size": 0,
    "status_code": 0,
    "step": 0,
    "success": true,
    "tokens_in": 0,
    "tokens_out": 0
  },
  "success": true
}
```

- `result` (`aig-config-get-gateway-log-detail.response.200.result`; object, required)
  - `cached` (`aig-config-get-gateway-log-detail.response.200.result.cached`; boolean, required)
  - `created_at` (`aig-config-get-gateway-log-detail.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `duration` (`aig-config-get-gateway-log-detail.response.200.result.duration`; integer, required)
  - `id` (`aig-config-get-gateway-log-detail.response.200.result.id`; string, required)
  - `model` (`aig-config-get-gateway-log-detail.response.200.result.model`; string, required)
  - `path` (`aig-config-get-gateway-log-detail.response.200.result.path`; string, required)
  - `provider` (`aig-config-get-gateway-log-detail.response.200.result.provider`; string, required)
  - `success` (`aig-config-get-gateway-log-detail.response.200.result.success`; boolean, required)
  - `tokens_in` (`aig-config-get-gateway-log-detail.response.200.result.tokens_in`; integer, required, nullable)
  - `tokens_out` (`aig-config-get-gateway-log-detail.response.200.result.tokens_out`; integer, required, nullable)
  - `collect_log_payload` (`aig-config-get-gateway-log-detail.response.200.result.collect_log_payload`; boolean, optional, nullable) — Whether the request and response bodies were eligible to be stored. False when the request sent `cf-aig-collect-log-payload: false`, logging was off, or the gateway does not store bodies for the request. Null for logs written before this field existed.
  - `cost` (`aig-config-get-gateway-log-detail.response.200.result.cost`; number, optional)
  - `custom_cost` (`aig-config-get-gateway-log-detail.response.200.result.custom_cost`; boolean, optional)
  - `metadata` (`aig-config-get-gateway-log-detail.response.200.result.metadata`; string, optional)
  - `model_type` (`aig-config-get-gateway-log-detail.response.200.result.model_type`; string, optional)
  - `request_content_type` (`aig-config-get-gateway-log-detail.response.200.result.request_content_type`; string, optional)
  - `request_head` (`aig-config-get-gateway-log-detail.response.200.result.request_head`; string, optional, nullable)
  - `request_head_complete` (`aig-config-get-gateway-log-detail.response.200.result.request_head_complete`; boolean, optional)
  - `request_size` (`aig-config-get-gateway-log-detail.response.200.result.request_size`; integer, optional)
  - `request_type` (`aig-config-get-gateway-log-detail.response.200.result.request_type`; string, optional)
  - `response_content_type` (`aig-config-get-gateway-log-detail.response.200.result.response_content_type`; string, optional)
  - `response_head` (`aig-config-get-gateway-log-detail.response.200.result.response_head`; string, optional, nullable)
  - `response_head_complete` (`aig-config-get-gateway-log-detail.response.200.result.response_head_complete`; boolean, optional)
  - `response_size` (`aig-config-get-gateway-log-detail.response.200.result.response_size`; integer, optional)
  - `status_code` (`aig-config-get-gateway-log-detail.response.200.result.status_code`; integer, optional)
  - `step` (`aig-config-get-gateway-log-detail.response.200.result.step`; integer, optional)
- `success` (`aig-config-get-gateway-log-detail.response.200.success`; boolean, required)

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

- `errors` (`aig-config-get-gateway-log-detail.response.404.errors`; array of object, required)
  - `code` (`aig-config-get-gateway-log-detail.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-get-gateway-log-detail.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-get-gateway-log-detail.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/logs/methods/get/index.md
