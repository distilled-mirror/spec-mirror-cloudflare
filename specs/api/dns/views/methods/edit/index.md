---
title: "Update Internal DNS View"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Internal DNS View

Path: API Reference › DNS › Views

`PATCH /accounts/{account_id}/dns_settings/views/{view_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dns_settings/views/{view_id}`

Update an existing Internal DNS View

Accepted token permissions (at least one required): `DNS View Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`dns-views-for-an-account-update-internal-dns-view.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `view_id` (`dns-views-for-an-account-update-internal-dns-view.path.view_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`dns-views-for-an-account-update-internal-dns-view.name`; string, optional) — The name of the view.
  - maxLength: `255` · minLength: `1` · example: `"my view"`
- `zones` (`dns-views-for-an-account-update-internal-dns-view.zones`; array of string, optional) — The list of zones linked to this view.
  - maxLength: `32` · minLength: `32`

## Example request

```json
{
  "name": "my view",
  "zones": [
    "372e67954025e0ba6aaa6d586b9e0b59"
  ]
}
```

## Code samples

### cf CLI

```cf
cf dns views edit <view-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dns_settings/views/$VIEW_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"created_time":"2014-01-01T05:20:00.12345Z","modified_time":"2014-01-01T05:20:00.12345Z","name":"my view"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.dns.settings.account.views.edit('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.dns.settings.account.views.edit(
    view_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/dns"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.DNS.Settings.Account.Views.Edit(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    dns.SettingAccountViewEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

### Terraform

```terraform
resource "cloudflare_account_dns_settings_internal_view" "example_account_dns_settings_internal_view" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "my view"
  zones = ["372e67954025e0ba6aaa6d586b9e0b59"]
}

# Import an existing cloudflare_account_dns_settings_internal_view:
# terraform import cloudflare_account_dns_settings_internal_view.example '<account_id>/<view_id>'
```

## Responses

### 200

Update Internal DNS View response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_time": "2014-01-01T05:20:00.12345Z",
    "modified_time": "2014-01-01T05:20:00.12345Z",
    "name": "my view",
    "zones": [
      "372e67954025e0ba6aaa6d586b9e0b59"
    ],
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  }
}
```

- `errors` (`dns-views-for-an-account-update-internal-dns-view.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-views-for-an-account-update-internal-dns-view.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-views-for-an-account-update-internal-dns-view.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-views-for-an-account-update-internal-dns-view.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-views-for-an-account-update-internal-dns-view.response.200.errors.source`; object, optional)
    - `pointer` (`dns-views-for-an-account-update-internal-dns-view.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-views-for-an-account-update-internal-dns-view.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-views-for-an-account-update-internal-dns-view.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-views-for-an-account-update-internal-dns-view.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-views-for-an-account-update-internal-dns-view.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-views-for-an-account-update-internal-dns-view.response.200.messages.source`; object, optional)
    - `pointer` (`dns-views-for-an-account-update-internal-dns-view.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-views-for-an-account-update-internal-dns-view.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dns-views-for-an-account-update-internal-dns-view.response.200.result`; object, optional)
  - `created_time` (`dns-views-for-an-account-update-internal-dns-view.response.200.result.created_time`; string, required) — When the view was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_time` (`dns-views-for-an-account-update-internal-dns-view.response.200.result.modified_time`; string, required) — When the view was last modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`dns-views-for-an-account-update-internal-dns-view.response.200.result.name`; string, required) — The name of the view.
    - maxLength: `255` · minLength: `1` · example: `"my view"`
  - `zones` (`dns-views-for-an-account-update-internal-dns-view.response.200.result.zones`; array of string, required) — The list of zones linked to this view.
    - maxLength: `32` · minLength: `32`
  - `id` (`dns-views-for-an-account-update-internal-dns-view.response.200.result.id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Update Internal DNS View response failure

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
  "success": false,
  "result": null
}
```

- `errors` (`dns-views-for-an-account-update-internal-dns-view.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-views-for-an-account-update-internal-dns-view.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`dns-views-for-an-account-update-internal-dns-view.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`dns-views-for-an-account-update-internal-dns-view.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/dns/views/methods/edit/index.md
