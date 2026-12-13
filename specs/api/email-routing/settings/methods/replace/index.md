---
title: "Apply Email Routing settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Apply Email Routing settings

Path: API Reference › Email Routing › Settings

`PUT /zones/{zone_id}/email/routing`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/email/routing`

Apply the provided settings to your Email Routing zone. Omitted settings retain their current values, as with PATCH.

Accepted token permissions (at least one required): `Zone Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`email-routing-settings-replace-email-routing-settings.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `enabled` (`email-routing-settings-replace-email-routing-settings.enabled`; boolean, optional) — State of your zone Email Routing settings. No-op on this endpoint - use `POST`/`DELETE /zones/{zone_id}/email/routing/dns`.
  - one of `true`, `false` · example: `true`
- `skip_wizard` (`email-routing-settings-replace-email-routing-settings.skip_wizard`; boolean, optional) — Flag to check if the user skipped the configuration wizard.
  - one of `true`, `false` · example: `true`
- `support_subaddress` (`email-routing-settings-replace-email-routing-settings.support_subaddress`; boolean, optional) — Whether subaddressing (plus-addressing) is honored when matching incoming mail against routing rules.
  - one of `true`, `false` · example: `true`

## Example request

```json
{
  "enabled": true,
  "skip_wizard": true,
  "support_subaddress": true
}
```

## Code samples

### cf CLI

```cf
cf email-routing settings replace
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/email/routing \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true,"skip_wizard":true,"support_subaddress":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const settings = await client.emailRouting.update({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(settings.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
settings = client.email_routing.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(settings.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/email_routing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  settings, err := client.EmailRouting.Update(context.TODO(), email_routing.EmailRoutingUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", settings.ID)
}

```

## Responses

### 200

Apply Email Routing settings response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created": "2014-01-02T02:20:00Z",
    "enabled": true,
    "id": "75610dab9e69410a82cf7e400a09ecec",
    "modified": "2014-01-02T02:20:00Z",
    "name": "example.net",
    "skip_wizard": true,
    "status": "ready",
    "support_subaddress": true,
    "tag": "75610dab9e69410a82cf7e400a09ecec"
  }
}
```

- `errors` (`email-routing-settings-replace-email-routing-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-settings-replace-email-routing-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-settings-replace-email-routing-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`email-routing-settings-replace-email-routing-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-routing-settings-replace-email-routing-settings.response.200.errors.source`; object, optional)
    - `pointer` (`email-routing-settings-replace-email-routing-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-routing-settings-replace-email-routing-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-settings-replace-email-routing-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-settings-replace-email-routing-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`email-routing-settings-replace-email-routing-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-routing-settings-replace-email-routing-settings.response.200.messages.source`; object, optional)
    - `pointer` (`email-routing-settings-replace-email-routing-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`email-routing-settings-replace-email-routing-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email-routing-settings-replace-email-routing-settings.response.200.result`; object, optional)
  - `enabled` (`email-routing-settings-replace-email-routing-settings.response.200.result.enabled`; boolean, required) — State of the zone settings for Email Routing.
    - one of `true`, `false` · example: `true`
  - `id` (`email-routing-settings-replace-email-routing-settings.response.200.result.id`; string, required) — Email Routing settings identifier.
    - maxLength: `32` · example: `"75610dab9e69410a82cf7e400a09ecec"`
  - `name` (`email-routing-settings-replace-email-routing-settings.response.200.result.name`; string, required) — Domain of your zone.
    - example: `"example.net"`
  - `created` (`email-routing-settings-replace-email-routing-settings.response.200.result.created`; string, optional) — The date and time the settings have been created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `modified` (`email-routing-settings-replace-email-routing-settings.response.200.result.modified`; string, optional) — The date and time the settings have been modified.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `skip_wizard` (`email-routing-settings-replace-email-routing-settings.response.200.result.skip_wizard`; boolean, optional) — Flag to check if the user skipped the configuration wizard.
    - one of `true`, `false` · example: `true`
  - `status` (`email-routing-settings-replace-email-routing-settings.response.200.result.status`; string, optional) — Show the state of your account, and the type or configuration error.
    - one of `"ready"`, `"unconfigured"`, `"misconfigured"`, `"misconfigured/locked"`, `"unlocked"` · example: `"ready"`
  - `support_subaddress` (`email-routing-settings-replace-email-routing-settings.response.200.result.support_subaddress`; boolean, optional) — Whether subaddressing (plus-addressing) is honored when matching incoming mail against routing rules.
    - one of `true`, `false` · example: `true`
  - `tag` (`email-routing-settings-replace-email-routing-settings.response.200.result.tag`; string, optional, deprecated) — Email Routing settings tag. (Deprecated, replaced by Email Routing settings identifier)
    - maxLength: `32` · example: `"75610dab9e69410a82cf7e400a09ecec"`

### 403

Authentication error or missing zone email routing settings update permission.


Source: https://docs.cf-api-docs.workers.dev/api/email-routing/settings/methods/replace/index.md
