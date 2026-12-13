---
title: "Update CSAM Scanner setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update CSAM Scanner setting

Path: API Reference › CSAM Scanner

`PATCH /zones/{zone_id}/settings/csam_scanner_third_party`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/csam_scanner_third_party`

Update the CSAM Scanner configuration for a zone. Allows enabling or
disabling CSAM scanning, updating the notification email, and
configuring scanning sources.

This is a partial update: fields omitted from `value` keep their
current setting, and `sources` is merged per source (`null` clears
all sources). Send an empty `email` to clear the notification
address.

When a new email is provided, email verification is triggered
automatically. The `enabled` field is a toggle; the server may
adjust it based on whether the notification email is verified.

Returns 403 if the zone or account is locked by Trust & Safety.

Accepted token permissions (at least one required): `Zone Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`csam-scanner-update-setting.path.zone_id`; string, required) — Identifier for the zone.
  - maxLength: `32` · minLength: `1` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `id` (`csam-scanner-update-setting.id`; string, optional) — The feature identifier.
  - one of `"csam_scanner"` · example: `"csam_scanner"`
- `value` (`csam-scanner-update-setting.value`; object, optional) — Writable CSAM Scanner feature configuration values.
  - `email` (`csam-scanner-update-setting.value.email`; string, optional) — Notification email address for CSAM scan results. When changed, email verification is triggered automatically.
    - maxLength: `254` · example: `"user@example.com"`
  - `enabled` (`csam-scanner-update-setting.value.enabled`; boolean, optional) — Whether CSAM scanning is enabled for this zone.
    - example: `true`
  - `resend_email` (`csam-scanner-update-setting.value.resend_email`; boolean, optional) — Set to true to trigger re-sending the email verification. Write-only; never appears in responses (omitted when false).
    - example: `true`
  - `sources` (`csam-scanner-update-setting.value.sources`; map of boolean, optional) — Map of scanning sources and their enabled state.
    - example: `{"source1":true}`

## Example request

```json
{
  "id": "csam_scanner",
  "value": {
    "email": "user@example.com",
    "enabled": true,
    "resend_email": true,
    "sources": {
      "source1": true
    }
  }
}
```

## Code samples

### cf CLI

```cf
cf csam-scanner edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/csam_scanner_third_party \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"id":"csam_scanner"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.csamScanner.edit({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.csam_scanner.edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/csam_scanner"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.CsamScanner.Edit(context.TODO(), csam_scanner.CsamScannerEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

CSAM Scanner setting updated

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "success"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "success"
    }
  ],
  "result": {
    "editable": true,
    "id": "csam_scanner",
    "modified_on": "2019-08-24T14:15:22Z",
    "value": {
      "email": "**********",
      "email_state": "valid",
      "enabled": true,
      "sources": {
        "source1": true
      },
      "zone_plan": "ent"
    }
  },
  "success": true
}
```

- `errors` (`csam-scanner-update-setting.response.200.errors`; array of object, required)
  - `code` (`csam-scanner-update-setting.response.200.errors.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-update-setting.response.200.errors.message`; string, required)
    - example: `"success"`
- `messages` (`csam-scanner-update-setting.response.200.messages`; array of object, required)
  - `code` (`csam-scanner-update-setting.response.200.messages.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-update-setting.response.200.messages.message`; string, required)
    - example: `"success"`
