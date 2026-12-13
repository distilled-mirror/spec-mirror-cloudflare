---
title: "Delete web or API operations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete web or API operations

Path: API Reference › Web Assets › Operations

`DELETE /zones/{zone_id}/api_gateway/operations`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/operations`

Deletes multiple web or API operations from endpoint management in one request.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-endpoint-management-delete-multiple-operations.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Request body

_Required._

- `operation_id` (`api-shield-endpoint-management-delete-multiple-operations.operation_id`; string, required) — UUID.
  - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Example request

```json
[
  {
    "operation_id": "b17c8043-99a0-4202-b7d9-8f7cdbee02cd"
  },
  {
    "operation_id": "3818d821-5901-4147-a474-f5f5aec1d54e"
  }
]
```

## Code samples

### cf CLI

```cf
cf web-assets operations bulk-delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/operations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"operation_id":"b17c8043-99a0-4202-b7d9-8f7cdbee02cd"},{"operation_id":"3818d821-5901-4147-a474-f5f5aec1d54e"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.apiGateway.operations.bulkDelete({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.api_gateway.operations.bulk_delete(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.errors)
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
  response, err := client.APIGateway.Operations.BulkDelete(context.TODO(), api_gateway.OperationBulkDeleteParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Errors)
}

```

## Responses

### 200

Delete multiple operations response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`api-shield-endpoint-management-delete-multiple-operations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-endpoint-management-delete-multiple-operations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-endpoint-management-delete-multiple-operations.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-endpoint-management-delete-multiple-operations.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-endpoint-management-delete-multiple-operations.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-endpoint-management-delete-multiple-operations.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-endpoint-management-delete-multiple-operations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-endpoint-management-delete-multiple-operations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-endpoint-management-delete-multiple-operations.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-endpoint-management-delete-multiple-operations.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-endpoint-management-delete-multiple-operations.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-endpoint-management-delete-multiple-operations.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-endpoint-management-delete-multiple-operations.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete multiple operations response failure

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

- `errors` (`api-shield-endpoint-management-delete-multiple-operations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-endpoint-management-delete-multiple-operations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-endpoint-management-delete-multiple-operations.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-endpoint-management-delete-multiple-operations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web-assets/operations/methods/bulk-delete/index.md
