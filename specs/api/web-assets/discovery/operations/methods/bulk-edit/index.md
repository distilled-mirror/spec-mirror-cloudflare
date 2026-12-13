---
title: "Edit discovered web and API operations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit discovered web and API operations

Path: API Reference › Web Assets › Discovery › Operations

`PATCH /zones/{zone_id}/api_gateway/discovery/operations`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/discovery/operations`

Updates the state of one or more discovered web and API operations.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-api-patch-discovered-operations.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Request body

_Required._

Type: `map<object>`

- example: `{"3818d821-5901-4147-a474-f5f5aec1d54e":{"state":"ignored"},"b17c8043-99a0-4202-b7d9-8f7cdbee02cd":{"state":"review"}}`

## Example request

```json
{
  "3818d821-5901-4147-a474-f5f5aec1d54e": {
    "state": "ignored"
  },
  "b17c8043-99a0-4202-b7d9-8f7cdbee02cd": {
    "state": "review"
  }
}
```

## Code samples

### cf CLI

```cf
cf web-assets discovery operations bulk-edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/discovery/operations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"3818d821-5901-4147-a474-f5f5aec1d54e":{"state":"ignored"},"b17c8043-99a0-4202-b7d9-8f7cdbee02cd":{"state":"review"}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.apiGateway.discovery.operations.bulkEdit({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  body: {
    '3818d821-5901-4147-a474-f5f5aec1d54e': {},
    'b17c8043-99a0-4202-b7d9-8f7cdbee02cd': {},
  },
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.api_gateway.discovery.operations.bulk_edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    body={
        "3818d821-5901-4147-a474-f5f5aec1d54e": {},
        "b17c8043-99a0-4202-b7d9-8f7cdbee02cd": {},
    },
)
print(response)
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
  response, err := client.APIGateway.Discovery.Operations.BulkEdit(context.TODO(), api_gateway.DiscoveryOperationBulkEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Body: map[string]api_gateway.DiscoveryOperationBulkEditParamsBody{
    "3818d821-5901-4147-a474-f5f5aec1d54e": api_gateway.DiscoveryOperationBulkEditParamsBody{

    },
    "b17c8043-99a0-4202-b7d9-8f7cdbee02cd": api_gateway.DiscoveryOperationBulkEditParamsBody{

    },
    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Patch discovered operations response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "3818d821-5901-4147-a474-f5f5aec1d54e": {
      "state": "ignored"
    },
    "b17c8043-99a0-4202-b7d9-8f7cdbee02cd": {
      "state": "review"
    }
  }
}
```

- `errors` (`api-shield-api-patch-discovered-operations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-api-patch-discovered-operations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-api-patch-discovered-operations.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-api-patch-discovered-operations.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-api-patch-discovered-operations.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-api-patch-discovered-operations.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-api-patch-discovered-operations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-api-patch-discovered-operations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-api-patch-discovered-operations.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-api-patch-discovered-operations.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-api-patch-discovered-operations.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-api-patch-discovered-operations.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-api-patch-discovered-operations.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-api-patch-discovered-operations.response.200.result`; map of api-shield\_api\_discovery\_patch\_multiple\_request\_entry, required)
  - example: `{"3818d821-5901-4147-a474-f5f5aec1d54e":{"state":"ignored"},"b17c8043-99a0-4202-b7d9-8f7cdbee02cd":{"state":"review"}}`

### 4XX

Patch discovered operations response failure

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

- `errors` (`api-shield-api-patch-discovered-operations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-api-patch-discovered-operations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-api-patch-discovered-operations.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-api-patch-discovered-operations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web-assets/discovery/operations/methods/bulk-edit/index.md
