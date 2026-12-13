---
title: "Delete a schema"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a schema

> **Deprecated.**

Path: API Reference › API Security › Schema Validation › Legacy › Schemas

`DELETE /zones/{zone_id}/api_gateway/user_schemas/{schema_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/user_schemas/{schema_id}`

Permanently removes an uploaded OpenAPI schema from API Shield schema validation. Operations using this schema will lose their validation rules. Deprecated; use `/zones/{zone_id}/schema_validation/schemas/{schema_id}` instead.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-schema-delete-a-schema.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `schema_id` (`api-shield-schema-delete-a-schema.path.schema_id`; string, required) — Identifier for the schema-ID
  - format: `uuid` · maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/user_schemas/$SCHEMA_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const userSchema = await client.apiGateway.userSchemas.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(userSchema.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
user_schema = client.api_gateway.user_schemas.delete(
    schema_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(user_schema.errors)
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
  userSchema, err := client.APIGateway.UserSchemas.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    api_gateway.UserSchemaDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", userSchema.Errors)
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

Delete a schema response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`api-shield-schema-delete-a-schema.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-schema-delete-a-schema.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-schema-delete-a-schema.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-schema-delete-a-schema.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-schema-delete-a-schema.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-schema-delete-a-schema.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-schema-delete-a-schema.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-schema-delete-a-schema.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-schema-delete-a-schema.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-schema-delete-a-schema.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-schema-delete-a-schema.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-schema-delete-a-schema.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-schema-delete-a-schema.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete a schema response failure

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

- `errors` (`api-shield-schema-delete-a-schema.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-schema-delete-a-schema.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-schema-delete-a-schema.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-schema-delete-a-schema.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/legacy/schemas/methods/delete/index.md
