---
title: "List evaluations (deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List evaluations (deprecated)

> **Deprecated.**

Path: API Reference › AI Gateway › Evaluations

`GET /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/evaluations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/evaluations`

Lists the evaluations run on an AI Gateway. Evaluations and datasets are deprecated and unavailable to new accounts.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-list-evaluations.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-list-evaluations.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`

## Query parameters

- `page` (`aig-config-list-evaluations.query.page`; integer, optional)
  - maximum: `9007199254740991` · minimum: `1` · default: `1`
- `per_page` (`aig-config-list-evaluations.query.per_page`; integer, optional)
  - maximum: `100` · minimum: `1` · default: `20`
- `name` (`aig-config-list-evaluations.query.name`; string, optional)
- `processed` (`aig-config-list-evaluations.query.processed`; boolean, optional)
- `search` (`aig-config-list-evaluations.query.search`; string, optional) — Search by id, name

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/evaluations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const evaluationListResponse of client.aiGateway.evaluations.list('my-gateway', {
  account_id: '3ebbcb006d4d46d7bb6a8c7f14676cb0',
})) {
  console.log(evaluationListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.ai_gateway.evaluations.list(
    gateway_id="my-gateway",
    account_id="3ebbcb006d4d46d7bb6a8c7f14676cb0",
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
  page, err := client.AIGateway.Evaluations.List(
    context.TODO(),
    "my-gateway",
    ai_gateway.EvaluationListParams{
      AccountID: cloudflare.F("3ebbcb006d4d46d7bb6a8c7f14676cb0"),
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

List objects

#### Example

```json
{
  "result": [
    {
      "created_at": "2019-08-24T14:15:22Z",
      "datasets": [
        {
          "account_id": "string",
          "account_tag": "string",
          "created_at": "2019-08-24T14:15:22Z",
          "enable": true,
          "filters": [
            {
              "key": "created_at",
              "operator": "eq",
              "value": [
                null
              ]
            }
          ],
          "gateway_id": "my-gateway",
          "id": "string",
          "modified_at": "2019-08-24T14:15:22Z",
          "name": "string"
        }
      ],
      "gateway_id": "my-gateway",
      "id": "string",
      "modified_at": "2019-08-24T14:15:22Z",
      "name": "string",
      "processed": true,
      "results": [
        {
          "created_at": "2019-08-24T14:15:22Z",
          "evaluation_id": "string",
          "evaluation_type_id": "string",
          "id": "string",
          "modified_at": "2019-08-24T14:15:22Z",
          "result": "string",
          "status": 0,
          "status_description": "string",
          "total_logs": 0
        }
      ],
      "total_logs": 0
    }
  ],
  "success": true
}
```

- `result` (`aig-config-list-evaluations.response.200.result`; array of object, required)
  - `created_at` (`aig-config-list-evaluations.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `datasets` (`aig-config-list-evaluations.response.200.result.datasets`; array of object, required)
    - `account_id` (`aig-config-list-evaluations.response.200.result.datasets.account_id`; string, required)
    - `account_tag` (`aig-config-list-evaluations.response.200.result.datasets.account_tag`; string, required)
    - `created_at` (`aig-config-list-evaluations.response.200.result.datasets.created_at`; string, required)
      - format: `date-time`
    - `enable` (`aig-config-list-evaluations.response.200.result.datasets.enable`; boolean, required)
    - `filters` (`aig-config-list-evaluations.response.200.result.datasets.filters`; array of object, required)
      - `key` (`aig-config-list-evaluations.response.200.result.datasets.filters.key`; string, required)
        - one of `"created_at"`, `"request_content_type"`, `"response_content_type"`, `"success"`, `"cached"`, `"provider"`, `"model"`, `"cost"`, `"tokens"`, `"tokens_in"`, `"tokens_out"`, `"duration"`, `"feedback"`
      - `operator` (`aig-config-list-evaluations.response.200.result.datasets.filters.operator`; string, required)
        - one of `"eq"`, `"contains"`, `"lt"`, `"gt"`
      - `value` (`aig-config-list-evaluations.response.200.result.datasets.filters.value`; array\<any of\>, required)
        - any of the following: `string`, `number`, `boolean`
    - `gateway_id` (`aig-config-list-evaluations.response.200.result.datasets.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
      - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
    - `id` (`aig-config-list-evaluations.response.200.result.datasets.id`; string, required)
    - `modified_at` (`aig-config-list-evaluations.response.200.result.datasets.modified_at`; string, required)
      - format: `date-time`
    - `name` (`aig-config-list-evaluations.response.200.result.datasets.name`; string, required)
  - `gateway_id` (`aig-config-list-evaluations.response.200.result.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
    - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
  - `id` (`aig-config-list-evaluations.response.200.result.id`; string, required)
  - `modified_at` (`aig-config-list-evaluations.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`aig-config-list-evaluations.response.200.result.name`; string, required)
  - `processed` (`aig-config-list-evaluations.response.200.result.processed`; boolean, required)
  - `results` (`aig-config-list-evaluations.response.200.result.results`; array of object, required)
    - `created_at` (`aig-config-list-evaluations.response.200.result.results.created_at`; string, required)
      - format: `date-time`
    - `evaluation_id` (`aig-config-list-evaluations.response.200.result.results.evaluation_id`; string, required)
    - `evaluation_type_id` (`aig-config-list-evaluations.response.200.result.results.evaluation_type_id`; string, required)
    - `id` (`aig-config-list-evaluations.response.200.result.results.id`; string, required)
    - `modified_at` (`aig-config-list-evaluations.response.200.result.results.modified_at`; string, required)
      - format: `date-time`
    - `result` (`aig-config-list-evaluations.response.200.result.results.result`; string, required)
    - `status` (`aig-config-list-evaluations.response.200.result.results.status`; number, required)
    - `status_description` (`aig-config-list-evaluations.response.200.result.results.status_description`; string, required)
    - `total_logs` (`aig-config-list-evaluations.response.200.result.results.total_logs`; number, required)
  - `total_logs` (`aig-config-list-evaluations.response.200.result.total_logs`; number, required)
- `success` (`aig-config-list-evaluations.response.200.success`; boolean, required)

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

- `errors` (`aig-config-list-evaluations.response.400.errors`; array of object, required)
  - `message` (`aig-config-list-evaluations.response.400.errors.message`; string, required)
- `result` (`aig-config-list-evaluations.response.400.result`; object, required)
- `success` (`aig-config-list-evaluations.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/evaluations/methods/list/index.md
