---
title: "Delete Account App"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Account App

Path: API Reference › Magic Transit › Apps

`DELETE /accounts/{account_id}/magic/apps/{account_app_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/apps/{account_app_id}`

Deletes specific Account App.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-account-apps-delete-app.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_app_id` (`magic-account-apps-delete-app.path.account_app_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf magic-transit apps delete <account-app-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/apps/$ACCOUNT_APP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const app = await client.magicTransit.apps.delete('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(app.account_app_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
app = client.magic_transit.apps.delete(
    account_app_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(app.account_app_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/magic_transit"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  app, err := client.MagicTransit.Apps.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    magic_transit.AppDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", app.AccountAppID)
}

```

## Responses

### 200

Delete App response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "account_app_id": "ac60d3d0435248289d446cedd870bcf4",
    "hostnames": [
      "auth.cloudflare.com"
    ],
    "ip_subnets": [
      "1.1.1.1/32"
    ],
    "name": "Cloudflare Dashboard",
    "source_subnets": [
      "1.1.1.1/32"
    ],
    "type": "Development"
  },
  "success": true
}
```

- `errors` (`magic-account-apps-delete-app.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-account-apps-delete-app.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-account-apps-delete-app.response.200.errors.message`; string, required)
- `messages` (`magic-account-apps-delete-app.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-account-apps-delete-app.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-account-apps-delete-app.response.200.messages.message`; string, required)
- `result` (`magic-account-apps-delete-app.response.200.result`; object, required) — Custom app defined for an account.
  - `account_app_id` (`magic-account-apps-delete-app.response.200.result.account_app_id`; string, required) — Magic account app ID.
    - example: `"ac60d3d0435248289d446cedd870bcf4"`
  - `hostnames` (`magic-account-apps-delete-app.response.200.result.hostnames`; array of string, optional) — FQDNs to associate with traffic decisions.
  - `ip_subnets` (`magic-account-apps-delete-app.response.200.result.ip_subnets`; array of unknown, optional) — IPv4 CIDRs to associate with traffic decisions. (IPv6 CIDRs are currently unsupported)
  - `name` (`magic-account-apps-delete-app.response.200.result.name`; string, optional) — Display name for the app.
    - example: `"Cloudflare Dashboard"`
  - `source_subnets` (`magic-account-apps-delete-app.response.200.result.source_subnets`; array of unknown, optional) — IPv4 CIDRs to associate with traffic decisions. (IPv6 CIDRs are currently unsupported)
  - `type` (`magic-account-apps-delete-app.response.200.result.type`; string, optional) — Category of the app.
    - example: `"Development"`
- `success` (`magic-account-apps-delete-app.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Delete App response failure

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

- `errors` (`magic-account-apps-delete-app.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-account-apps-delete-app.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-account-apps-delete-app.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-account-apps-delete-app.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/apps/methods/delete/index.md
