---
title: "Create a dynamic route"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a dynamic route

Path: API Reference › AI Gateway › Dynamic Routing

`POST /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes`

Creates a dynamic route on an AI Gateway from the specified routing elements. Clients call the route by using `dynamic/{name}` as the model name.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-post-gateway-dynamic-route.path.account_id`; string, required)
  - example: `"0d37909e38d3e99c29fa2cd343ac421a"`
- `gateway_id` (`aig-config-post-gateway-dynamic-route.path.gateway_id`; string, required)
  - example: `"54442216"`

## Request body

- `elements` (`aig-config-post-gateway-dynamic-route.elements`; array\<one of\>, required)
  - every option has:
    - `id` (`<option>.id`; string, required)
  - one of the following, each adding:
    - `object` (`aig-config-post-gateway-dynamic-route.elements.1`)
      - `outputs` (`aig-config-post-gateway-dynamic-route.elements.1.outputs`; object, required)
        - `next` (`aig-config-post-gateway-dynamic-route.elements.1.outputs.next`; object, required)
          - `elementId` (`aig-config-post-gateway-dynamic-route.elements.1.outputs.next.elementId`; string, required)
      - `type` (`aig-config-post-gateway-dynamic-route.elements.1.type`; string, required)
        - one of `"start"`
    - `object` (`aig-config-post-gateway-dynamic-route.elements.2`)
      - `outputs` (`aig-config-post-gateway-dynamic-route.elements.2.outputs`; object, required)
        - `false` (`aig-config-post-gateway-dynamic-route.elements.2.outputs.false`; object, required)
          - `elementId` (`aig-config-post-gateway-dynamic-route.elements.2.outputs.false.elementId`; string, required)
        - `true` (`aig-config-post-gateway-dynamic-route.elements.2.outputs.true`; object, required)
          - `elementId` (`aig-config-post-gateway-dynamic-route.elements.2.outputs.true.elementId`; string, required)
      - `properties` (`aig-config-post-gateway-dynamic-route.elements.2.properties`; object, required)
        - `conditions` (`aig-config-post-gateway-dynamic-route.elements.2.properties.conditions`; object, optional)
      - `type` (`aig-config-post-gateway-dynamic-route.elements.2.type`; string, required)
        - one of `"conditional"`
    - `object` (`aig-config-post-gateway-dynamic-route.elements.3`)
      - `outputs` (`aig-config-post-gateway-dynamic-route.elements.3.outputs`; map of object, required)
      - `type` (`aig-config-post-gateway-dynamic-route.elements.3.type`; string, required)
        - one of `"percentage"`
    - `object` (`aig-config-post-gateway-dynamic-route.elements.4`)
      - `outputs` (`aig-config-post-gateway-dynamic-route.elements.4.outputs`; object, required)
        - `fallback` (`aig-config-post-gateway-dynamic-route.elements.4.outputs.fallback`; object, required)
          - `elementId` (`aig-config-post-gateway-dynamic-route.elements.4.outputs.fallback.elementId`; string, required)
        - `success` (`aig-config-post-gateway-dynamic-route.elements.4.outputs.success`; object, required)
          - `elementId` (`aig-config-post-gateway-dynamic-route.elements.4.outputs.success.elementId`; string, required)
      - `properties` (`aig-config-post-gateway-dynamic-route.elements.4.properties`; object, required)
        - `key` (`aig-config-post-gateway-dynamic-route.elements.4.properties.key`; string, required)
        - `limit` (`aig-config-post-gateway-dynamic-route.elements.4.properties.limit`; number, required)
        - `limitType` (`aig-config-post-gateway-dynamic-route.elements.4.properties.limitType`; string, required)
          - one of `"count"`, `"cost"`
        - `window` (`aig-config-post-gateway-dynamic-route.elements.4.properties.window`; number, required)
      - `type` (`aig-config-post-gateway-dynamic-route.elements.4.type`; string, required)
        - one of `"rate"`
    - `object` (`aig-config-post-gateway-dynamic-route.elements.5`)
      - `outputs` (`aig-config-post-gateway-dynamic-route.elements.5.outputs`; object, required)
        - `fallback` (`aig-config-post-gateway-dynamic-route.elements.5.outputs.fallback`; object, required)
          - `elementId` (`aig-config-post-gateway-dynamic-route.elements.5.outputs.fallback.elementId`; string, required)
        - `success` (`aig-config-post-gateway-dynamic-route.elements.5.outputs.success`; object, required)
          - `elementId` (`aig-config-post-gateway-dynamic-route.elements.5.outputs.success.elementId`; string, required)
      - `properties` (`aig-config-post-gateway-dynamic-route.elements.5.properties`; object, required)
        - `model` (`aig-config-post-gateway-dynamic-route.elements.5.properties.model`; string, required)
        - `provider` (`aig-config-post-gateway-dynamic-route.elements.5.properties.provider`; string, required)
        - `retries` (`aig-config-post-gateway-dynamic-route.elements.5.properties.retries`; number, required)
        - `timeout` (`aig-config-post-gateway-dynamic-route.elements.5.properties.timeout`; number, required)
      - `type` (`aig-config-post-gateway-dynamic-route.elements.5.type`; string, required)
        - one of `"model"`
    - `object` (`aig-config-post-gateway-dynamic-route.elements.6`)
      - `outputs` (`aig-config-post-gateway-dynamic-route.elements.6.outputs`; map of object, required)
      - `type` (`aig-config-post-gateway-dynamic-route.elements.6.type`; string, required)
        - one of `"end"`
- `name` (`aig-config-post-gateway-dynamic-route.name`; string, required)
  - minLength: `1`

## Example request

```json
{
  "elements": [
    {
      "id": "string",
      "outputs": {
        "next": {
          "elementId": "string"
        }
      },
      "type": "start"
    }
  ],
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf ai-gateway dynamic-routing create <gateway-id> \
    --elements <elements> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/routes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"elements":[{"id":"<id>","outputs":{"next":{"elementId":"<elementId>"}},"type":"start"}],"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dynamicRouting = await client.aiGateway.dynamicRouting.create('54442216', {
  account_id: '0d37909e38d3e99c29fa2cd343ac421a',
  elements: [
    {
      id: 'id',
      outputs: { next: { elementId: 'elementId' } },
      type: 'start',
    },
  ],
  name: 'x',
});

