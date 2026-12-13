---
title: "Update zone level schema validation settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update zone level schema validation settings

> **Deprecated.**

Path: API Reference › API Security › Schema Validation › Legacy › Settings

`PATCH /zones/{zone_id}/api_gateway/settings/schema_validation`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/settings/schema_validation`

Updates zone level schema validation settings on the zone. Deprecated; use `/zones/{zone_id}/schema_validation/settings` instead.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-schema-validation-patch-zone-level-settings.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Request body

_Required._

- `validation_default_mitigation_action` (`api-shield-schema-validation-patch-zone-level-settings.validation_default_mitigation_action`; string, optional, nullable) — The default mitigation action used when there is no mitigation action defined on the operation Mitigation actions are as follows: * `log` - log request when request does not conform to schema * `block` - deny access to the site when request does not conform to schema A special value of of `none` will skip running schema validation entirely for the request when there is no mitigation action defined on the operation `null` will have no effect.
  - one of `"none"`, `"log"`, `"block"`, `null` · example: `"block"`
- `validation_override_mitigation_action` (`api-shield-schema-validation-patch-zone-level-settings.validation_override_mitigation_action`; string, optional, nullable) — When set, this overrides both zone level and operation level mitigation actions. - `none` will skip running schema validation entirely for the request To clear any override, use the special value `disable_override` `null` will have no effect.
  - one of `"none"`, `"disable_override"`, `null` · example: `"none"`

## Example request

```json
{
  "validation_default_mitigation_action": "block",
  "validation_override_mitigation_action": "none"
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/settings/schema_validation \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"validation_default_mitigation_action":"block","validation_override_mitigation_action":"none"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const settings = await client.apiGateway.settings.schemaValidation.edit({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(settings.validation_default_mitigation_action);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
settings = client.api_gateway.settings.schema_validation.edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(settings.validation_default_mitigation_action)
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
  settings, err := client.APIGateway.Settings.SchemaValidation.Edit(context.TODO(), api_gateway.SettingSchemaValidationEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", settings.ValidationDefaultMitigationAction)
}

```

## Responses

### 200

Update zone level schema validation settings response

#### Example

```json
{
  "validation_default_mitigation_action": "block",
  "validation_override_mitigation_action": "disable_override"
}
```

- `validation_default_mitigation_action` (`api-shield-schema-validation-patch-zone-level-settings.response.200.validation_default_mitigation_action`; string, optional) — The default mitigation action used when there is no mitigation action defined on the operation Mitigation actions are as follows: * `log` - log request when request does not conform to schema * `block` - deny access to the site when request does not conform to schema A special value of of `none` will skip running schema validation entirely for the request when there is no mitigation action defined on the operation
  - one of `"none"`, `"log"`, `"block"` · example: `"block"`
- `validation_override_mitigation_action` (`api-shield-schema-validation-patch-zone-level-settings.response.200.validation_override_mitigation_action`; string, optional, nullable) — When set, this overrides both zone level and operation level mitigation actions. - `none` will skip running schema validation entirely for the request - `null` indicates that no override is in place
  - one of `"none"`, `null` · example: `"disable_override"`

### 4XX

Update zone level schema validation settings response failure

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

- `errors` (`api-shield-schema-validation-patch-zone-level-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-schema-validation-patch-zone-level-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-schema-validation-patch-zone-level-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-schema-validation-patch-zone-level-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/legacy/settings/methods/edit/index.md
