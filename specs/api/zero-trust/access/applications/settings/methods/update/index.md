---
title: "Update Access application settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Access application settings

Path: API Reference › Zero Trust › Access › Applications › Settings

`PUT /{account_or_zone}/{account_or_zone_id}/access/apps/{app_id}/settings`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/apps/{app_id}/settings`

Updates Access application settings.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-applications-put-update-access-application-settings.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `app_id` (`access-applications-put-update-access-application-settings.path.app_id`; any of, required)
  - any of the following: `access_identifier`, `access_uuid`
- `account_or_zone_id` (`access-applications-put-update-access-application-settings.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `allow_iframe` (`access-applications-put-update-access-application-settings.allow_iframe`; boolean, optional) — Enables loading application content in an iFrame.
  - example: `true`
- `skip_interstitial` (`access-applications-put-update-access-application-settings.skip_interstitial`; boolean, optional) — Enables automatic authentication through cloudflared.
  - example: `true`

## Example request

```json
{
  "allow_iframe": true,
  "skip_interstitial": true
}
```

## Code samples

### cf CLI

```cf
cf zero-trust access applications settings update <app-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/apps/$APP_ID/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"allow_iframe":true,"skip_interstitial":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const setting = await client.zeroTrust.access.applications.settings.update(
  '023e105f4ecef8ad9ca31a8372d0c353',
  { account_id: 'account_id' },
);

console.log(setting.allow_iframe);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
setting = client.zero_trust.access.applications.settings.update(
    app_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="account_id",
)
print(setting.allow_iframe)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  setting, err := client.ZeroTrust.Access.Applications.Settings.Update(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    zero_trust.AccessApplicationSettingUpdateParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", setting.AllowIframe)
}

```

## Responses

### 202

Update Access application settings response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "allow_iframe": true,
    "skip_interstitial": true
  }
}
```

- `errors` (`access-applications-put-update-access-application-settings.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-applications-put-update-access-application-settings.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-applications-put-update-access-application-settings.response.202.errors.message`; string, required)
  - `documentation_url` (`access-applications-put-update-access-application-settings.response.202.errors.documentation_url`; string, optional)
  - `source` (`access-applications-put-update-access-application-settings.response.202.errors.source`; object, optional)
    - `pointer` (`access-applications-put-update-access-application-settings.response.202.errors.source.pointer`; string, optional)
- `messages` (`access-applications-put-update-access-application-settings.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-applications-put-update-access-application-settings.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-applications-put-update-access-application-settings.response.202.messages.message`; string, required)
  - `documentation_url` (`access-applications-put-update-access-application-settings.response.202.messages.documentation_url`; string, optional)
  - `source` (`access-applications-put-update-access-application-settings.response.202.messages.source`; object, optional)
    - `pointer` (`access-applications-put-update-access-application-settings.response.202.messages.source.pointer`; string, optional)
- `success` (`access-applications-put-update-access-application-settings.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-applications-put-update-access-application-settings.response.202.result`; object, optional)
  - `allow_iframe` (`access-applications-put-update-access-application-settings.response.202.result.allow_iframe`; boolean, optional) — Enables loading application content in an iFrame.
    - example: `true`
  - `skip_interstitial` (`access-applications-put-update-access-application-settings.response.202.result.skip_interstitial`; boolean, optional) — Enables automatic authentication through cloudflared.
    - example: `true`

### 4XX

Update Access application settings response failure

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

- `errors` (`access-applications-put-update-access-application-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-applications-put-update-access-application-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-applications-put-update-access-application-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-applications-put-update-access-application-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/applications/settings/methods/update/index.md
