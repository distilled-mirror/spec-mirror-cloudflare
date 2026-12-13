---
title: "List dynamic routes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List dynamic routes

Path: API Reference › AI Gateway › Dynamic Routing

`GET /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes`

Lists the dynamic routes configured on an AI Gateway.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-list-gateway-dynamic-routes.path.account_id`; string, required)
  - example: `"0d37909e38d3e99c29fa2cd343ac421a"`
- `gateway_id` (`aig-config-list-gateway-dynamic-routes.path.gateway_id`; string, required)
  - example: `"54442216"`

## Query parameters

- `page` (`aig-config-list-gateway-dynamic-routes.query.page`; integer, optional) — Page number
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`aig-config-list-gateway-dynamic-routes.query.per_page`; integer, optional) — Number of routes per page
  - maximum: `100` · minimum: `1` · default: `20` · example: `20`

## Code samples

### cf CLI

```cf
cf ai-gateway dynamic-routing list \
    --gateway-id <gateway-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/routes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dynamicRoutings = await client.aiGateway.dynamicRouting.list('54442216', {
  account_id: '0d37909e38d3e99c29fa2cd343ac421a',
});

console.log(dynamicRoutings.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dynamic_routings = client.ai_gateway.dynamic_routing.list(
    gateway_id="54442216",
    account_id="0d37909e38d3e99c29fa2cd343ac421a",
)
print(dynamic_routings.data)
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
  dynamicRoutings, err := client.AIGateway.DynamicRouting.List(
    context.TODO(),
    "54442216",
    ai_gateway.DynamicRoutingListParams{
      AccountID: cloudflare.F("0d37909e38d3e99c29fa2cd343ac421a"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dynamicRoutings.Data)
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
    "routes": [
      {
        "account_tag": "string",
        "created_at": "2019-08-24T14:15:22Z",
        "deployment": {
          "created_at": "string",
          "deployment_id": "string",
          "version_id": "string"
        },
        "elements": [
          {
            "id": "string",
            "outputs": {
              "next": {}
            },
            "type": "start"
          }
        ],
        "gateway_id": "string",
        "id": "string",
        "modified_at": "2019-08-24T14:15:22Z",
        "name": "string",
        "version": {
          "active": "true",
          "created_at": "string",
          "data": "string",
          "is_valid": true,
          "version_id": "string"
        }
      }
    ]
  },
  "success": true
}
```

- `data` (`aig-config-list-gateway-dynamic-routes.response.200.data`; object, required)
  - `order_by` (`aig-config-list-gateway-dynamic-routes.response.200.data.order_by`; string, required)
  - `order_by_direction` (`aig-config-list-gateway-dynamic-routes.response.200.data.order_by_direction`; string, required)
  - `page` (`aig-config-list-gateway-dynamic-routes.response.200.data.page`; number, required)
  - `per_page` (`aig-config-list-gateway-dynamic-routes.response.200.data.per_page`; number, required)
  - `routes` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes`; array of object, required)
    - `account_tag` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.account_tag`; string, required)
    - `created_at` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.created_at`; string, required)
      - format: `date-time`
    - `deployment` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.deployment`; object, required)
      - `created_at` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.deployment.created_at`; string, required)
      - `deployment_id` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.deployment.deployment_id`; string, required)
      - `version_id` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.deployment.version_id`; string, required)
    - `elements` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements`; array\<one of\>, required)
      - every option has:
        - `id` (`<option>.id`; string, required)
      - one of the following, each adding:
        - `object` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.1`)
          - `outputs` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.1.outputs`; object, required)
            - `next` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.1.outputs.next`; object, required)
              - `elementId` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.1.outputs.next.elementId`; string, required)
          - `type` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.1.type`; string, required)
            - one of `"start"`
        - `object` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.2`)
          - `outputs` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.2.outputs`; object, required)
            - `false` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.2.outputs.false`; object, required)
              - `elementId` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.2.outputs.false.elementId`; string, required)
            - `true` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.2.outputs.true`; object, required)
              - `elementId` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.2.outputs.true.elementId`; string, required)
          - `properties` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.2.properties`; object, required)
            - `conditions` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.2.properties.conditions`; object, optional)
          - `type` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.2.type`; string, required)
            - one of `"conditional"`
        - `object` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.3`)
          - `outputs` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.3.outputs`; map of object, required)
          - `type` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.3.type`; string, required)
            - one of `"percentage"`
        - `object` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.4`)
          - `outputs` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.4.outputs`; object, required)
            - `fallback` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.4.outputs.fallback`; object, required)
              - `elementId` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.4.outputs.fallback.elementId`; string, required)
            - `success` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.4.outputs.success`; object, required)
              - `elementId` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.4.outputs.success.elementId`; string, required)
          - `properties` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.4.properties`; object, required)
            - `key` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.4.properties.key`; string, required)
            - `limit` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.4.properties.limit`; number, required)
            - `limitType` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.4.properties.limitType`; string, required)
              - one of `"count"`, `"cost"`
            - `window` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.4.properties.window`; number, required)
          - `type` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.4.type`; string, required)
            - one of `"rate"`
        - `object` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.5`)
          - `outputs` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.5.outputs`; object, required)
            - `fallback` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.5.outputs.fallback`; object, required)
              - `elementId` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.5.outputs.fallback.elementId`; string, required)
            - `success` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.5.outputs.success`; object, required)
              - `elementId` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.5.outputs.success.elementId`; string, required)
          - `properties` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.5.properties`; object, required)
            - `model` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.5.properties.model`; string, required)
            - `provider` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.5.properties.provider`; string, required)
            - `retries` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.5.properties.retries`; number, required)
            - `timeout` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.5.properties.timeout`; number, required)
          - `type` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.5.type`; string, required)
            - one of `"model"`
        - `object` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.6`)
          - `outputs` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.6.outputs`; map of object, required)
          - `type` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.elements.6.type`; string, required)
            - one of `"end"`
    - `gateway_id` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.gateway_id`; string, required)
    - `id` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.id`; string, required)
    - `modified_at` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.modified_at`; string, required)
      - format: `date-time`
    - `name` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.name`; string, required)
      - minLength: `1`
    - `version` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.version`; object, required)
      - `active` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.version.active`; string, required)
        - one of `"true"`, `"false"`
      - `created_at` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.version.created_at`; string, required)
      - `data` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.version.data`; string, required)
      - `version_id` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.version.version_id`; string, required)
      - `is_valid` (`aig-config-list-gateway-dynamic-routes.response.200.data.routes.version.is_valid`; boolean, optional)
- `success` (`aig-config-list-gateway-dynamic-routes.response.200.success`; boolean, required)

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

- `errors` (`aig-config-list-gateway-dynamic-routes.response.400.errors`; array of object, required)
  - `message` (`aig-config-list-gateway-dynamic-routes.response.400.errors.message`; string, required)
- `result` (`aig-config-list-gateway-dynamic-routes.response.400.result`; object, required)
- `success` (`aig-config-list-gateway-dynamic-routes.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/dynamic-routing/methods/list/index.md
