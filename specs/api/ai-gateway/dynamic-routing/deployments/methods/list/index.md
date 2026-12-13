---
title: "List dynamic route deployments"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List dynamic route deployments

Path: API Reference › AI Gateway › Dynamic Routing › Deployments

`GET /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}/deployments`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}/deployments`

Lists the deployment history of a dynamic route.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-list-gateway-dynamic-route-deployments.path.account_id`; string, required)
  - example: `"0d37909e38d3e99c29fa2cd343ac421a"`
- `gateway_id` (`aig-config-list-gateway-dynamic-route-deployments.path.gateway_id`; string, required)
  - example: `"54442216"`
- `id` (`aig-config-list-gateway-dynamic-route-deployments.path.id`; string, required)
  - example: `"54442216"`

## Query parameters

- `page` (`aig-config-list-gateway-dynamic-route-deployments.query.page`; integer, optional) — Page number
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`aig-config-list-gateway-dynamic-route-deployments.query.per_page`; integer, optional) — Number of deployments per page
  - maximum: `100` · minimum: `1` · default: `20` · example: `20`

## Code samples

### cf CLI

```cf
cf ai-gateway dynamic-routing deployments list \
    --gateway-id <gateway-id> \
    --id <id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/routes/$ID/deployments \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiGateway.dynamicRouting.listDeployments('54442216', {
  account_id: '0d37909e38d3e99c29fa2cd343ac421a',
  gateway_id: '54442216',
});

console.log(response.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ai_gateway.dynamic_routing.list_deployments(
    id="54442216",
    account_id="0d37909e38d3e99c29fa2cd343ac421a",
    gateway_id="54442216",
)
print(response.data)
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
  response, err := client.AIGateway.DynamicRouting.ListDeployments(
    context.TODO(),
    "54442216",
    "54442216",
    ai_gateway.DynamicRoutingListDeploymentsParams{
      AccountID: cloudflare.F("0d37909e38d3e99c29fa2cd343ac421a"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Data)
}

```

## Responses

### 200

Success

#### Example

```json
{
  "data": {
    "deployments": [
      {
        "created_at": "string",
        "deployment_id": "string",
        "version_id": "string"
      }
    ],
    "order_by": "string",
    "order_by_direction": "string",
    "page": 0,
    "per_page": 0
  },
  "success": true
}
```

- `data` (`aig-config-list-gateway-dynamic-route-deployments.response.200.data`; object, required)
  - `deployments` (`aig-config-list-gateway-dynamic-route-deployments.response.200.data.deployments`; array of object, required)
    - `created_at` (`aig-config-list-gateway-dynamic-route-deployments.response.200.data.deployments.created_at`; string, required)
    - `deployment_id` (`aig-config-list-gateway-dynamic-route-deployments.response.200.data.deployments.deployment_id`; string, required)
    - `version_id` (`aig-config-list-gateway-dynamic-route-deployments.response.200.data.deployments.version_id`; string, required)
  - `order_by` (`aig-config-list-gateway-dynamic-route-deployments.response.200.data.order_by`; string, required)
  - `order_by_direction` (`aig-config-list-gateway-dynamic-route-deployments.response.200.data.order_by_direction`; string, required)
  - `page` (`aig-config-list-gateway-dynamic-route-deployments.response.200.data.page`; number, required)
  - `per_page` (`aig-config-list-gateway-dynamic-route-deployments.response.200.data.per_page`; number, required)
- `success` (`aig-config-list-gateway-dynamic-route-deployments.response.200.success`; boolean, required)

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

- `errors` (`aig-config-list-gateway-dynamic-route-deployments.response.400.errors`; array of object, required)
  - `message` (`aig-config-list-gateway-dynamic-route-deployments.response.400.errors.message`; string, required)
- `result` (`aig-config-list-gateway-dynamic-route-deployments.response.400.result`; object, required)
- `success` (`aig-config-list-gateway-dynamic-route-deployments.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/dynamic-routing/deployments/methods/list/index.md
