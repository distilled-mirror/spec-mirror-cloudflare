---
title: "Rotate Secret for a Turnstile Widget"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Rotate Secret for a Turnstile Widget

Path: API Reference › Turnstile › Widgets

`POST /accounts/{account_id}/challenges/widgets/{sitekey}/rotate_secret`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/challenges/widgets/{sitekey}/rotate_secret`

Generates a new secret key for this widget. If `invalidate_immediately`
is set to `false`, the previous secret remains valid for 2 hours.

Note that secrets cannot be rotated again during the grace period.

Accepted token permissions (at least one required): `Turnstile Sites Write`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`accounts-turnstile-widget-rotate-secret.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `sitekey` (`accounts-turnstile-widget-rotate-secret.path.sitekey`; string, required) — Unique identifier for a Turnstile widget.
  - maxLength: `32` · example: `"0x4AAF00AAAABn0R22HWm-YUc"`

## Request body

_Required._

- `invalidate_immediately` (`accounts-turnstile-widget-rotate-secret.invalidate_immediately`; boolean, optional) — If `invalidate_immediately` is set to `false`, the previous secret will remain valid for two hours. Otherwise, the secret is immediately invalidated, and requests using it will be rejected.
  - default: `false`

## Example request

```json
{
  "invalidate_immediately": false
}
```

## Code samples

### cf CLI

```cf
cf turnstile widgets rotate-secret <sitekey>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/challenges/widgets/$SITEKEY/rotate_secret \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const widget = await client.turnstile.widgets.rotateSecret('0x4AAF00AAAABn0R22HWm-YUc', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(widget.ephemeral_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
widget = client.turnstile.widgets.rotate_secret(
    sitekey="0x4AAF00AAAABn0R22HWm-YUc",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(widget.ephemeral_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/turnstile"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  widget, err := client.Turnstile.Widgets.RotateSecret(
    context.TODO(),
    "0x4AAF00AAAABn0R22HWm-YUc",
    turnstile.WidgetRotateSecretParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", widget.EphemeralID)
}

```

## Responses

### 200

Rotate Secret Response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "bot_fight_mode": false,
    "clearance_level": "interactive",
    "created_on": "2014-01-01T05:20:00.123123Z",
    "deployed_via": "wrangler",
    "domains": [
      "203.0.113.1",
      "cloudflare.com",
      "blog.example.com"
    ],
    "ephemeral_id": false,
    "last_modified_via": "dashboard",
    "mode": "invisible",
    "modified_on": "2014-01-01T05:20:00.123123Z",
    "name": "blog.cloudflare.com login form",
    "offlabel": false,
    "region": "world",
    "secret": "0x4AAF00AAAABn0R22HWm098HVBjhdsYUc",
    "sitekey": "0x4AAF00AAAABn0R22HWm-YUc"
  }
}
```

- `errors` (`accounts-turnstile-widget-rotate-secret.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`accounts-turnstile-widget-rotate-secret.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`accounts-turnstile-widget-rotate-secret.response.200.errors.message`; string, required)
- `messages` (`accounts-turnstile-widget-rotate-secret.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`accounts-turnstile-widget-rotate-secret.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`accounts-turnstile-widget-rotate-secret.response.200.messages.message`; string, required)
- `success` (`accounts-turnstile-widget-rotate-secret.response.200.success`; boolean, required) — Whether the API call was successful
  - example: `true`
- `result` (`accounts-turnstile-widget-rotate-secret.response.200.result`; object, optional) — A Turnstile widget's detailed configuration
  - `bot_fight_mode` (`accounts-turnstile-widget-rotate-secret.response.200.result.bot_fight_mode`; boolean, required) — If bot_fight_mode is set to `true`, Cloudflare issues computationally expensive challenges in response to malicious bots (ENT only).
    - example: `false`
  - `clearance_level` (`accounts-turnstile-widget-rotate-secret.response.200.result.clearance_level`; string, required) — If Turnstile is embedded on a Cloudflare site and the widget should grant challenge clearance, this setting can determine the clearance level to be set
    - one of `"no_clearance"`, `"jschallenge"`, `"managed"`, `"interactive"` · example: `"interactive"`
  - `created_on` (`accounts-turnstile-widget-rotate-secret.response.200.result.created_on`; string, required) — When the widget was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.123123Z"`
  - `domains` (`accounts-turnstile-widget-rotate-secret.response.200.result.domains`; array of string, required)
    - maxLength: `10` · example: `["203.0.113.1","cloudflare.com","blog.example.com"]`
  - `ephemeral_id` (`accounts-turnstile-widget-rotate-secret.response.200.result.ephemeral_id`; boolean, required) — Return the Ephemeral ID in /siteverify (ENT only).
    - example: `false`
  - `mode` (`accounts-turnstile-widget-rotate-secret.response.200.result.mode`; string, required) — Widget Mode
    - one of `"non-interactive"`, `"invisible"`, `"managed"` · example: `"invisible"`
  - `modified_on` (`accounts-turnstile-widget-rotate-secret.response.200.result.modified_on`; string, required) — When the widget was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.123123Z"`
  - `name` (`accounts-turnstile-widget-rotate-secret.response.200.result.name`; string, required) — Human readable widget name. Not unique. Cloudflare suggests that you set this to a meaningful string to make it easier to identify your widget, and where it is used.
    - maxLength: `254` · minLength: `1` · example: `"blog.cloudflare.com login form"`
  - `offlabel` (`accounts-turnstile-widget-rotate-secret.response.200.result.offlabel`; boolean, required) — Do not show any Cloudflare branding on the widget (ENT only).
    - example: `false`
  - `region` (`accounts-turnstile-widget-rotate-secret.response.200.result.region`; string, required) — Region where this widget can be used. This cannot be changed after creation.
    - one of `"world"`, `"china"` · default: `"world"`
  - `secret` (`accounts-turnstile-widget-rotate-secret.response.200.result.secret`; string, required) — Secret key for this widget.
    - example: `"0x4AAF00AAAABn0R22HWm098HVBjhdsYUc"`
  - `sitekey` (`accounts-turnstile-widget-rotate-secret.response.200.result.sitekey`; string, required) — Unique identifier for a Turnstile widget.
    - maxLength: `32` · example: `"0x4AAF00AAAABn0R22HWm-YUc"`
  - `deployed_via` (`accounts-turnstile-widget-rotate-secret.response.200.result.deployed_via`; string, optional) — Origin that created this widget, recorded at creation time and immutable afterward. Server-derived from the create request; not client-settable. Omitted from the response for widgets created before this field existed.
    - one of `"wrangler"`, `"dashboard"`, `"spin"`, `"api"`, `"unknown"` · example: `"wrangler"`
  - `last_modified_via` (`accounts-turnstile-widget-rotate-secret.response.200.result.last_modified_via`; string, optional) — Origin of the most recent mutation (create, update, delete, or secret rotation). Server-derived; not client-settable. Omitted for widgets last mutated before this field existed.
    - one of `"wrangler"`, `"dashboard"`, `"spin"`, `"api"`, `"unknown"` · example: `"dashboard"`

### 4XX

Rotate Secret Response Error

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
  "result": {},
  "success": false
}
```

- `errors` (`accounts-turnstile-widget-rotate-secret.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`accounts-turnstile-widget-rotate-secret.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`accounts-turnstile-widget-rotate-secret.response.4XX.result`; object, required, nullable)
- `success` (`accounts-turnstile-widget-rotate-secret.response.4XX.success`; boolean, required) — Whether the API call was successful
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/turnstile/widgets/methods/rotate-secret/index.md
