---
title: "Enable validation for a schema"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Enable validation for a schema

> **Deprecated.**

Path: API Reference › API Security › Schema Validation › Legacy › Schemas

`PATCH /zones/{zone_id}/api_gateway/user_schemas/{schema_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/user_schemas/{schema_id}`

Activates schema validation for an uploaded OpenAPI schema. Requests to matching endpoints will be validated against the schema definitions. Deprecated; use `/zones/{zone_id}/schema_validation/schemas/{schema_id}` instead.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-schema-validation-enable-validation-for-a-schema.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `schema_id` (`api-shield-schema-validation-enable-validation-for-a-schema.path.schema_id`; string, required) — Identifier for the schema-ID
  - format: `uuid` · maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `validation_enabled` (`api-shield-schema-validation-enable-validation-for-a-schema.validation_enabled`; boolean, optional) — Flag whether schema is enabled for validation.
  - one of `true`

## Example request

```json
{
  "validation_enabled": true
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/user_schemas/$SCHEMA_ID \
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

const oldPublicSchema = await client.apiGateway.userSchemas.edit(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(oldPublicSchema.schema_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
old_public_schema = client.api_gateway.user_schemas.edit(
    schema_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(old_public_schema.schema_id)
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
  oldPublicSchema, err := client.APIGateway.UserSchemas.Edit(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    api_gateway.UserSchemaEditParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", oldPublicSchema.SchemaID)
}

```

### Terraform

```terraform
resource "cloudflare_api_shield_schema" "example_api_shield_schema" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  file = "Example data"
  kind = "openapi_v3"
  name = "petstore schema"
  validation_enabled = "true"
}
```

## Responses

### 200

Enable validation for a schema response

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
    "schema_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "source": "<schema file bytes>",
    "validation_enabled": true
  }
}
```

- `errors` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.result`; object, required)
  - `created_at` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `kind` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.result.kind`; string, required) — Kind of schema
    - one of `"openapi_v3"` · example: `"openapi_v3"`
  - `name` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.result.name`; string, required) — Name of the schema
    - example: `"petstore schema"`
  - `schema_id` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.result.schema_id`; string, required) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `source` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.result.source`; string, optional) — Source of the schema
    - example: `"<schema file bytes>"`
  - `validation_enabled` (`api-shield-schema-validation-enable-validation-for-a-schema.response.200.result.validation_enabled`; boolean, optional) — Flag whether schema is enabled for validation.

### 4XX

Enable validation for a schema response failure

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

- `errors` (`api-shield-schema-validation-enable-validation-for-a-schema.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-schema-validation-enable-validation-for-a-schema.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-schema-validation-enable-validation-for-a-schema.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-schema-validation-enable-validation-for-a-schema.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/legacy/schemas/methods/set-validation/index.md
