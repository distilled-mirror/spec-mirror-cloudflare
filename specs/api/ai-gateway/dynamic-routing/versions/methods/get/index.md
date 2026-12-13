---
title: "Get a dynamic route version"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a dynamic route version

Path: API Reference › AI Gateway › Dynamic Routing › Versions

`GET /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}/versions/{version_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}/versions/{version_id}`

Retrieves a saved version of a dynamic route, including its routing elements.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-get-gateway-dynamic-route-version.path.account_id`; string, required)
  - example: `"0d37909e38d3e99c29fa2cd343ac421a"`
- `gateway_id` (`aig-config-get-gateway-dynamic-route-version.path.gateway_id`; string, required)
  - example: `"54442216"`
- `id` (`aig-config-get-gateway-dynamic-route-version.path.id`; string, required)
  - example: `"54442216"`
- `version_id` (`aig-config-get-gateway-dynamic-route-version.path.version_id`; string, required)
  - example: `"54442216"`

## Code samples

### cf CLI

```cf
cf ai-gateway dynamic-routing versions get <version-id> \
    --gateway-id <gateway-id> \
    --id <id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/routes/$ID/versions/$VERSION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiGateway.dynamicRouting.getVersion('54442216', {
  account_id: '0d37909e38d3e99c29fa2cd343ac421a',
  gateway_id: '54442216',
  id: '54442216',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ai_gateway.dynamic_routing.get_version(
    version_id="54442216",
    account_id="0d37909e38d3e99c29fa2cd343ac421a",
    gateway_id="54442216",
    id="54442216",
)
print(response.id)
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
  response, err := client.AIGateway.DynamicRouting.GetVersion(
    context.TODO(),
    "54442216",
    "54442216",
    "54442216",
    ai_gateway.DynamicRoutingGetVersionParams{
      AccountID: cloudflare.F("0d37909e38d3e99c29fa2cd343ac421a"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Success

#### Example

```json
{
  "result": {
    "active": "true",
    "created_at": "string",
    "data": "string",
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
    "is_valid": true,
    "modified_at": "2019-08-24T14:15:22Z",
    "name": "string",
    "version_id": "string"
  },
  "success": true
}
```

- `result` (`aig-config-get-gateway-dynamic-route-version.response.200.result`; object, required)
  - `active` (`aig-config-get-gateway-dynamic-route-version.response.200.result.active`; string, required)
    - one of `"true"`, `"false"`
  - `created_at` (`aig-config-get-gateway-dynamic-route-version.response.200.result.created_at`; string, required)
  - `data` (`aig-config-get-gateway-dynamic-route-version.response.200.result.data`; string, required)
  - `elements` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements`; array\<one of\>, required)
    - every option has:
      - `id` (`<option>.id`; string, required)
    - one of the following, each adding:
      - `object` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.1`)
        - `outputs` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.1.outputs`; object, required)
          - `next` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.1.outputs.next`; object, required)
            - `elementId` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.1.outputs.next.elementId`; string, required)
        - `type` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.1.type`; string, required)
          - one of `"start"`
      - `object` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.2`)
        - `outputs` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.2.outputs`; object, required)
          - `false` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.2.outputs.false`; object, required)
            - `elementId` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.2.outputs.false.elementId`; string, required)
          - `true` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.2.outputs.true`; object, required)
            - `elementId` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.2.outputs.true.elementId`; string, required)
        - `properties` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.2.properties`; object, required)
          - `conditions` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.2.properties.conditions`; object, optional)
        - `type` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.2.type`; string, required)
          - one of `"conditional"`
      - `object` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.3`)
        - `outputs` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.3.outputs`; map of object, required)
        - `type` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.3.type`; string, required)
          - one of `"percentage"`
      - `object` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.4`)
        - `outputs` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.4.outputs`; object, required)
          - `fallback` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.4.outputs.fallback`; object, required)
            - `elementId` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.4.outputs.fallback.elementId`; string, required)
          - `success` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.4.outputs.success`; object, required)
            - `elementId` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.4.outputs.success.elementId`; string, required)
        - `properties` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.4.properties`; object, required)
          - `key` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.4.properties.key`; string, required)
          - `limit` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.4.properties.limit`; number, required)
          - `limitType` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.4.properties.limitType`; string, required)
            - one of `"count"`, `"cost"`
          - `window` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.4.properties.window`; number, required)
        - `type` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.4.type`; string, required)
          - one of `"rate"`
      - `object` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.5`)
        - `outputs` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.5.outputs`; object, required)
          - `fallback` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.5.outputs.fallback`; object, required)
            - `elementId` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.5.outputs.fallback.elementId`; string, required)
          - `success` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.5.outputs.success`; object, required)
            - `elementId` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.5.outputs.success.elementId`; string, required)
        - `properties` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.5.properties`; object, required)
          - `model` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.5.properties.model`; string, required)
          - `provider` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.5.properties.provider`; string, required)
          - `retries` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.5.properties.retries`; number, required)
          - `timeout` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.5.properties.timeout`; number, required)
        - `type` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.5.type`; string, required)
          - one of `"model"`
      - `object` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.6`)
        - `outputs` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.6.outputs`; map of object, required)
        - `type` (`aig-config-get-gateway-dynamic-route-version.response.200.result.elements.6.type`; string, required)
          - one of `"end"`
  - `gateway_id` (`aig-config-get-gateway-dynamic-route-version.response.200.result.gateway_id`; string, required)
  - `id` (`aig-config-get-gateway-dynamic-route-version.response.200.result.id`; string, required)
  - `modified_at` (`aig-config-get-gateway-dynamic-route-version.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`aig-config-get-gateway-dynamic-route-version.response.200.result.name`; string, required)
    - minLength: `1`
  - `version_id` (`aig-config-get-gateway-dynamic-route-version.response.200.result.version_id`; string, required)
  - `is_valid` (`aig-config-get-gateway-dynamic-route-version.response.200.result.is_valid`; boolean, optional)
- `success` (`aig-config-get-gateway-dynamic-route-version.response.200.success`; boolean, required)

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

- `errors` (`aig-config-get-gateway-dynamic-route-version.response.400.errors`; array of object, required)
  - `message` (`aig-config-get-gateway-dynamic-route-version.response.400.errors.message`; string, required)
- `result` (`aig-config-get-gateway-dynamic-route-version.response.400.result`; object, required)
- `success` (`aig-config-get-gateway-dynamic-route-version.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/dynamic-routing/versions/methods/get/index.md
