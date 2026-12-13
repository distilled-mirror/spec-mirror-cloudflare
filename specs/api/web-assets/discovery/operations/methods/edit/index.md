---
title: "Edit a discovered web or API operation"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit a discovered web or API operation

Path: API Reference › Web Assets › Discovery › Operations

`PATCH /zones/{zone_id}/api_gateway/discovery/operations/{discovery_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/discovery/operations/{discovery_id}`

Updates the state of a discovered web or API operation.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-api-patch-discovered-operation.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `discovery_id` (`api-shield-api-patch-discovered-operation.path.discovery_id`; string, required) — Discovery ID of a discovered operation
  - maxLength: `36` · minLength: `36`

## Request body

_Required._

- `state` (`api-shield-api-patch-discovered-operation.state`; string, optional) — Mark state of operation in API Discovery * `review` - Mark operation as for review * `ignored` - Mark operation as ignored
  - one of `"review"`, `"ignored"`

## Example request

```json
{
  "state": "review"
}
```

## Code samples

### cf CLI

```cf
cf web-assets discovery operations edit <discovery-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/discovery/operations/$DISCOVERY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.apiGateway.discovery.operations.edit(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(response.state);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.api_gateway.discovery.operations.edit(
    discovery_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.state)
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
  response, err := client.APIGateway.Discovery.Operations.Edit(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    api_gateway.DiscoveryOperationEditParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.State)
}

```

### Terraform

```terraform
resource "cloudflare_api_shield_discovery_operation" "example_api_shield_discovery_operation" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  discovery_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  state = "review"
}
```

## Responses

### 200

Patch discovered operation response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "state": "review"
  }
}
```

- `errors` (`api-shield-api-patch-discovered-operation.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-api-patch-discovered-operation.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-api-patch-discovered-operation.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-api-patch-discovered-operation.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-api-patch-discovered-operation.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-api-patch-discovered-operation.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-api-patch-discovered-operation.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-api-patch-discovered-operation.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-api-patch-discovered-operation.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-api-patch-discovered-operation.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-api-patch-discovered-operation.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-api-patch-discovered-operation.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-api-patch-discovered-operation.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-api-patch-discovered-operation.response.200.result`; object, required)
  - `state` (`api-shield-api-patch-discovered-operation.response.200.result.state`; string, optional) — State of operation in API Discovery * `review` - Operation is not saved into API Shield Endpoint Management * `saved` - Operation is saved into API Shield Endpoint Management * `ignored` - Operation is marked as ignored
    - one of `"review"`, `"saved"`, `"ignored"`

### 4XX

Patch discovered operation response failure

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

- `errors` (`api-shield-api-patch-discovered-operation.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-api-patch-discovered-operation.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-api-patch-discovered-operation.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-api-patch-discovered-operation.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web-assets/discovery/operations/methods/edit/index.md
