---
title: "Delete per-operation schema validation setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete per-operation schema validation setting

Path: API Reference › API Security › Schema Validation › Settings › Operations

`DELETE /zones/{zone_id}/schema_validation/settings/operations/{operation_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/schema_validation/settings/operations/{operation_id}`

Removes custom schema validation settings for a specific API operation, reverting to zone-level defaults.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`schema-validation-delete-per-operation-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `operation_id` (`schema-validation-delete-per-operation-setting.path.operation_id`; string, required) — Identifier for the operation
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf api-security schema-validation settings operations delete <operation-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/schema_validation/settings/operations/$OPERATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const operation = await client.schemaValidation.settings.operations.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(operation.operation_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
operation = client.schema_validation.settings.operations.delete(
    operation_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(operation.operation_id)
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
  operation, err := client.SchemaValidation.Settings.Operations.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    schema_validation.SettingOperationDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", operation.OperationID)
}

```

### Terraform

```terraform
resource "cloudflare_schema_validation_operation_settings" "example_schema_validation_operation_settings" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  operation_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  mitigation_action = "block"
}
```

## Responses

### 200

Successfully deleted

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "operation_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

- `errors` (`schema-validation-delete-per-operation-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-delete-per-operation-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-delete-per-operation-setting.response.200.errors.message`; string, required)
  - `documentation_url` (`schema-validation-delete-per-operation-setting.response.200.errors.documentation_url`; string, optional)
  - `source` (`schema-validation-delete-per-operation-setting.response.200.errors.source`; object, optional)
    - `pointer` (`schema-validation-delete-per-operation-setting.response.200.errors.source.pointer`; string, optional)
- `messages` (`schema-validation-delete-per-operation-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-delete-per-operation-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-delete-per-operation-setting.response.200.messages.message`; string, required)
  - `documentation_url` (`schema-validation-delete-per-operation-setting.response.200.messages.documentation_url`; string, optional)
  - `source` (`schema-validation-delete-per-operation-setting.response.200.messages.source`; object, optional)
    - `pointer` (`schema-validation-delete-per-operation-setting.response.200.messages.source.pointer`; string, optional)
- `success` (`schema-validation-delete-per-operation-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`schema-validation-delete-per-operation-setting.response.200.result`; object, required)
  - `operation_id` (`schema-validation-delete-per-operation-setting.response.200.result.operation_id`; string, optional) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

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

- `errors` (`schema-validation-delete-per-operation-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`schema-validation-delete-per-operation-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`schema-validation-delete-per-operation-setting.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`schema-validation-delete-per-operation-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/settings/operations/methods/delete/index.md
