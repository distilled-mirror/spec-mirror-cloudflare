---
title: "List Apps"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Apps

Path: API Reference › Magic Transit › Apps

`GET /accounts/{account_id}/magic/apps`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/apps`

Lists Apps associated with an account.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`, `Magic Transit Read`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-account-apps-list-apps.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf magic-transit apps list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/apps \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const appListResponse of client.magicTransit.apps.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(appListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.magic_transit.apps.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page)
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
  page, err := client.MagicTransit.Apps.List(context.TODO(), magic_transit.AppListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List Apps response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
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
    }
  ],
  "success": true
}
```

- `errors` (`magic-account-apps-list-apps.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-account-apps-list-apps.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-account-apps-list-apps.response.200.errors.message`; string, required)
- `messages` (`magic-account-apps-list-apps.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-account-apps-list-apps.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-account-apps-list-apps.response.200.messages.message`; string, required)
- `result` (`magic-account-apps-list-apps.response.200.result`; array of magic\_app, required)
  - every option has:
    - `hostnames` (`<option>.hostnames`; array of string, optional) — FQDNs to associate with traffic decisions.
    - `ip_subnets` (`<option>.ip_subnets`; array of unknown, optional) — IPv4 CIDRs to associate with traffic decisions. (IPv6 CIDRs are currently unsupported)
    - `name` (`<option>.name`; string, optional) — Display name for the app.
      - example: `"Cloudflare Dashboard"`
    - `source_subnets` (`<option>.source_subnets`; array of unknown, optional) — IPv4 CIDRs to associate with traffic decisions. (IPv6 CIDRs are currently unsupported)
    - `type` (`<option>.type`; string, optional) — Category of the app.
      - example: `"Development"`
  - one of the following, each adding:
    - `magic_account_app`
      - `account_app_id` (`magic_account_app.account_app_id`; string, required) — Magic account app ID.
        - example: `"ac60d3d0435248289d446cedd870bcf4"`
    - `magic_managed_app`
      - `managed_app_id` (`magic_managed_app.managed_app_id`; string, required) — Managed app ID.
        - example: `"cloudflare"`
- `success` (`magic-account-apps-list-apps.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

List Apps response failure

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

- `errors` (`magic-account-apps-list-apps.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-account-apps-list-apps.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-account-apps-list-apps.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-account-apps-list-apps.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/apps/methods/list/index.md
