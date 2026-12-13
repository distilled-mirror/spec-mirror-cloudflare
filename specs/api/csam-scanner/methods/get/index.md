---
title: "Get CSAM Scanner setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get CSAM Scanner setting

Path: API Reference › CSAM Scanner

`GET /zones/{zone_id}/settings/csam_scanner_third_party`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/csam_scanner_third_party`

Retrieve the current CSAM Scanner configuration for a zone.

The notification email is masked by default in responses.

Accepted token permissions (at least one required): `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`csam-scanner-get-setting.path.zone_id`; string, required) — Identifier for the zone.
  - maxLength: `32` · minLength: `1` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf csam-scanner get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/csam_scanner_third_party \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const csamScanner = await client.csamScanner.get({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(csamScanner.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
csam_scanner = client.csam_scanner.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(csam_scanner.id)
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
  csamScanner, err := client.CsamScanner.Get(context.TODO(), csam_scanner.CsamScannerGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", csamScanner.ID)
}

```

## Responses

### 200

CSAM Scanner setting response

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

- `errors` (`csam-scanner-get-setting.response.200.errors`; array of object, required)
  - `code` (`csam-scanner-get-setting.response.200.errors.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-get-setting.response.200.errors.message`; string, required)
    - example: `"success"`
- `messages` (`csam-scanner-get-setting.response.200.messages`; array of object, required)
  - `code` (`csam-scanner-get-setting.response.200.messages.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-get-setting.response.200.messages.message`; string, required)
    - example: `"success"`
- `success` (`csam-scanner-get-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`csam-scanner-get-setting.response.200.result`; object, optional) — CSAM Scanner configuration for a zone.
  - `editable` (`csam-scanner-get-setting.response.200.result.editable`; boolean, optional) — Whether the feature state can be changed. When false, the zone or account may be locked by Trust & Safety.
    - example: `true`
  - `id` (`csam-scanner-get-setting.response.200.result.id`; string, optional) — The feature identifier.
    - one of `"csam_scanner"` · example: `"csam_scanner"`
  - `modified_on` (`csam-scanner-get-setting.response.200.result.modified_on`; string, optional, nullable) — When the setting was last modified. Currently always null as the server does not populate this field.
    - format: `date-time`
  - `value` (`csam-scanner-get-setting.response.200.result.value`; object, optional) — The CSAM Scanner feature configuration values. Contains the notification email and scanning enablement settings.
    - `email` (`csam-scanner-get-setting.response.200.result.value.email`; string, optional) — Notification email address for CSAM scan results. Masked in responses unless explicitly unmasked via admin endpoint.
      - maxLength: `254` · example: `"**********"`
    - `email_state` (`csam-scanner-get-setting.response.200.result.value.email_state`; string, optional) — Current verification state of the notification email.
      - one of `"valid"`, `"pending"`, `"unverified"` · example: `"valid"`
    - `enabled` (`csam-scanner-get-setting.response.200.result.value.enabled`; boolean, optional) — Whether CSAM scanning is enabled for this zone.
      - example: `true`
    - `sources` (`csam-scanner-get-setting.response.200.result.value.sources`; map of boolean, optional) — Map of scanning sources and their enabled state.
      - example: `{"source1":true}`
    - `zone_plan` (`csam-scanner-get-setting.response.200.result.value.zone_plan`; string, optional) — The zone's plan level.
      - example: `"ent"`

### 400

Bad request - malformed zone ID in URL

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

- `errors` (`csam-scanner-get-setting.response.400.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`csam-scanner-get-setting.response.400.errors.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-get-setting.response.400.errors.message`; string, required)
    - example: `"success"`
- `messages` (`csam-scanner-get-setting.response.400.messages`; array of object, required)
  - `code` (`csam-scanner-get-setting.response.400.messages.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-get-setting.response.400.messages.message`; string, required)
    - example: `"success"`
- `success` (`csam-scanner-get-setting.response.400.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`csam-scanner-get-setting.response.400.result`; object, optional, nullable)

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

- `errors` (`csam-scanner-get-setting.response.401.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`csam-scanner-get-setting.response.401.errors.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-get-setting.response.401.errors.message`; string, required)
    - example: `"success"`
- `messages` (`csam-scanner-get-setting.response.401.messages`; array of object, required)
  - `code` (`csam-scanner-get-setting.response.401.messages.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-get-setting.response.401.messages.message`; string, required)
    - example: `"success"`
- `success` (`csam-scanner-get-setting.response.401.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`csam-scanner-get-setting.response.401.result`; object, optional, nullable)

### 403

Forbidden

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

- `errors` (`csam-scanner-get-setting.response.403.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`csam-scanner-get-setting.response.403.errors.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-get-setting.response.403.errors.message`; string, required)
    - example: `"success"`
- `messages` (`csam-scanner-get-setting.response.403.messages`; array of object, required)
  - `code` (`csam-scanner-get-setting.response.403.messages.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-get-setting.response.403.messages.message`; string, required)
    - example: `"success"`
- `success` (`csam-scanner-get-setting.response.403.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`csam-scanner-get-setting.response.403.result`; object, optional, nullable)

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

- `errors` (`csam-scanner-get-setting.response.404.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`csam-scanner-get-setting.response.404.errors.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-get-setting.response.404.errors.message`; string, required)
    - example: `"success"`
- `messages` (`csam-scanner-get-setting.response.404.messages`; array of object, required)
  - `code` (`csam-scanner-get-setting.response.404.messages.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-get-setting.response.404.messages.message`; string, required)
    - example: `"success"`
- `success` (`csam-scanner-get-setting.response.404.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`csam-scanner-get-setting.response.404.result`; object, optional, nullable)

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

- `errors` (`csam-scanner-get-setting.response.500.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`csam-scanner-get-setting.response.500.errors.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-get-setting.response.500.errors.message`; string, required)
    - example: `"success"`
- `messages` (`csam-scanner-get-setting.response.500.messages`; array of object, required)
  - `code` (`csam-scanner-get-setting.response.500.messages.code`; integer, required)
    - example: `1000`
  - `message` (`csam-scanner-get-setting.response.500.messages.message`; string, required)
    - example: `"success"`
- `success` (`csam-scanner-get-setting.response.500.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`csam-scanner-get-setting.response.500.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/csam-scanner/methods/get/index.md
