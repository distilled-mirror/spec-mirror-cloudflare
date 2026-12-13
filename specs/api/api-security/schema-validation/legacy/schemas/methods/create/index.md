---
title: "Upload a legacy schema"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload a legacy schema

> **Deprecated.**

Path: API Reference › API Security › Schema Validation › Legacy › Schemas

`POST /zones/{zone_id}/api_gateway/user_schemas`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/user_schemas`

Uploads an OpenAPI schema that defines expected request formats for API endpoints. Deprecated; use `/zones/{zone_id}/schema_validation/schemas` instead.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-schema-validation-post-schema.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Request body (multipart/form-data)

_Required._

- `file` (`api-shield-schema-validation-post-schema.file`; string, required) — Schema file bytes
  - format: `binary`
- `kind` (`api-shield-schema-validation-post-schema.kind`; string, required) — Kind of schema
  - one of `"openapi_v3"` · example: `"openapi_v3"`
- `name` (`api-shield-schema-validation-post-schema.name`; string, optional) — Name of the schema
  - example: `"petstore schema"`
- `validation_enabled` (`api-shield-schema-validation-post-schema.validation_enabled`; string, optional) — Flag whether schema is enabled for validation.
  - one of `"true"`, `"false"`

## Example request

```text
{
  "file": "<file>",
  "kind": "openapi_v3",
  "name": "petstore schema",
  "validation_enabled": "true"
}
```

## Code samples

### TypeScript

```typescript
import fs from 'fs';
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const userSchema = await client.apiGateway.userSchemas.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  file: fs.createReadStream('path/to/file'),
  kind: 'openapi_v3',
});

console.log(userSchema.schema);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
user_schema = client.api_gateway.user_schemas.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    file=b"Example data",
    kind="openapi_v3",
)
print(user_schema.schema)
```

### Go

```go
package main

import (
  "bytes"
  "context"
  "fmt"
  "io"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/api_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  userSchema, err := client.APIGateway.UserSchemas.New(context.TODO(), api_gateway.UserSchemaNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    File: cloudflare.F(io.Reader(bytes.NewBuffer([]byte("Example data")))),
    Kind: cloudflare.F(api_gateway.UserSchemaNewParamsKindOpenAPIV3),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", userSchema.Schema)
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

Upload a schema response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "schema": {
      "created_at": "string",
      "kind": "openapi_v3",
      "name": "petstore schema",
      "schema_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "source": "<schema file bytes>",
      "validation_enabled": true
    },
    "upload_details": {
      "warnings": [
        {
          "code": 28,
          "locations": [
            ".paths[\"/user/{username}\"].put"
          ],
          "message": "unsupported media type: application/octet-stream"
        }
      ]
    }
  }
}
```

- `errors` (`api-shield-schema-validation-post-schema.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-schema-validation-post-schema.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-schema-validation-post-schema.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-schema-validation-post-schema.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-schema-validation-post-schema.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-schema-validation-post-schema.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-schema-validation-post-schema.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-schema-validation-post-schema.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-schema-validation-post-schema.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-schema-validation-post-schema.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-schema-validation-post-schema.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-schema-validation-post-schema.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-schema-validation-post-schema.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-schema-validation-post-schema.response.200.result`; object, required)
  - `schema` (`api-shield-schema-validation-post-schema.response.200.result.schema`; object, required)
    - `created_at` (`api-shield-schema-validation-post-schema.response.200.result.schema.created_at`; string, required)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `kind` (`api-shield-schema-validation-post-schema.response.200.result.schema.kind`; string, required) — Kind of schema
      - one of `"openapi_v3"` · example: `"openapi_v3"`
    - `name` (`api-shield-schema-validation-post-schema.response.200.result.schema.name`; string, required) — Name of the schema
      - example: `"petstore schema"`
    - `schema_id` (`api-shield-schema-validation-post-schema.response.200.result.schema.schema_id`; string, required) — UUID.
      - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `source` (`api-shield-schema-validation-post-schema.response.200.result.schema.source`; string, optional) — Source of the schema
      - example: `"<schema file bytes>"`
    - `validation_enabled` (`api-shield-schema-validation-post-schema.response.200.result.schema.validation_enabled`; boolean, optional) — Flag whether schema is enabled for validation.
  - `upload_details` (`api-shield-schema-validation-post-schema.response.200.result.upload_details`; object, optional)
    - `warnings` (`api-shield-schema-validation-post-schema.response.200.result.upload_details.warnings`; array of object, optional) — Diagnostic warning events that occurred during processing. These events are non-critical errors found within the schema.
      - `code` (`api-shield-schema-validation-post-schema.response.200.result.upload_details.warnings.code`; integer, required) — Code that identifies the event that occurred.
        - example: `28`
      - `locations` (`api-shield-schema-validation-post-schema.response.200.result.upload_details.warnings.locations`; array of string, optional) — JSONPath location(s) in the schema where these events were encountered. See [https://goessner.net/articles/JsonPath/](https://goessner.net/articles/JsonPath/) for JSONPath specification.
      - `message` (`api-shield-schema-validation-post-schema.response.200.result.upload_details.warnings.message`; string, optional) — Diagnostic message that describes the event.
        - example: `"unsupported media type: application/octet-stream"`

### 4XX

Upload a schema response failure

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
  "success": false,
  "upload_details": {
    "critical": [
      {
        "code": 28,
        "locations": [
          ".paths[\"/user/{username}\"].put"
        ],
        "message": "unsupported media type: application/octet-stream"
      }
    ],
    "errors": [
      {
        "code": 28,
        "locations": [
          ".paths[\"/user/{username}\"].put"
        ],
        "message": "unsupported media type: application/octet-stream"
      }
    ]
  }
}
```

