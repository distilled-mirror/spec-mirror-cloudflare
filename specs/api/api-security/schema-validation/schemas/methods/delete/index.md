---
title: "Delete a schema"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a schema

Path: API Reference › API Security › Schema Validation › Schemas

`DELETE /zones/{zone_id}/schema_validation/schemas/{schema_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/schema_validation/schemas/{schema_id}`

Permanently removes an uploaded OpenAPI schema from API Security. Operations using this schema will lose their validation rules.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`schema-validation-delete-schema.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `schema_id` (`schema-validation-delete-schema.path.schema_id`; string, required) — The unique identifier of the schema
  - format: `uuid` · maxLength: `36` · minLength: `36`

## Code samples

### cf CLI

```cf
cf api-security schema-validation schemas delete <schema-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/schema_validation/schemas/$SCHEMA_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const schema = await client.schemaValidation.schemas.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(schema);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
schema = client.schema_validation.schemas.delete(
    schema_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(schema)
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
  schema, err := client.SchemaValidation.Schemas.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    schema_validation.SchemaDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", schema)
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
  "result": {}
}
```

- `errors` (`schema-validation-delete-schema.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-delete-schema.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-delete-schema.response.200.errors.message`; string, required)
  - `documentation_url` (`schema-validation-delete-schema.response.200.errors.documentation_url`; string, optional)
  - `source` (`schema-validation-delete-schema.response.200.errors.source`; object, optional)
    - `pointer` (`schema-validation-delete-schema.response.200.errors.source.pointer`; string, optional)
- `messages` (`schema-validation-delete-schema.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-delete-schema.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-delete-schema.response.200.messages.message`; string, required)
  - `documentation_url` (`schema-validation-delete-schema.response.200.messages.documentation_url`; string, optional)
  - `source` (`schema-validation-delete-schema.response.200.messages.source`; object, optional)
    - `pointer` (`schema-validation-delete-schema.response.200.messages.source.pointer`; string, optional)
- `success` (`schema-validation-delete-schema.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`schema-validation-delete-schema.response.200.result`; object, required, nullable) — Schema deletion returns no result body.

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

- `errors` (`schema-validation-delete-schema.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`schema-validation-delete-schema.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`schema-validation-delete-schema.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`schema-validation-delete-schema.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/schemas/methods/delete/index.md
