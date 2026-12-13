---
title: "Delete an evaluation (deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an evaluation (deprecated)

> **Deprecated.**

Path: API Reference › AI Gateway › Evaluations

`DELETE /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/evaluations/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/evaluations/{id}`

Deletes an evaluation and its results. Evaluations and datasets are deprecated and unavailable to new accounts.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-delete-evaluations.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-delete-evaluations.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
- `id` (`aig-config-delete-evaluations.path.id`; string, required)

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/evaluations/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const evaluation = await client.aiGateway.evaluations.delete('id', {
  account_id: '3ebbcb006d4d46d7bb6a8c7f14676cb0',
  gateway_id: 'my-gateway',
});

console.log(evaluation.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
evaluation = client.ai_gateway.evaluations.delete(
    id="id",
    account_id="3ebbcb006d4d46d7bb6a8c7f14676cb0",
    gateway_id="my-gateway",
)
print(evaluation.id)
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
  evaluation, err := client.AIGateway.Evaluations.Delete(
    context.TODO(),
    "my-gateway",
    "id",
    ai_gateway.EvaluationDeleteParams{
      AccountID: cloudflare.F("3ebbcb006d4d46d7bb6a8c7f14676cb0"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", evaluation.ID)
}

```

## Responses

### 200

Returns the Object if it was successfully deleted

#### Example

```json
{
  "result": {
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
              "string"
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
  },
  "success": true
}
```

- `result` (`aig-config-delete-evaluations.response.200.result`; object, required)
  - `created_at` (`aig-config-delete-evaluations.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `datasets` (`aig-config-delete-evaluations.response.200.result.datasets`; array of object, required)
    - `account_id` (`aig-config-delete-evaluations.response.200.result.datasets.account_id`; string, required)
    - `account_tag` (`aig-config-delete-evaluations.response.200.result.datasets.account_tag`; string, required)
    - `created_at` (`aig-config-delete-evaluations.response.200.result.datasets.created_at`; string, required)
      - format: `date-time`
    - `enable` (`aig-config-delete-evaluations.response.200.result.datasets.enable`; boolean, required)
    - `filters` (`aig-config-delete-evaluations.response.200.result.datasets.filters`; array of object, required)
      - `key` (`aig-config-delete-evaluations.response.200.result.datasets.filters.key`; string, required)
        - one of `"created_at"`, `"request_content_type"`, `"response_content_type"`, `"success"`, `"cached"`, `"provider"`, `"model"`, `"cost"`, `"tokens"`, `"tokens_in"`, `"tokens_out"`, `"duration"`, `"feedback"`
      - `operator` (`aig-config-delete-evaluations.response.200.result.datasets.filters.operator`; string, required)
        - one of `"eq"`, `"contains"`, `"lt"`, `"gt"`
      - `value` (`aig-config-delete-evaluations.response.200.result.datasets.filters.value`; array\<any of\>, required)
        - any of the following: `string`, `number`, `boolean`
    - `gateway_id` (`aig-config-delete-evaluations.response.200.result.datasets.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
      - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
    - `id` (`aig-config-delete-evaluations.response.200.result.datasets.id`; string, required)
    - `modified_at` (`aig-config-delete-evaluations.response.200.result.datasets.modified_at`; string, required)
      - format: `date-time`
    - `name` (`aig-config-delete-evaluations.response.200.result.datasets.name`; string, required)
  - `gateway_id` (`aig-config-delete-evaluations.response.200.result.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
    - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
  - `id` (`aig-config-delete-evaluations.response.200.result.id`; string, required)
  - `modified_at` (`aig-config-delete-evaluations.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`aig-config-delete-evaluations.response.200.result.name`; string, required)
  - `processed` (`aig-config-delete-evaluations.response.200.result.processed`; boolean, required)
  - `results` (`aig-config-delete-evaluations.response.200.result.results`; array of object, required)
    - `created_at` (`aig-config-delete-evaluations.response.200.result.results.created_at`; string, required)
      - format: `date-time`
    - `evaluation_id` (`aig-config-delete-evaluations.response.200.result.results.evaluation_id`; string, required)
    - `evaluation_type_id` (`aig-config-delete-evaluations.response.200.result.results.evaluation_type_id`; string, required)
    - `id` (`aig-config-delete-evaluations.response.200.result.results.id`; string, required)
    - `modified_at` (`aig-config-delete-evaluations.response.200.result.results.modified_at`; string, required)
      - format: `date-time`
    - `result` (`aig-config-delete-evaluations.response.200.result.results.result`; string, required)
    - `status` (`aig-config-delete-evaluations.response.200.result.results.status`; number, required)
    - `status_description` (`aig-config-delete-evaluations.response.200.result.results.status_description`; string, required)
    - `total_logs` (`aig-config-delete-evaluations.response.200.result.results.total_logs`; number, required)
  - `total_logs` (`aig-config-delete-evaluations.response.200.result.total_logs`; number, required)
- `success` (`aig-config-delete-evaluations.response.200.success`; boolean, required)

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

- `errors` (`aig-config-delete-evaluations.response.404.errors`; array of object, required)
  - `code` (`aig-config-delete-evaluations.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-delete-evaluations.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-delete-evaluations.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/evaluations/methods/delete/index.md
