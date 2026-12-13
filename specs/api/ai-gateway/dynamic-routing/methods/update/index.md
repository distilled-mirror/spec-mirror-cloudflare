---
title: "Rename a dynamic route"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Rename a dynamic route

Path: API Reference › AI Gateway › Dynamic Routing

`PATCH /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}`

Updates the name of a dynamic route. To change routing behaviour, create and deploy a new version.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-update-gateway-dynamic-route.path.account_id`; string, required)
  - example: `"0d37909e38d3e99c29fa2cd343ac421a"`
- `gateway_id` (`aig-config-update-gateway-dynamic-route.path.gateway_id`; string, required)
  - example: `"54442216"`
- `id` (`aig-config-update-gateway-dynamic-route.path.id`; string, required)
  - example: `"54442216"`

## Request body

- `name` (`aig-config-update-gateway-dynamic-route.name`; string, required)
  - minLength: `1` · example: `"Route Name"`

## Example request

```json
{
  "name": "Route Name"
}
```

## Code samples

### cf CLI

```cf
cf ai-gateway dynamic-routing update <id> \
    --gateway-id <gateway-id> \
    --name <name>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/routes/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Route Name"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dynamicRouting = await client.aiGateway.dynamicRouting.update('54442216', {
  account_id: '0d37909e38d3e99c29fa2cd343ac421a',
  gateway_id: '54442216',
  name: 'Route Name',
});

