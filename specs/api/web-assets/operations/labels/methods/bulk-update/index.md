---
title: "Replace labels on web or API operations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace labels on web or API operations

Path: API Reference › Web Assets › Operations › Labels

`PUT /zones/{zone_id}/api_gateway/operations/labels`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/operations/labels`

Replaces the complete label sets on multiple web or API operations in one request.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-operations-bulk-put-labels-to-operations.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Request body

_Required._

- `managed` (`api-shield-operations-bulk-put-labels-to-operations.managed`; object, required) — Managed labels to replace for all affected operations
  - `labels` (`api-shield-operations-bulk-put-labels-to-operations.managed.labels`; array of string, required) — List of managed label names. Providing an empty array will result in all managed labels being removed from all affected operations
- `selector` (`api-shield-operations-bulk-put-labels-to-operations.selector`; object, required) — Operation IDs selector
  - `include` (`api-shield-operations-bulk-put-labels-to-operations.selector.include`; object, required)
    - `operation_ids` (`api-shield-operations-bulk-put-labels-to-operations.selector.include.operation_ids`; array of unknown, required)
      - maxLength: `36` · minLength: `36`
- `user` (`api-shield-operations-bulk-put-labels-to-operations.user`; object, required) — User labels to replace for all affected operations
  - `labels` (`api-shield-operations-bulk-put-labels-to-operations.user.labels`; array of string, required) — List of user label names. Providing an empty array will result in all user labels being removed from all affected operations

## Example request

```json
{
  "managed": {
    "labels": [
      "login"
    ]
  },
  "selector": {
    "include": {
      "operation_ids": [
        "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
      ]
    }
  },
  "user": {
    "labels": [
      "login"
    ]
  }
}
```

## Code samples

### cf CLI

```cf
cf web-assets operations labels bulk-update \
    --managed-labels <managed-labels> \
    --user-labels <user-labels>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/operations/labels \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"managed":{"labels":["login"]},"selector":{"include":{"operation_ids":["<value>"]}},"user":{"labels":["login"]}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const labelBulkUpdateResponse of client.apiGateway.operations.labels.bulkUpdate({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  managed: { labels: ['login'] },
  selector: { include: { operation_ids: ['f174e90a-fafe-4643-bbbc-4a0ed4fc8415'] } },
  user: { labels: ['login'] },
})) {
  console.log(labelBulkUpdateResponse.operation_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.api_gateway.operations.labels.bulk_update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    managed={
        "labels": ["login"]
    },
    selector={
        "include": {
            "operation_ids": ["f174e90a-fafe-4643-bbbc-4a0ed4fc8415"]
        }
    },
    user={
        "labels": ["login"]
    },
)
page = page.result[0]
print(page.operation_id)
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
  page, err := client.APIGateway.Operations.Labels.BulkUpdate(context.TODO(), api_gateway.OperationLabelBulkUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Managed: cloudflare.F(api_gateway.OperationLabelBulkUpdateParamsManaged{
      Labels: cloudflare.F([]string{"login"}),
    }),
    Selector: cloudflare.F(api_gateway.OperationLabelBulkUpdateParamsSelector{
      Include: cloudflare.F(api_gateway.OperationLabelBulkUpdateParamsSelectorInclude{
        OperationIDs: cloudflare.F([]string{"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}),
      }),
    }),
    User: cloudflare.F(api_gateway.OperationLabelBulkUpdateParamsUser{
      Labels: cloudflare.F([]string{"login"}),
    }),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Bulk replace label(s) on operation(s) in endpoint management response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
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
  ]
}
```

- `errors` (`api-shield-operations-bulk-put-labels-to-operations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-operations-bulk-put-labels-to-operations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-operations-bulk-put-labels-to-operations.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-operations-bulk-put-labels-to-operations.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-operations-bulk-put-labels-to-operations.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-operations-bulk-put-labels-to-operations.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-operations-bulk-put-labels-to-operations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-operations-bulk-put-labels-to-operations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-operations-bulk-put-labels-to-operations.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-operations-bulk-put-labels-to-operations.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-operations-bulk-put-labels-to-operations.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-operations-bulk-put-labels-to-operations.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-operations-bulk-put-labels-to-operations.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-operations-bulk-put-labels-to-operations.response.200.result`; array of unknown, required)
  - `endpoint` (`api-shield-operations-bulk-put-labels-to-operations.response.200.result.endpoint`; string, required) — The endpoint which can contain path parameter templates in curly braces, each will be replaced from left to right with {varN}, starting with {var1}, during insertion. This will further be Cloudflare-normalized upon insertion. See: https://developers.cloudflare.com/rules/normalization/how-it-works/.
    - format: `uri-template` · maxLength: `4096` · pattern: `^/.*$` · example: `"/api/v1/users/{var1}"`
  - `host` (`api-shield-operations-bulk-put-labels-to-operations.response.200.result.host`; string, required) — RFC3986-compliant host.
    - format: `hostname` · maxLength: `255` · example: `"www.example.com"`
  - `method` (`api-shield-operations-bulk-put-labels-to-operations.response.200.result.method`; string, required) — The HTTP method used to access the endpoint.
    - one of `"GET"`, `"POST"`, `"HEAD"`, `"OPTIONS"`, `"PUT"`, `"DELETE"`, `"CONNECT"`, `"PATCH"`, `"TRACE"` · example: `"GET"`
  - `last_updated` (`api-shield-operations-bulk-put-labels-to-operations.response.200.result.last_updated`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `operation_id` (`api-shield-operations-bulk-put-labels-to-operations.response.200.result.operation_id`; string, required) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `labels` (`api-shield-operations-bulk-put-labels-to-operations.response.200.result.labels`; array of object, optional)
    - `created_at` (`api-shield-operations-bulk-put-labels-to-operations.response.200.result.labels.created_at`; string, required)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `description` (`api-shield-operations-bulk-put-labels-to-operations.response.200.result.labels.description`; string, required) — The description of the label
      - example: `"All endpoints that deal with logins"`
    - `last_updated` (`api-shield-operations-bulk-put-labels-to-operations.response.200.result.labels.last_updated`; string, required)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `metadata` (`api-shield-operations-bulk-put-labels-to-operations.response.200.result.labels.metadata`; object, required) — Metadata for the label
      - example: `{"foo":"bar"}`
    - `name` (`api-shield-operations-bulk-put-labels-to-operations.response.200.result.labels.name`; string, required) — The name of the label
      - example: `"login"`
    - `source` (`api-shield-operations-bulk-put-labels-to-operations.response.200.result.labels.source`; string, required) — * `user` - label is owned by the user * `managed` - label is owned by cloudflare
      - one of `"user"`, `"managed"`

### 4XX

Bulk replace label(s) on operation(s) in endpoint management response failure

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

- `errors` (`api-shield-operations-bulk-put-labels-to-operations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-operations-bulk-put-labels-to-operations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-operations-bulk-put-labels-to-operations.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-operations-bulk-put-labels-to-operations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web-assets/operations/labels/methods/bulk-update/index.md
