---
title: "List operation labels"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List operation labels

Path: API Reference › Web Assets › Labels

`GET /zones/{zone_id}/api_gateway/labels`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/labels`

Returns all managed and user-defined labels available for web and API operations in the zone.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-labels-get-labels.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Query parameters

- `page` (`api-shield-labels-get-labels.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`api-shield-labels-get-labels.query.per_page`; integer, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `order` (`api-shield-labels-get-labels.query.order`; string, optional) — Field to order by
  - one of `"name"`, `"description"`, `"created_at"`, `"last_updated"`, `"mapped_resources.operations"` · example: `"description"`
- `direction` (`api-shield-labels-get-labels.query.direction`; string, optional) — Direction to order results.
  - one of `"asc"`, `"desc"` · example: `"desc"`
- `source` (`api-shield-labels-get-labels.query.source`; string, optional) — Filter for labels with source
  - one of `"user"`, `"managed"`
- `filter` (`api-shield-labels-get-labels.query.filter`; string, optional) — Filter for labels where the name or description matches using substring match
  - example: `"login"`
- `with_mapped_resource_counts` (`api-shield-labels-get-labels.query.with_mapped_resource_counts`; boolean, optional) — Include `mapped_resources` for each label
  - default: `false` · example: `true`

## Code samples

### cf CLI

```cf
cf web-assets labels list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/labels \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const labelListResponse of client.apiGateway.labels.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(labelListResponse.created_at);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.api_gateway.labels.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.created_at)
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
  page, err := client.APIGateway.Labels.List(context.TODO(), api_gateway.LabelListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Retrieve all labels response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "created_at": "string",
      "description": "All endpoints that deal with logins",
      "last_updated": "string",
      "metadata": {
        "foo": "bar"
      },
      "name": "login",
      "source": "user",
      "mapped_resources": {
        "operations": 29
      }
    }
  ]
}
```

- `errors` (`api-shield-labels-get-labels.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-labels-get-labels.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-labels-get-labels.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-labels-get-labels.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-labels-get-labels.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-labels-get-labels.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-labels-get-labels.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-labels-get-labels.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-labels-get-labels.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-labels-get-labels.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-labels-get-labels.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-labels-get-labels.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-labels-get-labels.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-labels-get-labels.response.200.result`; array of unknown, required)
  - `created_at` (`api-shield-labels-get-labels.response.200.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`api-shield-labels-get-labels.response.200.result.description`; string, required) — The description of the label
    - example: `"All endpoints that deal with logins"`
  - `last_updated` (`api-shield-labels-get-labels.response.200.result.last_updated`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `metadata` (`api-shield-labels-get-labels.response.200.result.metadata`; object, required) — Metadata for the label
    - example: `{"foo":"bar"}`
  - `name` (`api-shield-labels-get-labels.response.200.result.name`; string, required) — The name of the label
    - example: `"login"`
  - `source` (`api-shield-labels-get-labels.response.200.result.source`; string, required) — * `user` - label is owned by the user * `managed` - label is owned by cloudflare
    - one of `"user"`, `"managed"`
  - `mapped_resources` (`api-shield-labels-get-labels.response.200.result.mapped_resources`; object, optional) — Provides counts of what resources are linked to this label
    - example: `{"operations":29}`
- `result_info` (`api-shield-labels-get-labels.response.200.result_info`; object, optional)
  - `count` (`api-shield-labels-get-labels.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`api-shield-labels-get-labels.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`api-shield-labels-get-labels.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`api-shield-labels-get-labels.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`api-shield-labels-get-labels.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

Retrieve all labels response failure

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

- `errors` (`api-shield-labels-get-labels.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-labels-get-labels.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-labels-get-labels.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-labels-get-labels.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web-assets/labels/methods/list/index.md
