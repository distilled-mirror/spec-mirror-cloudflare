---
title: "Update multiple operation-level schema validation settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update multiple operation-level schema validation settings

> **Deprecated.**

Path: API Reference › API Security › Schema Validation › Legacy › Settings › Operations

`PATCH /zones/{zone_id}/api_gateway/operations/schema_validation`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/operations/schema_validation`

Updates multiple operation-level schema validation settings on the zone. Deprecated; use `/zones/{zone_id}/schema_validation/settings/operations` instead.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-schema-validation-update-multiple-operation-level-settings.path.zone_id`; string, required) — Identifier.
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

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/operations/schema_validation \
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

const settingsMultipleRequest = await client.apiGateway.operations.schemaValidation.edit({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  settings_multiple_request: {
    '3818d821-5901-4147-a474-f5f5aec1d54e': {},
    'b17c8043-99a0-4202-b7d9-8f7cdbee02cd': {},
  },
});

console.log(settingsMultipleRequest);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
settings_multiple_request = client.api_gateway.operations.schema_validation.edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    settings_multiple_request={
        "3818d821-5901-4147-a474-f5f5aec1d54e": {},
        "b17c8043-99a0-4202-b7d9-8f7cdbee02cd": {},
    },
)
print(settings_multiple_request)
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
  settingsMultipleRequest, err := client.APIGateway.Operations.SchemaValidation.Edit(context.TODO(), api_gateway.OperationSchemaValidationEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    SettingsMultipleRequest: api_gateway.SettingsMultipleRequestParam{
    "3818d821-5901-4147-a474-f5f5aec1d54e": api_gateway.SettingsMultipleRequestItemParam{

    },
    "b17c8043-99a0-4202-b7d9-8f7cdbee02cd": api_gateway.SettingsMultipleRequestItemParam{

    },
    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", settingsMultipleRequest)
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
    "3818d821-5901-4147-a474-f5f5aec1d54e": {
      "mitigation_action": "log"
    },
    "b17c8043-99a0-4202-b7d9-8f7cdbee02cd": {
      "mitigation_action": "block"
    }
  }
}
```

- `errors` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.200.result`; map of api-shield\_old\_operation\_schema\_validation\_settings\_multiple\_request\_entry, required)
  - example: `{"3818d821-5901-4147-a474-f5f5aec1d54e":{"mitigation_action":"log"},"b17c8043-99a0-4202-b7d9-8f7cdbee02cd":{"mitigation_action":"block"}}`

### 4XX

Update multiple operation-level schema validation settings response failure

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

- `errors` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-schema-validation-update-multiple-operation-level-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/legacy/settings/operations/methods/bulk-edit/index.md