console.log(dynamicRouting.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dynamic_routing = client.ai_gateway.dynamic_routing.create(
    gateway_id="54442216",
    account_id="0d37909e38d3e99c29fa2cd343ac421a",
    elements=[{
        "id": "id",
        "outputs": {
            "next": {
                "element_id": "elementId"
            }
        },
        "type": "start",
    }],
    name="x",
)
print(dynamic_routing.id)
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
  dynamicRouting, err := client.AIGateway.DynamicRouting.New(
    context.TODO(),
    "54442216",
    ai_gateway.DynamicRoutingNewParams{
      AccountID: cloudflare.F("0d37909e38d3e99c29fa2cd343ac421a"),
      Elements: cloudflare.F([]ai_gateway.DynamicRoutingNewParamsElementUnion{ai_gateway.DynamicRoutingNewParamsElementsObject{
        ID: cloudflare.F("id"),
        Outputs: cloudflare.F(ai_gateway.DynamicRoutingNewParamsElementsObjectOutputs{
          Next: cloudflare.F(ai_gateway.DynamicRoutingNewParamsElementsObjectOutputsNext{
            ElementID: cloudflare.F("elementId"),
          }),
        }),
        Type: cloudflare.F(ai_gateway.DynamicRoutingNewParamsElementsObjectTypeStart),
      }}),
      Name: cloudflare.F("x"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dynamicRouting.ID)
}

```

### Terraform

```terraform
resource "cloudflare_ai_gateway_dynamic_routing" "example_ai_gateway_dynamic_routing" {
  account_id = "0d37909e38d3e99c29fa2cd343ac421a"
  gateway_id = "54442216"
  elements = [{
    id = "id"
    outputs = {
      next = {
        element_id = "elementId"
      }
    }
    type = "start"
  }]
  name = "x"
}

# Import an existing cloudflare_ai_gateway_dynamic_routing:
# terraform import cloudflare_ai_gateway_dynamic_routing.example '<account_id>/<gateway_id>/<id>'
```

## Responses

### 200

Success

#### Example

```json
{
  "result": {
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
          "next": {
            "elementId": "string"
          }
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
  },
  "success": true
}
```

- `result` (`aig-config-post-gateway-dynamic-route.response.200.result`; object, required)
  - `created_at` (`aig-config-post-gateway-dynamic-route.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `deployment` (`aig-config-post-gateway-dynamic-route.response.200.result.deployment`; object, required)
    - `created_at` (`aig-config-post-gateway-dynamic-route.response.200.result.deployment.created_at`; string, required)
    - `deployment_id` (`aig-config-post-gateway-dynamic-route.response.200.result.deployment.deployment_id`; string, required)
    - `version_id` (`aig-config-post-gateway-dynamic-route.response.200.result.deployment.version_id`; string, required)
  - `elements` (`aig-config-post-gateway-dynamic-route.response.200.result.elements`; array\<one of\>, required)
    - every option has:
      - `id` (`<option>.id`; string, required)
    - one of the following, each adding:
      - `object` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.1`)
        - `outputs` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.1.outputs`; object, required)
          - `next` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.1.outputs.next`; object, required)
            - `elementId` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.1.outputs.next.elementId`; string, required)
        - `type` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.1.type`; string, required)
          - one of `"start"`
      - `object` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.2`)
        - `outputs` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.2.outputs`; object, required)
          - `false` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.2.outputs.false`; object, required)
            - `elementId` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.2.outputs.false.elementId`; string, required)
          - `true` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.2.outputs.true`; object, required)
            - `elementId` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.2.outputs.true.elementId`; string, required)
        - `properties` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.2.properties`; object, required)
          - `conditions` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.2.properties.conditions`; object, optional)
        - `type` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.2.type`; string, required)
          - one of `"conditional"`
      - `object` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.3`)
        - `outputs` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.3.outputs`; map of object, required)
        - `type` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.3.type`; string, required)
          - one of `"percentage"`
      - `object` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.4`)
        - `outputs` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.4.outputs`; object, required)
          - `fallback` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.4.outputs.fallback`; object, required)
            - `elementId` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.4.outputs.fallback.elementId`; string, required)
          - `success` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.4.outputs.success`; object, required)
            - `elementId` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.4.outputs.success.elementId`; string, required)
        - `properties` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.4.properties`; object, required)
          - `key` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.4.properties.key`; string, required)
          - `limit` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.4.properties.limit`; number, required)
          - `limitType` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.4.properties.limitType`; string, required)
            - one of `"count"`, `"cost"`
          - `window` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.4.properties.window`; number, required)
        - `type` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.4.type`; string, required)
          - one of `"rate"`
      - `object` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.5`)
        - `outputs` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.5.outputs`; object, required)
          - `fallback` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.5.outputs.fallback`; object, required)
            - `elementId` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.5.outputs.fallback.elementId`; string, required)
          - `success` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.5.outputs.success`; object, required)
            - `elementId` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.5.outputs.success.elementId`; string, required)
        - `properties` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.5.properties`; object, required)
          - `model` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.5.properties.model`; string, required)
          - `provider` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.5.properties.provider`; string, required)
          - `retries` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.5.properties.retries`; number, required)
          - `timeout` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.5.properties.timeout`; number, required)
        - `type` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.5.type`; string, required)
          - one of `"model"`
      - `object` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.6`)
        - `outputs` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.6.outputs`; map of object, required)
        - `type` (`aig-config-post-gateway-dynamic-route.response.200.result.elements.6.type`; string, required)
          - one of `"end"`
  - `gateway_id` (`aig-config-post-gateway-dynamic-route.response.200.result.gateway_id`; string, required)
  - `id` (`aig-config-post-gateway-dynamic-route.response.200.result.id`; string, required)
  - `modified_at` (`aig-config-post-gateway-dynamic-route.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`aig-config-post-gateway-dynamic-route.response.200.result.name`; string, required)
    - minLength: `1`
  - `version` (`aig-config-post-gateway-dynamic-route.response.200.result.version`; object, required)
    - `active` (`aig-config-post-gateway-dynamic-route.response.200.result.version.active`; string, required)
      - one of `"true"`, `"false"`
    - `created_at` (`aig-config-post-gateway-dynamic-route.response.200.result.version.created_at`; string, required)
    - `data` (`aig-config-post-gateway-dynamic-route.response.200.result.version.data`; string, required)
    - `version_id` (`aig-config-post-gateway-dynamic-route.response.200.result.version.version_id`; string, required)
    - `is_valid` (`aig-config-post-gateway-dynamic-route.response.200.result.version.is_valid`; boolean, optional)
- `success` (`aig-config-post-gateway-dynamic-route.response.200.success`; boolean, required)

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

- `errors` (`aig-config-post-gateway-dynamic-route.response.400.errors`; array of object, required)
  - `message` (`aig-config-post-gateway-dynamic-route.response.400.errors.message`; string, required)
- `result` (`aig-config-post-gateway-dynamic-route.response.400.result`; object, required)
- `success` (`aig-config-post-gateway-dynamic-route.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/dynamic-routing/methods/create/index.md