- `success` (`csam-scanner-update-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`csam-scanner-update-setting.response.200.result`; object, optional) — CSAM Scanner configuration for a zone.
  - `editable` (`csam-scanner-update-setting.response.200.result.editable`; boolean, optional) — Whether the feature state can be changed. When false, the zone or account may be locked by Trust & Safety.
    - example: `true`
  - `id` (`csam-scanner-update-setting.response.200.result.id`; string, optional) — The feature identifier.
    - one of `"csam_scanner"` · example: `"csam_scanner"`
  - `modified_on` (`csam-scanner-update-setting.response.200.result.modified_on`; string, optional, nullable) — When the setting was last modified. Currently always null as the server does not populate this field.
    - format: `date-time`
  - `value` (`csam-scanner-update-setting.response.200.result.value`; object, optional) — The CSAM Scanner feature configuration values. Contains the notification email and scanning enablement settings.
    - `email` (`csam-scanner-update-setting.response.200.result.value.email`; string, optional) — Notification email address for CSAM scan results. Masked in responses unless explicitly unmasked via admin endpoint.
      - maxLength: `254` · example: `"**********"`
    - `email_state` (`csam-scanner-update-setting.response.200.result.value.email_state`; string, optional) — Current verification state of the notification email.
      - one of `"valid"`, `"pending"`, `"unverified"` · example: `"valid"`
    - `enabled` (`csam-scanner-update-setting.response.200.result.value.enabled`; boolean, optional) — Whether CSAM scanning is enabled for this zone.
      - example: `true`
    - `sources` (`csam-scanner-update-setting.response.200.result.value.sources`; map of boolean, optional) — Map of scanning sources and their enabled state.
      - example: `{"source1":true}`
    - `zone_plan` (`csam-scanner-update-setting.response.200.result.value.zone_plan`; string, optional) — The zone's plan level.
      - example: `"ent"`

### 400

Bad request - validation failure or malformed request body

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "success"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`csam-scanner-update-setting.response.400.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`csam-scanner-update-setting.response.400.errors.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-update-setting.response.400.errors.message`; string, required)
    - example: `"success"`
- `messages` (`csam-scanner-update-setting.response.400.messages`; array of object, required)
  - `code` (`csam-scanner-update-setting.response.400.messages.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-update-setting.response.400.messages.message`; string, required)
    - example: `"success"`
- `success` (`csam-scanner-update-setting.response.400.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`csam-scanner-update-setting.response.400.result`; object, optional, nullable)

### 401

Unauthorized

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "success"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`csam-scanner-update-setting.response.401.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`csam-scanner-update-setting.response.401.errors.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-update-setting.response.401.errors.message`; string, required)
    - example: `"success"`
- `messages` (`csam-scanner-update-setting.response.401.messages`; array of object, required)
  - `code` (`csam-scanner-update-setting.response.401.messages.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-update-setting.response.401.messages.message`; string, required)
    - example: `"success"`
- `success` (`csam-scanner-update-setting.response.401.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`csam-scanner-update-setting.response.401.result`; object, optional, nullable)

### 403

Forbidden - zone or account is locked

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "success"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`csam-scanner-update-setting.response.403.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`csam-scanner-update-setting.response.403.errors.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-update-setting.response.403.errors.message`; string, required)
    - example: `"success"`
- `messages` (`csam-scanner-update-setting.response.403.messages`; array of object, required)
  - `code` (`csam-scanner-update-setting.response.403.messages.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-update-setting.response.403.messages.message`; string, required)
    - example: `"success"`
- `success` (`csam-scanner-update-setting.response.403.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`csam-scanner-update-setting.response.403.result`; object, optional, nullable)

### 404

Zone not found

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "success"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`csam-scanner-update-setting.response.404.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`csam-scanner-update-setting.response.404.errors.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-update-setting.response.404.errors.message`; string, required)
    - example: `"success"`
- `messages` (`csam-scanner-update-setting.response.404.messages`; array of object, required)
  - `code` (`csam-scanner-update-setting.response.404.messages.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-update-setting.response.404.messages.message`; string, required)
    - example: `"success"`
- `success` (`csam-scanner-update-setting.response.404.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`csam-scanner-update-setting.response.404.result`; object, optional, nullable)

### 500

Internal server error

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [
    {
      "code": 1000,
      "message": "success"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`csam-scanner-update-setting.response.500.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`csam-scanner-update-setting.response.500.errors.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-update-setting.response.500.errors.message`; string, required)
    - example: `"success"`
- `messages` (`csam-scanner-update-setting.response.500.messages`; array of object, required)
  - `code` (`csam-scanner-update-setting.response.500.messages.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-update-setting.response.500.messages.message`; string, required)
    - example: `"success"`
- `success` (`csam-scanner-update-setting.response.500.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`csam-scanner-update-setting.response.500.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/csam-scanner/methods/edit/index.md
