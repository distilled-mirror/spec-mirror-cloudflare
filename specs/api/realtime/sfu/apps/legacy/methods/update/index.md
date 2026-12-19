---
title: "Update SFU app details (deprecated endpoint)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update SFU app details (deprecated endpoint)

> **Deprecated.**

Path: API Reference › Realtime › SFU › Apps › Legacy

`PUT /accounts/{account_id}/calls/apps/{app_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/calls/apps/{app_id}`

Updates details for a single Realtime SFU app. Deprecated. Use `PUT /accounts/{account_id}/realtime/sfu_apps/{app_id}` instead (requires Realtime API token permissions rather than Calls permissions). Scheduled for removal on 2027-09-15.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`, `Calls Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `app_id` (`calls-apps-update-app-details.path.app_id`; string, required) — A Cloudflare-generated unique identifier for a item.
  - maxLength: `32` · minLength: `32` · example: `"2a95132c15732412d22c1476fa83f27a"`
- `account_id` (`calls-apps-update-app-details.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`calls-apps-update-app-details.name`; string, optional) — A short description of a Realtime SFU app, not shown to end users.
  - default: `""` · example: `"production-realtime-app"`

## Example request

```json
{
  "name": "production-realtime-app"
}
```

## Code samples

### cf CLI

```cf
cf realtime sfu apps update <app-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/calls/apps/$APP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"production-realtime-app"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const sfu = await client.calls.sfu.update('2a95132c15732412d22c1476fa83f27a', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(sfu.uid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
sfu = client.calls.sfu.update(
    app_id="2a95132c15732412d22c1476fa83f27a",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(sfu.uid)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/calls"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  sfu, err := client.Calls.SFU.Update(
    context.TODO(),
    "2a95132c15732412d22c1476fa83f27a",
    calls.SFUUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", sfu.UID)
}

```

### Terraform

```terraform
resource "cloudflare_calls_sfu_app" "example_calls_sfu_app" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "production-realtime-app"
}
```

## Responses

### 200

Edit app details response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created": "2014-01-02T02:20:00Z",
    "modified": "2014-01-02T02:20:00Z",
    "name": "production-realtime-app",
    "uid": "2a95132c15732412d22c1476fa83f27a"
  }
}
```

- `errors` (`calls-apps-update-app-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`calls-apps-update-app-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`calls-apps-update-app-details.response.200.errors.message`; string, required)
  - `documentation_url` (`calls-apps-update-app-details.response.200.errors.documentation_url`; string, optional)
  - `source` (`calls-apps-update-app-details.response.200.errors.source`; object, optional)
    - `pointer` (`calls-apps-update-app-details.response.200.errors.source.pointer`; string, optional)
- `messages` (`calls-apps-update-app-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`calls-apps-update-app-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`calls-apps-update-app-details.response.200.messages.message`; string, required)
  - `documentation_url` (`calls-apps-update-app-details.response.200.messages.documentation_url`; string, optional)
  - `source` (`calls-apps-update-app-details.response.200.messages.source`; object, optional)
    - `pointer` (`calls-apps-update-app-details.response.200.messages.source.pointer`; string, optional)
- `success` (`calls-apps-update-app-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`calls-apps-update-app-details.response.200.result`; object, optional)
  - `created` (`calls-apps-update-app-details.response.200.result.created`; string, required) — The date and time the item was created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `modified` (`calls-apps-update-app-details.response.200.result.modified`; string, required) — The date and time the item was last modified.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `name` (`calls-apps-update-app-details.response.200.result.name`; string, required) — A short description of a Realtime SFU app, not shown to end users.
    - default: `""` · example: `"production-realtime-app"`
  - `uid` (`calls-apps-update-app-details.response.200.result.uid`; string, required) — A Cloudflare-generated unique identifier for a item.
    - maxLength: `32` · minLength: `32` · example: `"2a95132c15732412d22c1476fa83f27a"`

### 4XX

Edit app details response failure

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

- `errors` (`calls-apps-update-app-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`calls-apps-update-app-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`calls-apps-update-app-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`calls-apps-update-app-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/sfu/apps/legacy/methods/update/index.md
