---
title: "List evaluator types (deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List evaluator types (deprecated)

> **Deprecated.**

Path: API Reference › AI Gateway › Evaluation Types

`GET /accounts/{account_id}/ai-gateway/evaluation-types`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/evaluation-types`

Lists the evaluator types that evaluations can use to score AI Gateway responses. Evaluations are deprecated and unavailable to new accounts.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-list-evaluators.path.account_id`; string, required)
  - example: `"0d37909e38d3e99c29fa2cd343ac421a"`

## Query parameters

- `page` (`aig-config-list-evaluators.query.page`; integer, optional)
  - maximum: `9007199254740991` · minimum: `1` · default: `1`
- `per_page` (`aig-config-list-evaluators.query.per_page`; integer, optional)
  - maximum: `50` · minimum: `5` · default: `20`
- `order_by` (`aig-config-list-evaluators.query.order_by`; string, optional)
  - default: `"mandatory"`
- `order_by_direction` (`aig-config-list-evaluators.query.order_by_direction`; string, optional)
  - one of `"asc"`, `"desc"` · default: `"desc"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/evaluation-types \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const evaluationTypeListResponse of client.aiGateway.evaluationTypes.list({
  account_id: '0d37909e38d3e99c29fa2cd343ac421a',
})) {
  console.log(evaluationTypeListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.ai_gateway.evaluation_types.list(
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
  page, err := client.AIGateway.EvaluationTypes.List(context.TODO(), ai_gateway.EvaluationTypeListParams{
    AccountID: cloudflare.F("0d37909e38d3e99c29fa2cd343ac421a"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Returns a list of Evaluators

#### Example

```json
{
  "result": [
    {
      "created_at": "2019-08-24T14:15:22Z",
      "description": "string",
      "enable": true,
      "id": "string",
      "mandatory": true,
      "modified_at": "2019-08-24T14:15:22Z",
      "name": "string",
      "type": "string"
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `result` (`aig-config-list-evaluators.response.200.result`; array of object, required)
  - `created_at` (`aig-config-list-evaluators.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `description` (`aig-config-list-evaluators.response.200.result.description`; string, required)
  - `enable` (`aig-config-list-evaluators.response.200.result.enable`; boolean, required)
  - `id` (`aig-config-list-evaluators.response.200.result.id`; string, required)
  - `mandatory` (`aig-config-list-evaluators.response.200.result.mandatory`; boolean, required)
  - `modified_at` (`aig-config-list-evaluators.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`aig-config-list-evaluators.response.200.result.name`; string, required)
  - `type` (`aig-config-list-evaluators.response.200.result.type`; string, required)
- `result_info` (`aig-config-list-evaluators.response.200.result_info`; object, required)
  - `count` (`aig-config-list-evaluators.response.200.result_info.count`; number, required)
  - `page` (`aig-config-list-evaluators.response.200.result_info.page`; number, required)
  - `per_page` (`aig-config-list-evaluators.response.200.result_info.per_page`; number, required)
  - `total_count` (`aig-config-list-evaluators.response.200.result_info.total_count`; number, required)
- `success` (`aig-config-list-evaluators.response.200.success`; boolean, required)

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

- `errors` (`aig-config-list-evaluators.response.400.errors`; array of object, required)
  - `message` (`aig-config-list-evaluators.response.400.errors.message`; string, required)
- `result` (`aig-config-list-evaluators.response.400.result`; object, required)
- `success` (`aig-config-list-evaluators.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/evaluation-types/methods/list/index.md
