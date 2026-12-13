---
title: "Create an evaluation (deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an evaluation (deprecated)

> **Deprecated.**

Path: API Reference › AI Gateway › Evaluations

`POST /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/evaluations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/evaluations`

Creates an evaluation that scores the logs in a dataset with the specified evaluator types. Evaluations and datasets are deprecated and unavailable to new accounts.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `gateway_id` (`aig-config-create-evaluations.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
- `account_id` (`aig-config-create-evaluations.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`

## Request body

- `dataset_ids` (`aig-config-create-evaluations.dataset_ids`; array of string, required)
- `evaluation_type_ids` (`aig-config-create-evaluations.evaluation_type_ids`; array of string, required)
- `name` (`aig-config-create-evaluations.name`; string, required)

## Example request

```json
{
  "dataset_ids": [
    "string"
  ],
  "evaluation_type_ids": [
    "string"
  ],
  "name": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/evaluations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"dataset_ids":["<value>"],"evaluation_type_ids":["<value>"],"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const evaluation = await client.aiGateway.evaluations.create('my-gateway', {
  account_id: '3ebbcb006d4d46d7bb6a8c7f14676cb0',
  dataset_ids: ['string'],
  evaluation_type_ids: ['string'],
  name: 'name',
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
evaluation = client.ai_gateway.evaluations.create(
    gateway_id="my-gateway",
    account_id="3ebbcb006d4d46d7bb6a8c7f14676cb0",
    dataset_ids=["string"],
    evaluation_type_ids=["string"],
    name="name",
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
  evaluation, err := client.AIGateway.Evaluations.New(
    context.TODO(),
    "my-gateway",
    ai_gateway.EvaluationNewParams{
      AccountID: cloudflare.F("3ebbcb006d4d46d7bb6a8c7f14676cb0"),
      DatasetIDs: cloudflare.F([]string{"string"}),
      EvaluationTypeIDs: cloudflare.F([]string{"string"}),
      Name: cloudflare.F("name"),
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

Returns the created Object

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

- `result` (`aig-config-create-evaluations.response.200.result`; object, required)
  - `created_at` (`aig-config-create-evaluations.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `datasets` (`aig-config-create-evaluations.response.200.result.datasets`; array of object, required)
    - `account_id` (`aig-config-create-evaluations.response.200.result.datasets.account_id`; string, required)
    - `account_tag` (`aig-config-create-evaluations.response.200.result.datasets.account_tag`; string, required)
    - `created_at` (`aig-config-create-evaluations.response.200.result.datasets.created_at`; string, required)
      - format: `date-time`
    - `enable` (`aig-config-create-evaluations.response.200.result.datasets.enable`; boolean, required)
    - `filters` (`aig-config-create-evaluations.response.200.result.datasets.filters`; array of object, required)
      - `key` (`aig-config-create-evaluations.response.200.result.datasets.filters.key`; string, required)
        - one of `"created_at"`, `"request_content_type"`, `"response_content_type"`, `"success"`, `"cached"`, `"provider"`, `"model"`, `"cost"`, `"tokens"`, `"tokens_in"`, `"tokens_out"`, `"duration"`, `"feedback"`
      - `operator` (`aig-config-create-evaluations.response.200.result.datasets.filters.operator`; string, required)
        - one of `"eq"`, `"contains"`, `"lt"`, `"gt"`
      - `value` (`aig-config-create-evaluations.response.200.result.datasets.filters.value`; array\<any of\>, required)
        - any of the following: `string`, `number`, `boolean`
    - `gateway_id` (`aig-config-create-evaluations.response.200.result.datasets.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
      - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
    - `id` (`aig-config-create-evaluations.response.200.result.datasets.id`; string, required)
    - `modified_at` (`aig-config-create-evaluations.response.200.result.datasets.modified_at`; string, required)
      - format: `date-time`
    - `name` (`aig-config-create-evaluations.response.200.result.datasets.name`; string, required)
  - `gateway_id` (`aig-config-create-evaluations.response.200.result.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
    - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
  - `id` (`aig-config-create-evaluations.response.200.result.id`; string, required)
  - `modified_at` (`aig-config-create-evaluations.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`aig-config-create-evaluations.response.200.result.name`; string, required)
  - `processed` (`aig-config-create-evaluations.response.200.result.processed`; boolean, required)
  - `results` (`aig-config-create-evaluations.response.200.result.results`; array of object, required)
    - `created_at` (`aig-config-create-evaluations.response.200.result.results.created_at`; string, required)
      - format: `date-time`
    - `evaluation_id` (`aig-config-create-evaluations.response.200.result.results.evaluation_id`; string, required)
    - `evaluation_type_id` (`aig-config-create-evaluations.response.200.result.results.evaluation_type_id`; string, required)
    - `id` (`aig-config-create-evaluations.response.200.result.results.id`; string, required)
    - `modified_at` (`aig-config-create-evaluations.response.200.result.results.modified_at`; string, required)
      - format: `date-time`
    - `result` (`aig-config-create-evaluations.response.200.result.results.result`; string, required)
    - `status` (`aig-config-create-evaluations.response.200.result.results.status`; number, required)
    - `status_description` (`aig-config-create-evaluations.response.200.result.results.status_description`; string, required)
    - `total_logs` (`aig-config-create-evaluations.response.200.result.results.total_logs`; number, required)
  - `total_logs` (`aig-config-create-evaluations.response.200.result.total_logs`; number, required)
- `success` (`aig-config-create-evaluations.response.200.success`; boolean, required)

### 400

Input Validation Error

#### Example

```json
{
  "errors": [
    {
      "code": 7001,
      "message": "Input Validation Error",
      "path": [
        "body"
      ]
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-create-evaluations.response.400.errors`; array of object, required)
  - `code` (`aig-config-create-evaluations.response.400.errors.code`; number, required)
    - example: `7001`
  - `message` (`aig-config-create-evaluations.response.400.errors.message`; string, required)
    - example: `"Input Validation Error"`
  - `path` (`aig-config-create-evaluations.response.400.errors.path`; array of string, required)
- `success` (`aig-config-create-evaluations.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/evaluations/methods/create/index.md
