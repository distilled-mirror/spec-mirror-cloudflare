---
title: "Get details of a schema"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get details of a schema

Path: API Reference › API Security › Schema Validation › Schemas

`GET /zones/{zone_id}/schema_validation/schemas/{schema_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/schema_validation/schemas/{schema_id}`

Gets the contents and metadata of a specific OpenAPI schema uploaded to API Security.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`schema-validation-get-schema.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `schema_id` (`schema-validation-get-schema.path.schema_id`; string, required) — The unique identifier of the schema
  - format: `uuid` · maxLength: `36` · minLength: `36`

## Query parameters

- `omit_source` (`schema-validation-get-schema.query.omit_source`; boolean, optional) — Omit the source-files of schemas and only retrieve their meta-data.
  - default: `false`

## Code samples

### cf CLI

```cf
cf api-security schema-validation schemas get <schema-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/schema_validation/schemas/$SCHEMA_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const publicSchema = await client.schemaValidation.schemas.get(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(publicSchema.schema_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
public_schema = client.schema_validation.schemas.get(
    schema_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(public_schema.schema_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/schema_validation"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  publicSchema, err := client.SchemaValidation.Schemas.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    schema_validation.SchemaGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", publicSchema.SchemaID)
}

```

### Terraform

```terraform
resource "cloudflare_schema_validation_schemas" "example_schema_validation_schemas" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  kind = "openapi_v3"
  name = "petstore schema"
  source = "<schema file contents>"
  validation_enabled = true
}

# Import an existing cloudflare_schema_validation_schemas:
# terraform import cloudflare_schema_validation_schemas.example '<zone_id>/<schema_id>'

data "cloudflare_schema_validation_schemas" "example_schema_validation_schemas" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  schema_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  omit_source = true
}
```

## Responses

### 200

Success

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "string",
    "kind": "openapi_v3",
    "name": "petstore schema",
    "schema_id": "9c37f32d-8308-4815-9b0d-83fa3c1b25f9",
    "source": "<schema file contents>",
    "validation_enabled": true
  }
}
```

- `errors` (`schema-validation-get-schema.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-get-schema.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-get-schema.response.200.errors.message`; string, required)
  - `documentation_url` (`schema-validation-get-schema.response.200.errors.documentation_url`; string, optional)
  - `source` (`schema-validation-get-schema.response.200.errors.source`; object, optional)
    - `pointer` (`schema-validation-get-schema.response.200.errors.source.pointer`; string, optional)
- `messages` (`schema-validation-get-schema.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-get-schema.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-get-schema.response.200.messages.message`; string, required)
  - `documentation_url` (`schema-validation-get-schema.response.200.messages.documentation_url`; string, optional)
  - `source` (`schema-validation-get-schema.response.200.messages.source`; object, optional)
    - `pointer` (`schema-validation-get-schema.response.200.messages.source.pointer`; string, optional)
- `success` (`schema-validation-get-schema.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`schema-validation-get-schema.response.200.result`; object, required) — A schema used in schema validation
  - `created_at` (`schema-validation-get-schema.response.200.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `kind` (`schema-validation-get-schema.response.200.result.kind`; string, required) — The kind of the schema
    - one of `"openapi_v3"` · example: `"openapi_v3"`
  - `name` (`schema-validation-get-schema.response.200.result.name`; string, required) — A human-readable name for the schema
    - example: `"petstore schema"`
  - `schema_id` (`schema-validation-get-schema.response.200.result.schema_id`; string, required) — A unique identifier of this schema
    - format: `uuid` · maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `source` (`schema-validation-get-schema.response.200.result.source`; string, required) — The raw schema, e.g., the OpenAPI schema, either as JSON or YAML
    - example: `"<schema file contents>"`
  - `validation_enabled` (`schema-validation-get-schema.response.200.result.validation_enabled`; boolean, optional) — An indicator if this schema is enabled

### 4XX

Failure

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

- `errors` (`schema-validation-get-schema.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`schema-validation-get-schema.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`schema-validation-get-schema.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`schema-validation-get-schema.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/schemas/methods/get/index.md
