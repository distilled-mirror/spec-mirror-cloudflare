---
title: "List dynamic route versions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List dynamic route versions

Path: API Reference › AI Gateway › Dynamic Routing › Versions

`GET /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}/versions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}/versions`

Lists the saved versions of a dynamic route.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-list-gateway-dynamic-route-versions.path.account_id`; string, required)
  - example: `"0d37909e38d3e99c29fa2cd343ac421a"`
- `gateway_id` (`aig-config-list-gateway-dynamic-route-versions.path.gateway_id`; string, required)
  - example: `"54442216"`
- `id` (`aig-config-list-gateway-dynamic-route-versions.path.id`; string, required)
  - example: `"54442216"`

## Query parameters

- `page` (`aig-config-list-gateway-dynamic-route-versions.query.page`; integer, optional) — Page number
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`aig-config-list-gateway-dynamic-route-versions.query.per_page`; integer, optional) — Number of versions per page
  - maximum: `100` · minimum: `1` · default: `20` · example: `20`

## Code samples

### cf CLI

```cf
cf ai-gateway dynamic-routing versions list \
    --gateway-id <gateway-id> \
    --id <id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/routes/$ID/versions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiGateway.dynamicRouting.listVersions('54442216', {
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
response = client.ai_gateway.dynamic_routing.list_versions(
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
  response, err := client.AIGateway.DynamicRouting.ListVersions(
    context.TODO(),
    "54442216",
    "54442216",
    ai_gateway.DynamicRoutingListVersionsParams{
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
    "order_by": "string",
    "order_by_direction": "string",
    "page": 0,
    "per_page": 0,
    "versions": [
      {
        "active": "true",
        "created_at": "string",
        "data": "string",
        "is_valid": true,
        "version_id": "string"
      }
    ]
  },
  "success": true
}
```

- `data` (`aig-config-list-gateway-dynamic-route-versions.response.200.data`; object, required)
  - `order_by` (`aig-config-list-gateway-dynamic-route-versions.response.200.data.order_by`; string, required)
  - `order_by_direction` (`aig-config-list-gateway-dynamic-route-versions.response.200.data.order_by_direction`; string, required)
  - `page` (`aig-config-list-gateway-dynamic-route-versions.response.200.data.page`; number, required)
  - `per_page` (`aig-config-list-gateway-dynamic-route-versions.response.200.data.per_page`; number, required)
  - `versions` (`aig-config-list-gateway-dynamic-route-versions.response.200.data.versions`; array of object, required)
    - `active` (`aig-config-list-gateway-dynamic-route-versions.response.200.data.versions.active`; string, required)
      - one of `"true"`, `"false"`
    - `created_at` (`aig-config-list-gateway-dynamic-route-versions.response.200.data.versions.created_at`; string, required)
    - `data` (`aig-config-list-gateway-dynamic-route-versions.response.200.data.versions.data`; string, required)
    - `version_id` (`aig-config-list-gateway-dynamic-route-versions.response.200.data.versions.version_id`; string, required)
    - `is_valid` (`aig-config-list-gateway-dynamic-route-versions.response.200.data.versions.is_valid`; boolean, optional)
- `success` (`aig-config-list-gateway-dynamic-route-versions.response.200.success`; boolean, required)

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

- `errors` (`aig-config-list-gateway-dynamic-route-versions.response.400.errors`; array of object, required)
  - `message` (`aig-config-list-gateway-dynamic-route-versions.response.400.errors.message`; string, required)
- `result` (`aig-config-list-gateway-dynamic-route-versions.response.400.result`; object, required)
- `success` (`aig-config-list-gateway-dynamic-route-versions.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/dynamic-routing/versions/methods/list/index.md
