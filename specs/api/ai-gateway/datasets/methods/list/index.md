---
title: "List datasets (deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List datasets (deprecated)

> **Deprecated.**

Path: API Reference › AI Gateway › Datasets

`GET /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/datasets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/datasets`

Lists the datasets defined for an AI Gateway. Evaluations and datasets are deprecated and unavailable to new accounts.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-list-dataset.path.account_id`; string, required)
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-list-dataset.path.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`

## Query parameters

- `page` (`aig-config-list-dataset.query.page`; integer, optional)
  - maximum: `9007199254740991` · minimum: `1` · default: `1`
- `per_page` (`aig-config-list-dataset.query.per_page`; integer, optional)
  - maximum: `100` · minimum: `1` · default: `20`
- `name` (`aig-config-list-dataset.query.name`; string, optional)
- `enable` (`aig-config-list-dataset.query.enable`; boolean, optional)
- `search` (`aig-config-list-dataset.query.search`; string, optional) — Search by id, name, filters

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/datasets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const datasetListResponse of client.aiGateway.datasets.list('my-gateway', {
  account_id: '3ebbcb006d4d46d7bb6a8c7f14676cb0',
})) {
  console.log(datasetListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.ai_gateway.datasets.list(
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
  page, err := client.AIGateway.Datasets.List(
    context.TODO(),
    "my-gateway",
    ai_gateway.DatasetListParams{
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
  "success": true
}
```

- `result` (`aig-config-list-dataset.response.200.result`; array of object, required)
  - `created_at` (`aig-config-list-dataset.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `enable` (`aig-config-list-dataset.response.200.result.enable`; boolean, required)
  - `filters` (`aig-config-list-dataset.response.200.result.filters`; array of object, required)
    - `key` (`aig-config-list-dataset.response.200.result.filters.key`; string, required)
      - one of `"created_at"`, `"request_content_type"`, `"response_content_type"`, `"success"`, `"cached"`, `"provider"`, `"model"`, `"cost"`, `"tokens"`, `"tokens_in"`, `"tokens_out"`, `"duration"`, `"feedback"`
    - `operator` (`aig-config-list-dataset.response.200.result.filters.operator`; string, required)
      - one of `"eq"`, `"contains"`, `"lt"`, `"gt"`
    - `value` (`aig-config-list-dataset.response.200.result.filters.value`; array\<any of\>, required)
      - any of the following: `string`, `number`, `boolean`
  - `gateway_id` (`aig-config-list-dataset.response.200.result.gateway_id`; string, required) — Unique identifier of the AI Gateway within the account.
    - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-gateway"`
  - `id` (`aig-config-list-dataset.response.200.result.id`; string, required)
  - `modified_at` (`aig-config-list-dataset.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`aig-config-list-dataset.response.200.result.name`; string, required)
- `success` (`aig-config-list-dataset.response.200.success`; boolean, required)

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

- `errors` (`aig-config-list-dataset.response.400.errors`; array of object, required)
  - `message` (`aig-config-list-dataset.response.400.errors.message`; string, required)
- `result` (`aig-config-list-dataset.response.400.result`; object, required)
- `success` (`aig-config-list-dataset.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/datasets/methods/list/index.md