- `errors` (`api-shield-schema-validation-post-schema.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-schema-validation-post-schema.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-schema-validation-post-schema.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-schema-validation-post-schema.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `upload_details` (`api-shield-schema-validation-post-schema.response.4XX.upload_details`; object, optional)
  - `critical` (`api-shield-schema-validation-post-schema.response.4XX.upload_details.critical`; array of object, optional) — Diagnostic critical error events that occurred during processing.
    - `code` (`api-shield-schema-validation-post-schema.response.4XX.upload_details.critical.code`; integer, required) — Code that identifies the event that occurred.
      - example: `28`
    - `locations` (`api-shield-schema-validation-post-schema.response.4XX.upload_details.critical.locations`; array of string, optional) — JSONPath location(s) in the schema where these events were encountered. See [https://goessner.net/articles/JsonPath/](https://goessner.net/articles/JsonPath/) for JSONPath specification.
    - `message` (`api-shield-schema-validation-post-schema.response.4XX.upload_details.critical.message`; string, optional) — Diagnostic message that describes the event.
      - example: `"unsupported media type: application/octet-stream"`
  - `errors` (`api-shield-schema-validation-post-schema.response.4XX.upload_details.errors`; array of object, optional) — Diagnostic error events that occurred during processing.
    - `code` (`api-shield-schema-validation-post-schema.response.4XX.upload_details.errors.code`; integer, required) — Code that identifies the event that occurred.
      - example: `28`
    - `locations` (`api-shield-schema-validation-post-schema.response.4XX.upload_details.errors.locations`; array of string, optional) — JSONPath location(s) in the schema where these events were encountered. See [https://goessner.net/articles/JsonPath/](https://goessner.net/articles/JsonPath/) for JSONPath specification.
    - `message` (`api-shield-schema-validation-post-schema.response.4XX.upload_details.errors.message`; string, optional) — Diagnostic message that describes the event.
      - example: `"unsupported media type: application/octet-stream"`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/legacy/schemas/methods/create/index.md