console.log(dynamicRouting.route);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dynamic_routing = client.ai_gateway.dynamic_routing.update(
    id="54442216",
    account_id="0d37909e38d3e99c29fa2cd343ac421a",
    gateway_id="54442216",
    name="Route Name",
)
print(dynamic_routing.route)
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
  dynamicRouting, err := client.AIGateway.DynamicRouting.Update(
    context.TODO(),
    "54442216",
    "54442216",
    ai_gateway.DynamicRoutingUpdateParams{
      AccountID: cloudflare.F("0d37909e38d3e99c29fa2cd343ac421a"),
      Name: cloudflare.F("Route Name"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dynamicRouting.Route)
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
  "route": {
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

- `route` (`aig-config-update-gateway-dynamic-route.response.200.route`; object, required)
  - `account_tag` (`aig-config-update-gateway-dynamic-route.response.200.route.account_tag`; string, required)
  - `created_at` (`aig-config-update-gateway-dynamic-route.response.200.route.created_at`; string, required)
    - format: `date-time`
  - `deployment` (`aig-config-update-gateway-dynamic-route.response.200.route.deployment`; object, required)
    - `created_at` (`aig-config-update-gateway-dynamic-route.response.200.route.deployment.created_at`; string, required)
    - `deployment_id` (`aig-config-update-gateway-dynamic-route.response.200.route.deployment.deployment_id`; string, required)
    - `version_id` (`aig-config-update-gateway-dynamic-route.response.200.route.deployment.version_id`; string, required)
  - `elements` (`aig-config-update-gateway-dynamic-route.response.200.route.elements`; array\<one of\>, required)
    - every option has:
      - `id` (`<option>.id`; string, required)
    - one of the following, each adding:
      - `object` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.1`)
        - `outputs` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.1.outputs`; object, required)
          - `next` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.1.outputs.next`; object, required)
            - `elementId` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.1.outputs.next.elementId`; string, required)
        - `type` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.1.type`; string, required)
          - one of `"start"`
      - `object` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.2`)
        - `outputs` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.2.outputs`; object, required)
          - `false` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.2.outputs.false`; object, required)
            - `elementId` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.2.outputs.false.elementId`; string, required)
          - `true` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.2.outputs.true`; object, required)
            - `elementId` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.2.outputs.true.elementId`; string, required)
        - `properties` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.2.properties`; object, required)
          - `conditions` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.2.properties.conditions`; object, optional)
        - `type` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.2.type`; string, required)
          - one of `"conditional"`
      - `object` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.3`)
        - `outputs` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.3.outputs`; map of object, required)
        - `type` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.3.type`; string, required)
          - one of `"percentage"`
      - `object` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.4`)
        - `outputs` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.4.outputs`; object, required)
          - `fallback` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.4.outputs.fallback`; object, required)
            - `elementId` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.4.outputs.fallback.elementId`; string, required)
          - `success` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.4.outputs.success`; object, required)
            - `elementId` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.4.outputs.success.elementId`; string, required)
        - `properties` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.4.properties`; object, required)
          - `key` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.4.properties.key`; string, required)
          - `limit` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.4.properties.limit`; number, required)
          - `limitType` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.4.properties.limitType`; string, required)
            - one of `"count"`, `"cost"`
          - `window` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.4.properties.window`; number, required)
        - `type` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.4.type`; string, required)
          - one of `"rate"`
      - `object` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.5`)
        - `outputs` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.5.outputs`; object, required)
          - `fallback` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.5.outputs.fallback`; object, required)
            - `elementId` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.5.outputs.fallback.elementId`; string, required)
          - `success` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.5.outputs.success`; object, required)
            - `elementId` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.5.outputs.success.elementId`; string, required)
        - `properties` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.5.properties`; object, required)
          - `model` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.5.properties.model`; string, required)
          - `provider` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.5.properties.provider`; string, required)
          - `retries` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.5.properties.retries`; number, required)
          - `timeout` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.5.properties.timeout`; number, required)
        - `type` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.5.type`; string, required)
          - one of `"model"`
      - `object` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.6`)
        - `outputs` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.6.outputs`; map of object, required)
        - `type` (`aig-config-update-gateway-dynamic-route.response.200.route.elements.6.type`; string, required)
          - one of `"end"`
  - `gateway_id` (`aig-config-update-gateway-dynamic-route.response.200.route.gateway_id`; string, required)
  - `id` (`aig-config-update-gateway-dynamic-route.response.200.route.id`; string, required)
  - `modified_at` (`aig-config-update-gateway-dynamic-route.response.200.route.modified_at`; string, required)
    - format: `date-time`
  - `name` (`aig-config-update-gateway-dynamic-route.response.200.route.name`; string, required)
    - minLength: `1`
  - `version` (`aig-config-update-gateway-dynamic-route.response.200.route.version`; object, required)
    - `active` (`aig-config-update-gateway-dynamic-route.response.200.route.version.active`; string, required)
      - one of `"true"`, `"false"`
    - `created_at` (`aig-config-update-gateway-dynamic-route.response.200.route.version.created_at`; string, required)
    - `data` (`aig-config-update-gateway-dynamic-route.response.200.route.version.data`; string, required)
    - `version_id` (`aig-config-update-gateway-dynamic-route.response.200.route.version.version_id`; string, required)
    - `is_valid` (`aig-config-update-gateway-dynamic-route.response.200.route.version.is_valid`; boolean, optional)
- `success` (`aig-config-update-gateway-dynamic-route.response.200.success`; boolean, required)

### 400

Input Error

#### Example

```json
{
  "route": {
    "account_tag": "string",
    "created_at": "2019-08-24T14:15:22Z",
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
    "name": "string"
  },
  "success": true
}
```

- `route` (`aig-config-update-gateway-dynamic-route.response.400.route`; object, required)
  - `account_tag` (`aig-config-update-gateway-dynamic-route.response.400.route.account_tag`; string, required)
  - `created_at` (`aig-config-update-gateway-dynamic-route.response.400.route.created_at`; string, required)
    - format: `date-time`
  - `elements` (`aig-config-update-gateway-dynamic-route.response.400.route.elements`; array\<one of\>, required)
    - every option has:
      - `id` (`<option>.id`; string, required)
    - one of the following, each adding:
      - `object` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.1`)
        - `outputs` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.1.outputs`; object, required)
          - `next` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.1.outputs.next`; object, required)
            - `elementId` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.1.outputs.next.elementId`; string, required)
        - `type` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.1.type`; string, required)
          - one of `"start"`
      - `object` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.2`)
        - `outputs` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.2.outputs`; object, required)
          - `false` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.2.outputs.false`; object, required)
            - `elementId` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.2.outputs.false.elementId`; string, required)
          - `true` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.2.outputs.true`; object, required)
            - `elementId` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.2.outputs.true.elementId`; string, required)
        - `properties` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.2.properties`; object, required)
          - `conditions` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.2.properties.conditions`; object, optional)
        - `type` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.2.type`; string, required)
          - one of `"conditional"`
      - `object` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.3`)
        - `outputs` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.3.outputs`; map of object, required)
        - `type` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.3.type`; string, required)
          - one of `"percentage"`
      - `object` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.4`)
        - `outputs` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.4.outputs`; object, required)
          - `fallback` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.4.outputs.fallback`; object, required)
            - `elementId` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.4.outputs.fallback.elementId`; string, required)
          - `success` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.4.outputs.success`; object, required)
            - `elementId` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.4.outputs.success.elementId`; string, required)
        - `properties` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.4.properties`; object, required)
          - `key` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.4.properties.key`; string, required)
          - `limit` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.4.properties.limit`; number, required)
          - `limitType` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.4.properties.limitType`; string, required)
            - one of `"count"`, `"cost"`
          - `window` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.4.properties.window`; number, required)
        - `type` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.4.type`; string, required)
          - one of `"rate"`
      - `object` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.5`)
        - `outputs` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.5.outputs`; object, required)
          - `fallback` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.5.outputs.fallback`; object, required)
            - `elementId` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.5.outputs.fallback.elementId`; string, required)
          - `success` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.5.outputs.success`; object, required)
            - `elementId` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.5.outputs.success.elementId`; string, required)
        - `properties` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.5.properties`; object, required)
          - `model` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.5.properties.model`; string, required)
          - `provider` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.5.properties.provider`; string, required)
          - `retries` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.5.properties.retries`; number, required)
          - `timeout` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.5.properties.timeout`; number, required)
        - `type` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.5.type`; string, required)
          - one of `"model"`
      - `object` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.6`)
        - `outputs` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.6.outputs`; map of object, required)
        - `type` (`aig-config-update-gateway-dynamic-route.response.400.route.elements.6.type`; string, required)
          - one of `"end"`
  - `gateway_id` (`aig-config-update-gateway-dynamic-route.response.400.route.gateway_id`; string, required)
  - `id` (`aig-config-update-gateway-dynamic-route.response.400.route.id`; string, required)
  - `modified_at` (`aig-config-update-gateway-dynamic-route.response.400.route.modified_at`; string, required)
    - format: `date-time`
  - `name` (`aig-config-update-gateway-dynamic-route.response.400.route.name`; string, required)
    - minLength: `1`
- `success` (`aig-config-update-gateway-dynamic-route.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/dynamic-routing/methods/update/index.md
