---
title: "Get global schema validation settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get global schema validation settings

Path: API Reference › API Security › Schema Validation › Settings

`GET /zones/{zone_id}/schema_validation/settings`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/schema_validation/settings`

Retrieves the current global schema validation settings for a zone.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`schema-validation-get-settings.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Code samples

### cf CLI

```cf
cf api-security schema-validation settings get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/schema_validation/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const setting = await client.schemaValidation.settings.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(setting.validation_default_mitigation_action);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
setting = client.schema_validation.settings.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(setting.validation_default_mitigation_action)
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
  setting, err := client.SchemaValidation.Settings.Get(context.TODO(), schema_validation.SettingGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", setting.ValidationDefaultMitigationAction)
}

```

### Terraform

```terraform
resource "cloudflare_schema_validation_settings" "example_schema_validation_settings" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  validation_default_mitigation_action = "block"
  validation_override_mitigation_action = "none"
}

data "cloudflare_schema_validation_settings" "example_schema_validation_settings" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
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
    "validation_default_mitigation_action": "block",
    "validation_override_mitigation_action": "none"
  }
}
```

- `errors` (`schema-validation-get-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-get-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-get-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`schema-validation-get-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`schema-validation-get-settings.response.200.errors.source`; object, optional)
    - `pointer` (`schema-validation-get-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`schema-validation-get-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-get-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-get-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`schema-validation-get-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`schema-validation-get-settings.response.200.messages.source`; object, optional)
    - `pointer` (`schema-validation-get-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`schema-validation-get-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`schema-validation-get-settings.response.200.result`; object, required)
  - `validation_default_mitigation_action` (`schema-validation-get-settings.response.200.result.validation_default_mitigation_action`; string, required) — The default mitigation action used Mitigation actions are as follows: - `log` - log request when request does not conform to schema - `block` - deny access to the site when request does not conform to schema - `none` - skip running schema validation
    - one of `"none"`, `"log"`, `"block"` · example: `"block"`
  - `validation_override_mitigation_action` (`schema-validation-get-settings.response.200.result.validation_override_mitigation_action`; string, optional, nullable) — When not null, this overrides global both zone level and operation level mitigation actions. This can serve as a quick way to disable schema validation for the whole zone. - `"none"` will skip running schema validation entirely for the request
    - one of `"none"`, `null`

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

- `errors` (`schema-validation-get-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`schema-validation-get-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`schema-validation-get-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`schema-validation-get-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/settings/methods/get/index.md
