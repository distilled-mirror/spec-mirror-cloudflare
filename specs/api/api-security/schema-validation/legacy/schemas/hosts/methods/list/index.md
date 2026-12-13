---
title: "Retrieve schema hosts in a zone"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieve schema hosts in a zone

> **Deprecated.**

Path: API Reference › API Security › Schema Validation › Legacy › Schemas › Hosts

`GET /zones/{zone_id}/api_gateway/user_schemas/hosts`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/user_schemas/hosts`

Lists all unique hosts found in uploaded OpenAPI schemas for the zone. Useful for understanding which domains have schema coverage. Deprecated; use `/zones/{zone_id}/schema_validation/schemas/hosts` instead.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-schema-validation-retrieve-user-schema-hosts.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Query parameters

- `page` (`api-shield-schema-validation-retrieve-user-schema-hosts.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`api-shield-schema-validation-retrieve-user-schema-hosts.query.per_page`; integer, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/user_schemas/hosts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const hostListResponse of client.apiGateway.userSchemas.hosts.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(hostListResponse.schema_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.api_gateway.user_schemas.hosts.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.schema_id)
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
  page, err := client.APIGateway.UserSchemas.Hosts.List(context.TODO(), api_gateway.UserSchemaHostListParams{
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

Retrieve schema hosts in a zone response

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
      "hosts": [
        "string"
      ],
      "name": "petstore schema",
      "schema_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ]
}
```

- `errors` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.result_info`; object, optional)
  - `count` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.result`; array of object, optional)
  - `created_at` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `hosts` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.result.hosts`; array of string, required) — Hosts serving the schema, e.g zone.host.com
  - `name` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.result.name`; string, required) — Name of the schema
    - example: `"petstore schema"`
  - `schema_id` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.200.result.schema_id`; string, required) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

### 4XX

Retrieve schema hosts in a zone response failure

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

- `errors` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-schema-validation-retrieve-user-schema-hosts.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/legacy/schemas/hosts/methods/list/index.md
