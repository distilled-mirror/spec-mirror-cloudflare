---
title: "Retrieve information about all schemas on a zone"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieve information about all schemas on a zone

> **Deprecated.**

Path: API Reference › API Security › Schema Validation › Legacy › Schemas

`GET /zones/{zone_id}/api_gateway/user_schemas`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/user_schemas`

Lists all OpenAPI schemas uploaded to API Shield for the zone, including their validation status and associated operations. Deprecated; use `/zones/{zone_id}/schema_validation/schemas` instead.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-schema-validation-retrieve-information-about-all-schemas.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Query parameters

- `page` (`api-shield-schema-validation-retrieve-information-about-all-schemas.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`api-shield-schema-validation-retrieve-information-about-all-schemas.query.per_page`; integer, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `omit_source` (`api-shield-schema-validation-retrieve-information-about-all-schemas.query.omit_source`; boolean, optional) — Omit the source-files of schemas and only retrieve their meta-data.
  - default: `false`
- `validation_enabled` (`api-shield-schema-validation-retrieve-information-about-all-schemas.query.validation_enabled`; boolean, optional) — Flag whether schema is enabled for validation.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/user_schemas \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const oldPublicSchema of client.apiGateway.userSchemas.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(oldPublicSchema.schema_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.api_gateway.user_schemas.list(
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
  page, err := client.APIGateway.UserSchemas.List(context.TODO(), api_gateway.UserSchemaListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_api_shield_schemas" "example_api_shield_schemas" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  validation_enabled = true
}
```

## Responses

### 200

Retrieve information about all schemas on a zone response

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
      "kind": "openapi_v3",
      "name": "petstore schema",
      "schema_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "source": "<schema file bytes>",
      "validation_enabled": true
    }
  ]
}
```

- `errors` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.result`; array of object, required)
  - `created_at` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `kind` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.result.kind`; string, required) — Kind of schema
    - one of `"openapi_v3"` · example: `"openapi_v3"`
  - `name` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.result.name`; string, required) — Name of the schema
    - example: `"petstore schema"`
  - `schema_id` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.result.schema_id`; string, required) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `source` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.result.source`; string, optional) — Source of the schema
    - example: `"<schema file bytes>"`
  - `validation_enabled` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.result.validation_enabled`; boolean, optional) — Flag whether schema is enabled for validation.
- `result_info` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.result_info`; object, optional)
  - `count` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

Retrieve information about all schemas on a zone response failure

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

- `errors` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-schema-validation-retrieve-information-about-all-schemas.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/legacy/schemas/methods/list/index.md
