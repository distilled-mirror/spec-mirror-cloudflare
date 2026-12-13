---
title: "Replace operations attached to a managed label"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace operations attached to a managed label

Path: API Reference › Web Assets › Labels › Managed › Operations

`PUT /zones/{zone_id}/api_gateway/labels/managed/{name}/resources/operation`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/labels/managed/{name}/resources/operation`

Replaces the complete set of web and API operations attached to the managed label.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-labels-replace-operations-attached-to-managed-label.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `name` (`api-shield-labels-replace-operations-attached-to-managed-label.path.name`; string, required) — The label name
  - example: `"login"`

## Request body

_Required._

- `selector` (`api-shield-labels-replace-operations-attached-to-managed-label.selector`; object, required) — Operation IDs selector
  - `include` (`api-shield-labels-replace-operations-attached-to-managed-label.selector.include`; object, required)
    - `operation_ids` (`api-shield-labels-replace-operations-attached-to-managed-label.selector.include.operation_ids`; array of unknown, required)
      - maxLength: `36` · minLength: `36`

## Example request

```json
{
  "selector": {
    "include": {
      "operation_ids": [
        "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
      ]
    }
  }
}
```

## Code samples

### cf CLI

```cf
cf web-assets labels managed operations update <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/labels/managed/$NAME/resources/operation \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"selector":{"include":{"operation_ids":["<value>"]}}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const operation = await client.apiGateway.labels.managed.resources.operation.update('login', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  selector: { include: { operation_ids: ['f174e90a-fafe-4643-bbbc-4a0ed4fc8415'] } },
});

console.log(operation.created_at);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
operation = client.api_gateway.labels.managed.resources.operation.update(
    name="login",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    selector={
        "include": {
            "operation_ids": ["f174e90a-fafe-4643-bbbc-4a0ed4fc8415"]
        }
    },
)
print(operation.created_at)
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
  operation, err := client.APIGateway.Labels.Managed.Resources.Operation.Update(
    context.TODO(),
    "login",
    api_gateway.LabelManagedResourceOperationUpdateParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Selector: cloudflare.F(api_gateway.LabelManagedResourceOperationUpdateParamsSelector{
        Include: cloudflare.F(api_gateway.LabelManagedResourceOperationUpdateParamsSelectorInclude{
          OperationIDs: cloudflare.F([]string{"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}),
        }),
      }),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", operation.CreatedAt)
}

```

## Responses

### 200

Replace all operations(s) attached to a managed label response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "string",
    "description": "All endpoints that deal with logins",
    "last_updated": "string",
    "metadata": {
      "foo": "bar"
    },
    "name": "login",
    "source": "managed",
    "mapped_resources": {
      "operations": 29
    }
  }
}
```

- `errors` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.result`; object, required)
  - `created_at` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.result.description`; string, required) — The description of the label
    - example: `"All endpoints that deal with logins"`
  - `last_updated` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.result.last_updated`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `metadata` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.result.metadata`; object, required) — Metadata for the label
    - example: `{"foo":"bar"}`
  - `name` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.result.name`; string, required) — The name of the label
    - example: `"login"`
  - `source` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.result.source`; string, required)
    - example: `"managed"`
  - `mapped_resources` (`api-shield-labels-replace-operations-attached-to-managed-label.response.200.result.mapped_resources`; object, optional) — Provides counts of what resources are linked to this label
    - example: `{"operations":29}`

### 4XX

Replace all operations(s) attached to a managed label failure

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

- `errors` (`api-shield-labels-replace-operations-attached-to-managed-label.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-labels-replace-operations-attached-to-managed-label.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-labels-replace-operations-attached-to-managed-label.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-labels-replace-operations-attached-to-managed-label.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web-assets/labels/managed/operations/methods/update/index.md
