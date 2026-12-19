---
title: "List Gateway Logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Gateway Logs

Path: API Reference › AI Gateway › Logs

`GET /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs`

Lists request/response log entries for the AI gateway with filtering and pagination.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-list-gateway-logs.path.account_id`; string, required)
  - example: `"0d37909e38d3e99c29fa2cd343ac421a"`
- `gateway_id` (`aig-config-list-gateway-logs.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`

## Query parameters

- `search` (`aig-config-list-gateway-logs.query.search`; string, optional) — Free-text search over log metadata.
- `page` (`aig-config-list-gateway-logs.query.page`; integer, optional) — Page number, from 1. A high page reads every page before it again. To read further back in a listing sorted by created_at, ask for page 1 again with a created_at lt filter set to the created_at of the last log returned. Logs in the same millisecond as that log can be left out: to include them, set the filter 1 ms later and drop the logs already returned.
  - maximum: `9007199254740991` · minimum: `1` · default: `1`
- `per_page` (`aig-config-list-gateway-logs.query.per_page`; integer, optional)
  - maximum: `50` · minimum: `1` · default: `20`
- `order_by` (`aig-config-list-gateway-logs.query.order_by`; string, optional)
  - one of `"created_at"`, `"provider"`, `"model"`, `"model_type"`, `"success"`, `"cached"` · default: `"created_at"`
- `order_by_direction` (`aig-config-list-gateway-logs.query.order_by_direction`; string, optional)
  - one of `"asc"`, `"desc"` · default: `"desc"`
- `filters` (`aig-config-list-gateway-logs.query.filters`; array of object, optional)
  - `key` (`aig-config-list-gateway-logs.query.filters.key`; string, required)
    - one of `"id"`, `"created_at"`, `"request_content_type"`, `"response_content_type"`, `"request_type"`, `"success"`, `"cached"`, `"provider"`, `"model"`, `"model_type"`, `"cost"`, `"tokens"`, `"tokens_in"`, `"tokens_out"`, `"duration"`, `"feedback"`, `"event_id"`, `"metadata.key"`, `"metadata.value"`, `"authentication"`, `"wholesale"`, `"compatibilityMode"`, `"dlp_action"`, `"user_agent"`
  - `operator` (`aig-config-list-gateway-logs.query.filters.operator`; string, required)
    - one of `"eq"`, `"neq"`, `"contains"`, `"lt"`, `"gt"`
  - `value` (`aig-config-list-gateway-logs.query.filters.value`; array\<any of\>, required) — Filter values.
    - any of the following: `string`, `number`, `boolean`
- `meta_info` (`aig-config-list-gateway-logs.query.meta_info`; boolean, optional)
- `direction` (`aig-config-list-gateway-logs.query.direction`; string, optional, deprecated)
  - one of `"asc"`, `"desc"`
- `start_date` (`aig-config-list-gateway-logs.query.start_date`; string, optional, deprecated)
  - format: `date-time`
- `end_date` (`aig-config-list-gateway-logs.query.end_date`; string, optional, deprecated)
  - format: `date-time`
- `min_cost` (`aig-config-list-gateway-logs.query.min_cost`; number, optional, deprecated)
- `max_cost` (`aig-config-list-gateway-logs.query.max_cost`; number, optional, deprecated)
- `min_tokens_in` (`aig-config-list-gateway-logs.query.min_tokens_in`; number, optional, deprecated)
- `max_tokens_in` (`aig-config-list-gateway-logs.query.max_tokens_in`; number, optional, deprecated)
- `min_tokens_out` (`aig-config-list-gateway-logs.query.min_tokens_out`; number, optional, deprecated)
- `max_tokens_out` (`aig-config-list-gateway-logs.query.max_tokens_out`; number, optional, deprecated)
- `min_total_tokens` (`aig-config-list-gateway-logs.query.min_total_tokens`; number, optional, deprecated)
- `max_total_tokens` (`aig-config-list-gateway-logs.query.max_total_tokens`; number, optional, deprecated)
- `min_duration` (`aig-config-list-gateway-logs.query.min_duration`; number, optional, deprecated)
- `max_duration` (`aig-config-list-gateway-logs.query.max_duration`; number, optional, deprecated)
- `feedback` (`aig-config-list-gateway-logs.query.feedback`; any of, optional, deprecated)
  - any of the following:
    - `number`: one of `-1`
    - `number`: one of `0`
    - `number`: one of `1`
- `success` (`aig-config-list-gateway-logs.query.success`; boolean, optional, deprecated)
- `cached` (`aig-config-list-gateway-logs.query.cached`; boolean, optional, deprecated)
- `model` (`aig-config-list-gateway-logs.query.model`; string, optional, deprecated) — Model filter.
- `model_type` (`aig-config-list-gateway-logs.query.model_type`; string, optional, deprecated)
- `provider` (`aig-config-list-gateway-logs.query.provider`; string, optional, deprecated)
- `request_content_type` (`aig-config-list-gateway-logs.query.request_content_type`; string, optional, deprecated)
- `response_content_type` (`aig-config-list-gateway-logs.query.response_content_type`; string, optional, deprecated)

## Code samples

### cf CLI

```cf
cf ai-gateway logs list \
    --gateway-id <gateway-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/logs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const logListResponse of client.aiGateway.logs.list('my-gateway', {
  account_id: '0d37909e38d3e99c29fa2cd343ac421a',
})) {
  console.log(logListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.ai_gateway.logs.list(
    gateway_id="my-gateway",
    account_id="0d37909e38d3e99c29fa2cd343ac421a",
)
page = page.result[0]
print(page.id)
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
  page, err := client.AIGateway.Logs.List(
    context.TODO(),
    "my-gateway",
    ai_gateway.LogListParams{
      AccountID: cloudflare.F("0d37909e38d3e99c29fa2cd343ac421a"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Returns a list of Gateway Logs

#### Example

```json
{
  "result": [
    {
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
      "request_type": "string",
      "response_content_type": "string",
      "status_code": 0,
      "step": 0,
      "success": true,
      "tokens_in": 0,
      "tokens_out": 0
    }
  ],
  "result_info": {
    "count": 0,
    "max_cost": 0,
    "max_duration": 0,
    "max_tokens_in": 0,
    "max_tokens_out": 0,
    "max_total_tokens": 0,
    "min_cost": 0,
    "min_duration": 0,
    "min_tokens_in": 0,
    "min_tokens_out": 0,
    "min_total_tokens": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0,
    "truncated": true
  },
  "success": true
}
```

- `result` (`aig-config-list-gateway-logs.response.200.result`; array of object, required)
  - `cached` (`aig-config-list-gateway-logs.response.200.result.cached`; boolean, required)
  - `created_at` (`aig-config-list-gateway-logs.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `duration` (`aig-config-list-gateway-logs.response.200.result.duration`; integer, required)
  - `id` (`aig-config-list-gateway-logs.response.200.result.id`; string, required)
  - `model` (`aig-config-list-gateway-logs.response.200.result.model`; string, required)
  - `path` (`aig-config-list-gateway-logs.response.200.result.path`; string, required)
  - `provider` (`aig-config-list-gateway-logs.response.200.result.provider`; string, required)
  - `success` (`aig-config-list-gateway-logs.response.200.result.success`; boolean, required)
  - `tokens_in` (`aig-config-list-gateway-logs.response.200.result.tokens_in`; integer, required, nullable)
  - `tokens_out` (`aig-config-list-gateway-logs.response.200.result.tokens_out`; integer, required, nullable)
  - `collect_log_payload` (`aig-config-list-gateway-logs.response.200.result.collect_log_payload`; boolean, optional, nullable) — Whether the request and response bodies were eligible to be stored. False when the request sent `cf-aig-collect-log-payload: false`, logging was off, or the gateway does not store bodies for the request. Null for logs written before this field existed.
  - `cost` (`aig-config-list-gateway-logs.response.200.result.cost`; number, optional)
  - `custom_cost` (`aig-config-list-gateway-logs.response.200.result.custom_cost`; boolean, optional)
  - `metadata` (`aig-config-list-gateway-logs.response.200.result.metadata`; string, optional)
  - `model_type` (`aig-config-list-gateway-logs.response.200.result.model_type`; string, optional)
  - `request_content_type` (`aig-config-list-gateway-logs.response.200.result.request_content_type`; string, optional)
  - `request_type` (`aig-config-list-gateway-logs.response.200.result.request_type`; string, optional)
  - `response_content_type` (`aig-config-list-gateway-logs.response.200.result.response_content_type`; string, optional)
  - `status_code` (`aig-config-list-gateway-logs.response.200.result.status_code`; integer, optional)
  - `step` (`aig-config-list-gateway-logs.response.200.result.step`; integer, optional)
- `result_info` (`aig-config-list-gateway-logs.response.200.result_info`; object, required)
  - `count` (`aig-config-list-gateway-logs.response.200.result_info.count`; number, optional)
  - `max_cost` (`aig-config-list-gateway-logs.response.200.result_info.max_cost`; number, optional)
  - `max_duration` (`aig-config-list-gateway-logs.response.200.result_info.max_duration`; number, optional)
  - `max_tokens_in` (`aig-config-list-gateway-logs.response.200.result_info.max_tokens_in`; number, optional)
  - `max_tokens_out` (`aig-config-list-gateway-logs.response.200.result_info.max_tokens_out`; number, optional)
  - `max_total_tokens` (`aig-config-list-gateway-logs.response.200.result_info.max_total_tokens`; number, optional)
  - `min_cost` (`aig-config-list-gateway-logs.response.200.result_info.min_cost`; number, optional)
  - `min_duration` (`aig-config-list-gateway-logs.response.200.result_info.min_duration`; number, optional)
  - `min_tokens_in` (`aig-config-list-gateway-logs.response.200.result_info.min_tokens_in`; number, optional)
  - `min_tokens_out` (`aig-config-list-gateway-logs.response.200.result_info.min_tokens_out`; number, optional)
  - `min_total_tokens` (`aig-config-list-gateway-logs.response.200.result_info.min_total_tokens`; number, optional)
  - `page` (`aig-config-list-gateway-logs.response.200.result_info.page`; number, optional)
  - `per_page` (`aig-config-list-gateway-logs.response.200.result_info.per_page`; number, optional)
  - `total_count` (`aig-config-list-gateway-logs.response.200.result_info.total_count`; number, optional)
  - `truncated` (`aig-config-list-gateway-logs.response.200.result_info.truncated`; boolean, optional) — Present when the listing has a metadata filter or a search, sorted by created_at newest first. Such a listing searches at most the newest 10,000,000 logs in its date range, newest first, so add a created_at lt filter to search older logs. True when part of that window was not searched yet, because the page filled, time ran out, or the log store failed partway: total_count then counts only the matches in the logs searched, plus one when the page is full, so the next page is requested. False when the whole window was searched.
- `success` (`aig-config-list-gateway-logs.response.200.success`; boolean, required)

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

- `errors` (`aig-config-list-gateway-logs.response.400.errors`; array of object, required)
  - `message` (`aig-config-list-gateway-logs.response.400.errors.message`; string, required)
- `result` (`aig-config-list-gateway-logs.response.400.result`; object, required)
- `success` (`aig-config-list-gateway-logs.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/logs/methods/list/index.md
