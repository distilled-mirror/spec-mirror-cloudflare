---
title: "Delete a web or API operation"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a web or API operation

Path: API Reference › Web Assets › Operations

`DELETE /zones/{zone_id}/api_gateway/operations/{operation_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/operations/{operation_id}`

Deletes a web or API operation from endpoint management so its feature configuration is no longer tracked.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-endpoint-management-delete-an-operation.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `operation_id` (`api-shield-endpoint-management-delete-an-operation.path.operation_id`; string, required) — Identifier for the operation
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf web-assets operations delete <operation-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/operations/$OPERATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const operation = await client.apiGateway.operations.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(operation.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
operation = client.api_gateway.operations.delete(
    operation_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(operation.errors)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/api_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  operation, err := client.APIGateway.Operations.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    api_gateway.OperationDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", operation.Errors)
}

```

### Terraform

```terraform
resource "cloudflare_api_shield_operation" "example_api_shield_operation" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  endpoint = "/api/v1/users/{var1}"
  host = "www.example.com"
  method = "GET"
}

# Import an existing cloudflare_api_shield_operation:
# terraform import cloudflare_api_shield_operation.example '<zone_id>/<operation_id>'
```

## Responses

### 200

Delete an operation response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`api-shield-endpoint-management-delete-an-operation.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-endpoint-management-delete-an-operation.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-endpoint-management-delete-an-operation.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-endpoint-management-delete-an-operation.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-endpoint-management-delete-an-operation.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-endpoint-management-delete-an-operation.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-endpoint-management-delete-an-operation.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-endpoint-management-delete-an-operation.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-endpoint-management-delete-an-operation.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-endpoint-management-delete-an-operation.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-endpoint-management-delete-an-operation.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-endpoint-management-delete-an-operation.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-endpoint-management-delete-an-operation.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete an operation response failure

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`api-shield-endpoint-management-delete-an-operation.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-endpoint-management-delete-an-operation.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-endpoint-management-delete-an-operation.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-endpoint-management-delete-an-operation.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web-assets/operations/methods/delete/index.md
