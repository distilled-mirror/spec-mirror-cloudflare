---
title: "Upload a schema"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload a schema

Path: API Reference › API Security › Schema Validation › Schemas

`POST /zones/{zone_id}/schema_validation/schemas`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/schema_validation/schemas`

Uploads an OpenAPI schema that defines expected request formats for API operations.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`schema-validation-create-schema.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Request body

_Required._

- `kind` (`schema-validation-create-schema.kind`; string, required) — The kind of the schema
  - one of `"openapi_v3"` · example: `"openapi_v3"`
- `name` (`schema-validation-create-schema.name`; string, required) — A human-readable name for the schema
  - example: `"petstore schema"`
- `source` (`schema-validation-create-schema.source`; string, required) — The raw schema, e.g., the OpenAPI schema, either as JSON or YAML
  - example: `"<schema file contents>"`
- `validation_enabled` (`schema-validation-create-schema.validation_enabled`; boolean, required) — An indicator if this schema is enabled

## Example request

```json
{
  "kind": "openapi_v3",
  "name": "petstore schema",
  "source": "<schema file contents>",
  "validation_enabled": true
}
```

## Code samples

### cf CLI

```cf
cf api-security schema-validation schemas create \
    --kind <kind> \
    --name <name> \
    --source <source> \
    --validation-enabled
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/schema_validation/schemas \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"kind":"openapi_v3","name":"petstore schema","source":"<schema file contents>","validation_enabled":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const publicSchema = await client.schemaValidation.schemas.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  kind: 'openapi_v3',
  name: 'petstore schema',
  source: '<schema file contents>',
  validation_enabled: true,
});

console.log(publicSchema.schema_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
public_schema = client.schema_validation.schemas.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    kind="openapi_v3",
    name="petstore schema",
    source="<schema file contents>",
    validation_enabled=True,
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
  publicSchema, err := client.SchemaValidation.Schemas.New(context.TODO(), schema_validation.SchemaNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Kind: cloudflare.F(schema_validation.SchemaNewParamsKindOpenAPIV3),
    Name: cloudflare.F("petstore schema"),
    Source: cloudflare.F("<schema file contents>"),
    ValidationEnabled: cloudflare.F(true),
  })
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
```

## Responses

### 200

Successfully uploaded the schema

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string",
      "source": {
        "locations": [
          ".paths[\"/user/{username}\"].put"
        ]
      }
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "string",
      "source": {
        "locations": [
          ".paths[\"/user/{username}\"].put"
        ]
      }
    }
  ],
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

- `errors` (`schema-validation-create-schema.response.200.errors`; array of object, required) — Describes errors in the schema that prohibited accepting the schema.
  - `code` (`schema-validation-create-schema.response.200.errors.code`; integer, required) — A unique error code that describes the kind of issue with the schema
    - minimum: `1000`
  - `message` (`schema-validation-create-schema.response.200.errors.message`; string, required) — A short text explaining the issue with the schema
  - `source` (`schema-validation-create-schema.response.200.errors.source`; object, optional, nullable)
    - `locations` (`schema-validation-create-schema.response.200.errors.source.locations`; array of string, optional) — A list of JSON path expression(s) that describe the location(s) of the issue within the provided resource. See [https://goessner.net/articles/JsonPath/](https://goessner.net/articles/JsonPath/) for JSONPath specification.
- `messages` (`schema-validation-create-schema.response.200.messages`; array of object, required) — Describes issues in the schema and how they were resolved to accept the schema.
  - `code` (`schema-validation-create-schema.response.200.messages.code`; integer, required) — A unique error code that describes the kind of issue with the schema
    - minimum: `1000`
  - `message` (`schema-validation-create-schema.response.200.messages.message`; string, required) — A short text explaining the issue with the schema
  - `source` (`schema-validation-create-schema.response.200.messages.source`; object, optional, nullable)
    - `locations` (`schema-validation-create-schema.response.200.messages.source.locations`; array of string, optional) — A list of JSON path expression(s) that describe the location(s) of the issue within the provided resource. See [https://goessner.net/articles/JsonPath/](https://goessner.net/articles/JsonPath/) for JSONPath specification.
- `success` (`schema-validation-create-schema.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`schema-validation-create-schema.response.200.result`; object, required) — A schema used in schema validation
  - `created_at` (`schema-validation-create-schema.response.200.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `kind` (`schema-validation-create-schema.response.200.result.kind`; string, required) — The kind of the schema
    - one of `"openapi_v3"` · example: `"openapi_v3"`
  - `name` (`schema-validation-create-schema.response.200.result.name`; string, required) — A human-readable name for the schema
    - example: `"petstore schema"`
  - `schema_id` (`schema-validation-create-schema.response.200.result.schema_id`; string, required) — A unique identifier of this schema
    - format: `uuid` · maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `source` (`schema-validation-create-schema.response.200.result.source`; string, required) — The raw schema, e.g., the OpenAPI schema, either as JSON or YAML
    - example: `"<schema file contents>"`
  - `validation_enabled` (`schema-validation-create-schema.response.200.result.validation_enabled`; boolean, optional) — An indicator if this schema is enabled

### 4XX

Failed uploaded the schema

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string",
      "source": {
        "locations": [
          ".paths[\"/user/{username}\"].put"
        ]
      }
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "string",
      "source": {
        "locations": [
          ".paths[\"/user/{username}\"].put"
        ]
      }
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`schema-validation-create-schema.response.4XX.errors`; array of object, required) — Describes errors in the schema that prohibited accepting the schema.
  - `code` (`schema-validation-create-schema.response.4XX.errors.code`; integer, required) — A unique error code that describes the kind of issue with the schema
    - minimum: `1000`
  - `message` (`schema-validation-create-schema.response.4XX.errors.message`; string, required) — A short text explaining the issue with the schema
  - `source` (`schema-validation-create-schema.response.4XX.errors.source`; object, optional, nullable)
    - `locations` (`schema-validation-create-schema.response.4XX.errors.source.locations`; array of string, optional) — A list of JSON path expression(s) that describe the location(s) of the issue within the provided resource. See [https://goessner.net/articles/JsonPath/](https://goessner.net/articles/JsonPath/) for JSONPath specification.
- `messages` (`schema-validation-create-schema.response.4XX.messages`; array of object, required) — Describes issues in the schema and how they were resolved to accept the schema.
  - `code` (`schema-validation-create-schema.response.4XX.messages.code`; integer, required) — A unique error code that describes the kind of issue with the schema
    - minimum: `1000`
  - `message` (`schema-validation-create-schema.response.4XX.messages.message`; string, required) — A short text explaining the issue with the schema
  - `source` (`schema-validation-create-schema.response.4XX.messages.source`; object, optional, nullable)
    - `locations` (`schema-validation-create-schema.response.4XX.messages.source.locations`; array of string, optional) — A list of JSON path expression(s) that describe the location(s) of the issue within the provided resource. See [https://goessner.net/articles/JsonPath/](https://goessner.net/articles/JsonPath/) for JSONPath specification.
- `result` (`schema-validation-create-schema.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`schema-validation-create-schema.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/schemas/methods/create/index.md
