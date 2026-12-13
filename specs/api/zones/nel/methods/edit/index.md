---
title: "Edit NEL setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit NEL setting

Path: API Reference › Zones › Nel

`PATCH /zones/{zone_id}/settings/nel`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/nel`

Updates the Network Error Logging (NEL) setting for a zone. Requires the NEL product feature to be enabled for the zone. The setting controls whether browsers report network errors to Cloudflare's NEL endpoint.

Accepted token permissions (at least one required): `Zone Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`nel-settings-edit.path.zone_id`; string, required) — Identifier of the zone.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `value` (`nel-settings-edit.value`; object, required) — The NEL configuration value.
  - `enabled` (`nel-settings-edit.value.enabled`; boolean, required) — Whether Network Error Logging is enabled for the zone. When enabled, browsers report network errors to Cloudflare's NEL endpoint.
    - example: `true`

## Example requests

### Disable NEL

```json
{
  "value": {
    "enabled": false
  }
}
```

### Enable NEL

```json
{
  "value": {
    "enabled": true
  }
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/nel \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":{"enabled":false}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const setting = await client.zones.nel.edit({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  value: { enabled: false },
});

console.log(setting.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
setting = client.zones.nel.edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    value={
        "enabled": False
    },
)
print(setting.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zones"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  setting, err := client.Zones.NEL.Edit(context.TODO(), zones.NELEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Value: cloudflare.F(zones.NELEditParamsValue{
      Enabled: cloudflare.F(false),
    }),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", setting.ID)
}

```

### Terraform

```terraform
resource "cloudflare_nel_setting" "example_nel_setting" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  value = {
    enabled = false
  }
}

# Import an existing cloudflare_nel_setting:
# terraform import cloudflare_nel_setting.example '<zone_id>'
```

## Responses

### 200

Updated NEL setting response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "editable": true,
    "id": "nel",
    "modified_on": "2024-01-15T10:30:00Z",
    "value": {
      "enabled": true
    }
  },
  "success": true
}
```

- `errors` (`nel-settings-edit.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`nel-settings-edit.response.200.errors.code`; integer, required) — Error or message code.
    - example: `1001`
  - `message` (`nel-settings-edit.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"missing_value"`
- `messages` (`nel-settings-edit.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`nel-settings-edit.response.200.messages.code`; integer, required) — Error or message code.
    - example: `1001`
  - `message` (`nel-settings-edit.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"missing_value"`
- `result` (`nel-settings-edit.response.200.result`; object, required) — A zone-scoped NEL configuration setting.
  - `editable` (`nel-settings-edit.response.200.result.editable`; boolean, required) — Whether the setting is editable. This is false when the zone's plan does not include NEL or the NEL product feature is not enabled.
    - example: `true`
  - `id` (`nel-settings-edit.response.200.result.id`; string, required) — Zone setting identifier.
    - one of `"nel"` · example: `"nel"`
  - `modified_on` (`nel-settings-edit.response.200.result.modified_on`; string, required) — When the setting was last modified. A zero value (0001-01-01T00:00:00Z) indicates the setting has never been explicitly set and is using the default value.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `value` (`nel-settings-edit.response.200.result.value`; object, required) — The NEL configuration value.
    - `enabled` (`nel-settings-edit.response.200.result.value.enabled`; boolean, required) — Whether Network Error Logging is enabled for the zone. When enabled, browsers report network errors to Cloudflare's NEL endpoint.
      - example: `true`
- `success` (`nel-settings-edit.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`

### 400

Invalid request body

#### Example

```json
{
  "errors": [
    {
      "code": 1001,
      "message": "invalid_content_type"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`nel-settings-edit.response.400.errors`; array of object, required)
  - `code` (`nel-settings-edit.response.400.errors.code`; integer, required) — Error or message code.
    - example: `1001`
  - `message` (`nel-settings-edit.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"missing_value"`
- `messages` (`nel-settings-edit.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`nel-settings-edit.response.400.messages.code`; integer, required) — Error or message code.
    - example: `1001`
  - `message` (`nel-settings-edit.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"missing_value"`
- `success` (`nel-settings-edit.response.400.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`nel-settings-edit.response.400.result`; object, optional, nullable) — Always null for error responses.

### 401

Authentication required

#### Example

```json
{
  "errors": [
    {
      "code": 1009,
      "message": "auth.not_authorized"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`nel-settings-edit.response.401.errors`; array of object, required)
  - `code` (`nel-settings-edit.response.401.errors.code`; integer, required) — Error or message code.
    - example: `1001`
  - `message` (`nel-settings-edit.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"missing_value"`
- `messages` (`nel-settings-edit.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`nel-settings-edit.response.401.messages.code`; integer, required) — Error or message code.
    - example: `1001`
  - `message` (`nel-settings-edit.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"missing_value"`
- `success` (`nel-settings-edit.response.401.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`nel-settings-edit.response.401.result`; object, optional, nullable) — Always null for error responses.

### 403

Insufficient permissions or NEL feature not enabled

#### Example

```json
{
  "errors": [
    {
      "code": 1010,
      "message": "auth.forbidden"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`nel-settings-edit.response.403.errors`; array of object, required)
  - `code` (`nel-settings-edit.response.403.errors.code`; integer, required) — Error or message code.
    - example: `1001`
  - `message` (`nel-settings-edit.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"missing_value"`
- `messages` (`nel-settings-edit.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`nel-settings-edit.response.403.messages.code`; integer, required) — Error or message code.
    - example: `1001`
  - `message` (`nel-settings-edit.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"missing_value"`
- `success` (`nel-settings-edit.response.403.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`nel-settings-edit.response.403.result`; object, optional, nullable) — Always null for error responses.

### 500

Internal server error

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "internal_error"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`nel-settings-edit.response.500.errors`; array of object, required)
  - `code` (`nel-settings-edit.response.500.errors.code`; integer, required) — Error or message code.
    - example: `1001`
  - `message` (`nel-settings-edit.response.500.errors.message`; string, required) — Human-readable message.
    - example: `"missing_value"`
- `messages` (`nel-settings-edit.response.500.messages`; array of object, required)
  - example: `[]`
  - `code` (`nel-settings-edit.response.500.messages.code`; integer, required) — Error or message code.
    - example: `1001`
  - `message` (`nel-settings-edit.response.500.messages.message`; string, required) — Human-readable message.
    - example: `"missing_value"`
- `success` (`nel-settings-edit.response.500.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`nel-settings-edit.response.500.result`; object, optional, nullable) — Always null for error responses.


Source: https://docs.cf-api-docs.workers.dev/api/zones/nel/methods/edit/index.md
