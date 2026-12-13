---
title: "Bulk edit per-operation schema validation settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Bulk edit per-operation schema validation settings

Path: API Reference › API Security › Schema Validation › Settings › Operations

`PATCH /zones/{zone_id}/schema_validation/settings/operations`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/schema_validation/settings/operations`

Updates schema validation settings for multiple API operations in a single request. Efficient for applying consistent validation rules across endpoints.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`schema-validation-bulk-edit-per-operation-settings.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Request body

_Required._

Type: `map<object>`

- example: `{"3818d821-5901-4147-a474-f5f5aec1d54e":{"mitigation_action":"log"},"b17c8043-99a0-4202-b7d9-8f7cdbee02cd":{"mitigation_action":"block"}}`

## Example request

```json
{
  "3818d821-5901-4147-a474-f5f5aec1d54e": {
    "mitigation_action": "log"
  },
  "b17c8043-99a0-4202-b7d9-8f7cdbee02cd": {
    "mitigation_action": "block"
  }
}
```

## Code samples

### cf CLI

```cf
cf api-security schema-validation settings operations bulk-edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/schema_validation/settings/operations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"3818d821-5901-4147-a474-f5f5aec1d54e":{"mitigation_action":"log"},"b17c8043-99a0-4202-b7d9-8f7cdbee02cd":{"mitigation_action":"block"}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.schemaValidation.settings.operations.bulkEdit({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  body: {
    '3818d821-5901-4147-a474-f5f5aec1d54e': {},
    'b17c8043-99a0-4202-b7d9-8f7cdbee02cd': {},
  },
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.schema_validation.settings.operations.bulk_edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    body={
        "3818d821-5901-4147-a474-f5f5aec1d54e": {},
        "b17c8043-99a0-4202-b7d9-8f7cdbee02cd": {},
    },
)
print(response)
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
  response, err := client.SchemaValidation.Settings.Operations.BulkEdit(context.TODO(), schema_validation.SettingOperationBulkEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Body: map[string]schema_validation.SettingOperationBulkEditParamsBody{
    "3818d821-5901-4147-a474-f5f5aec1d54e": schema_validation.SettingOperationBulkEditParamsBody{

    },
    "b17c8043-99a0-4202-b7d9-8f7cdbee02cd": schema_validation.SettingOperationBulkEditParamsBody{

    },
    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Update multiple operation-level schema validation settings response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "property1": {
      "mitigation_action": "block"
    },
    "property2": {
      "mitigation_action": "block"
    }
  }
}
```

- `errors` (`schema-validation-bulk-edit-per-operation-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-bulk-edit-per-operation-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-bulk-edit-per-operation-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`schema-validation-bulk-edit-per-operation-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`schema-validation-bulk-edit-per-operation-settings.response.200.errors.source`; object, optional)
    - `pointer` (`schema-validation-bulk-edit-per-operation-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`schema-validation-bulk-edit-per-operation-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-bulk-edit-per-operation-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-bulk-edit-per-operation-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`schema-validation-bulk-edit-per-operation-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`schema-validation-bulk-edit-per-operation-settings.response.200.messages.source`; object, optional)
    - `pointer` (`schema-validation-bulk-edit-per-operation-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`schema-validation-bulk-edit-per-operation-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`schema-validation-bulk-edit-per-operation-settings.response.200.result`; map of api-shield\_per\_operation\_setting\_change\_base, required) — Operation ID to updated mitigation action mapping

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

- `errors` (`schema-validation-bulk-edit-per-operation-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`schema-validation-bulk-edit-per-operation-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`schema-validation-bulk-edit-per-operation-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`schema-validation-bulk-edit-per-operation-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/settings/operations/methods/bulk-edit/index.md
