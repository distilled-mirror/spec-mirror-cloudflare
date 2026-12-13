---
title: "Create a dataset (deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a dataset (deprecated)

> **Deprecated.**

Path: API Reference › AI Gateway › Datasets

`POST /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/datasets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/datasets`

Creates a dataset that selects gateway logs matching the specified filters for use in evaluations. Evaluations and datasets are deprecated and unavailable to new accounts.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `gateway_id` (`aig-config-create-dataset.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
- `account_id` (`aig-config-create-dataset.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`

## Request body

- `enable` (`aig-config-create-dataset.enable`; boolean, required)
- `filters` (`aig-config-create-dataset.filters`; array of object, required)
  - `key` (`aig-config-create-dataset.filters.key`; string, required)
    - one of `"created_at"`, `"request_content_type"`, `"response_content_type"`, `"success"`, `"cached"`, `"provider"`, `"model"`, `"cost"`, `"tokens"`, `"tokens_in"`, `"tokens_out"`, `"duration"`, `"feedback"`
  - `operator` (`aig-config-create-dataset.filters.operator`; string, required)
    - one of `"eq"`, `"contains"`, `"lt"`, `"gt"`
  - `value` (`aig-config-create-dataset.filters.value`; array\<any of\>, required)
    - any of the following: `string`, `number`, `boolean`
- `name` (`aig-config-create-dataset.name`; string, required)

## Example request

```json
{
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
  "name": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/datasets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enable":true,"filters":[{"key":"created_at","operator":"eq","value":["<value>"]}],"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dataset = await client.aiGateway.datasets.create('my-gateway', {
  account_id: '3ebbcb006d4d46d7bb6a8c7f14676cb0',
  enable: true,
  filters: [
    {
      key: 'created_at',
      operator: 'eq',
      value: ['string'],
    },
  ],
  name: 'name',
});

console.log(dataset.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dataset = client.ai_gateway.datasets.create(
    gateway_id="my-gateway",
    account_id="3ebbcb006d4d46d7bb6a8c7f14676cb0",
    enable=True,
    filters=[{
        "key": "created_at",
        "operator": "eq",
        "value": ["string"],
    }],
    name="name",
)
print(dataset.id)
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
  "github.com/cloudflare/cloudflare-go/shared"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  dataset, err := client.AIGateway.Datasets.New(
    context.TODO(),
    "my-gateway",
    ai_gateway.DatasetNewParams{
      AccountID: cloudflare.F("3ebbcb006d4d46d7bb6a8c7f14676cb0"),
      Enable: cloudflare.F(true),
      Filters: cloudflare.F([]ai_gateway.DatasetNewParamsFilter{ai_gateway.DatasetNewParamsFilter{
        Key: cloudflare.F(ai_gateway.DatasetNewParamsFiltersKeyCreatedAt),
        Operator: cloudflare.F(ai_gateway.DatasetNewParamsFiltersOperatorEq),
        Value: cloudflare.F([]ai_gateway.DatasetNewParamsFiltersValueUnion{shared.UnionString("string")}),
      }}),
      Name: cloudflare.F("name"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dataset.ID)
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
  },
  "success": true
}
```

- `result` (`aig-config-create-dataset.response.200.result`; object, required)
  - `created_at` (`aig-config-create-dataset.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `enable` (`aig-config-create-dataset.response.200.result.enable`; boolean, required)
  - `filters` (`aig-config-create-dataset.response.200.result.filters`; array of object, required)
    - `key` (`aig-config-create-dataset.response.200.result.filters.key`; string, required)
      - one of `"created_at"`, `"request_content_type"`, `"response_content_type"`, `"success"`, `"cached"`, `"provider"`, `"model"`, `"cost"`, `"tokens"`, `"tokens_in"`, `"tokens_out"`, `"duration"`, `"feedback"`
    - `operator` (`aig-config-create-dataset.response.200.result.filters.operator`; string, required)
      - one of `"eq"`, `"contains"`, `"lt"`, `"gt"`
    - `value` (`aig-config-create-dataset.response.200.result.filters.value`; array\<any of\>, required)
      - any of the following: `string`, `number`, `boolean`
  - `gateway_id` (`aig-config-create-dataset.response.200.result.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
    - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
  - `id` (`aig-config-create-dataset.response.200.result.id`; string, required)
  - `modified_at` (`aig-config-create-dataset.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`aig-config-create-dataset.response.200.result.name`; string, required)
- `success` (`aig-config-create-dataset.response.200.success`; boolean, required)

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

- `errors` (`aig-config-create-dataset.response.400.errors`; array of object, required)
  - `code` (`aig-config-create-dataset.response.400.errors.code`; number, required)
    - example: `7001`
  - `message` (`aig-config-create-dataset.response.400.errors.message`; string, required)
    - example: `"Input Validation Error"`
  - `path` (`aig-config-create-dataset.response.400.errors.path`; array of string, required)
- `success` (`aig-config-create-dataset.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/datasets/methods/create/index.md
