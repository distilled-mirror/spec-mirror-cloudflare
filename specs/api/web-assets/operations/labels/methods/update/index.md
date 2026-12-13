---
title: "Replace labels on a web or API operation"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace labels on a web or API operation

Path: API Reference › Web Assets › Operations › Labels

`PUT /zones/{zone_id}/api_gateway/operations/{operation_id}/labels`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/operations/{operation_id}/labels`

Replaces the complete label set on a web or API operation.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-operations-put-labels-to-operation.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `operation_id` (`api-shield-operations-put-labels-to-operation.path.operation_id`; string, required) — Identifier for the operation
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `managed` (`api-shield-operations-put-labels-to-operation.managed`; array of string, optional) — List of managed label names. Omitting this property or passing an empty array will result in all managed labels being removed from the operation
- `user` (`api-shield-operations-put-labels-to-operation.user`; array of string, optional) — List of user label names. Omitting this property or passing an empty array will result in all user labels being removed from the operation

## Example request

```json
{
  "managed": [
    "login"
  ],
  "user": [
    "login"
  ]
}
```

## Code samples

### cf CLI

```cf
cf web-assets operations labels update <operation-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/operations/$OPERATION_ID/labels \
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

const label = await client.apiGateway.operations.labels.update(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(label.operation_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
label = client.api_gateway.operations.labels.update(
    operation_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(label.operation_id)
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
  label, err := client.APIGateway.Operations.Labels.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    api_gateway.OperationLabelUpdateParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", label.OperationID)
}

```

## Responses

### 200

Replace label(s) on an operation in endpoint management response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "endpoint": "/api/v1/users/{var1}",
    "host": "www.example.com",
    "method": "GET",
    "last_updated": "string",
    "operation_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "labels": [
      {
        "created_at": "string",
        "description": "All endpoints that deal with logins",
        "last_updated": "string",
        "metadata": {
          "foo": "bar"
        },
        "name": "login",
        "source": "user"
      }
    ]
  }
}
```

- `errors` (`api-shield-operations-put-labels-to-operation.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-operations-put-labels-to-operation.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-operations-put-labels-to-operation.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-operations-put-labels-to-operation.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-operations-put-labels-to-operation.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-operations-put-labels-to-operation.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-operations-put-labels-to-operation.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-operations-put-labels-to-operation.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-operations-put-labels-to-operation.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-operations-put-labels-to-operation.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-operations-put-labels-to-operation.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-operations-put-labels-to-operation.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-operations-put-labels-to-operation.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-operations-put-labels-to-operation.response.200.result`; object, required)
  - `endpoint` (`api-shield-operations-put-labels-to-operation.response.200.result.endpoint`; string, required) — The endpoint which can contain path parameter templates in curly braces, each will be replaced from left to right with {varN}, starting with {var1}, during insertion. This will further be Cloudflare-normalized upon insertion. See: https://developers.cloudflare.com/rules/normalization/how-it-works/.
    - format: `uri-template` · maxLength: `4096` · pattern: `^/.*$` · example: `"/api/v1/users/{var1}"`
  - `host` (`api-shield-operations-put-labels-to-operation.response.200.result.host`; string, required) — RFC3986-compliant host.
    - format: `hostname` · maxLength: `255` · example: `"www.example.com"`
  - `method` (`api-shield-operations-put-labels-to-operation.response.200.result.method`; string, required) — The HTTP method used to access the endpoint.
    - one of `"GET"`, `"POST"`, `"HEAD"`, `"OPTIONS"`, `"PUT"`, `"DELETE"`, `"CONNECT"`, `"PATCH"`, `"TRACE"` · example: `"GET"`
  - `last_updated` (`api-shield-operations-put-labels-to-operation.response.200.result.last_updated`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `operation_id` (`api-shield-operations-put-labels-to-operation.response.200.result.operation_id`; string, required) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `labels` (`api-shield-operations-put-labels-to-operation.response.200.result.labels`; array of object, optional)
    - `created_at` (`api-shield-operations-put-labels-to-operation.response.200.result.labels.created_at`; string, required)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `description` (`api-shield-operations-put-labels-to-operation.response.200.result.labels.description`; string, required) — The description of the label
      - example: `"All endpoints that deal with logins"`
    - `last_updated` (`api-shield-operations-put-labels-to-operation.response.200.result.labels.last_updated`; string, required)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `metadata` (`api-shield-operations-put-labels-to-operation.response.200.result.labels.metadata`; object, required) — Metadata for the label
      - example: `{"foo":"bar"}`
    - `name` (`api-shield-operations-put-labels-to-operation.response.200.result.labels.name`; string, required) — The name of the label
      - example: `"login"`
    - `source` (`api-shield-operations-put-labels-to-operation.response.200.result.labels.source`; string, required) — * `user` - label is owned by the user * `managed` - label is owned by cloudflare
      - one of `"user"`, `"managed"`

### 4XX

Replace label(s) on an operation in endpoint management response failure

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

- `errors` (`api-shield-operations-put-labels-to-operation.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-operations-put-labels-to-operation.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-operations-put-labels-to-operation.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-operations-put-labels-to-operation.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web-assets/operations/labels/methods/update/index.md
