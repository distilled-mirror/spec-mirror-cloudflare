---
title: "List apps (deprecated endpoint)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List apps (deprecated endpoint)

> **Deprecated.**

Path: API Reference › Realtime › SFU › Apps › Legacy

`GET /accounts/{account_id}/calls/apps`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/calls/apps`

Lists all Realtime SFU apps in the Cloudflare account. Deprecated. Use `GET /accounts/{account_id}/realtime/sfu_apps` instead (requires Realtime API token permissions rather than Calls permissions). Scheduled for removal on 2027-09-15.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`, `Calls Write`, `Calls Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`calls-apps-list.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf realtime sfu apps list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/calls/apps \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const sfuListResponse of client.calls.sfu.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(sfuListResponse.uid);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.calls.sfu.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.uid)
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
  page, err := client.Calls.SFU.List(context.TODO(), calls.SFUListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_calls_sfu_apps" "example_calls_sfu_apps" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List apps response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "created": "2014-01-02T02:20:00Z",
      "modified": "2014-01-02T02:20:00Z",
      "name": "production-realtime-app",
      "uid": "2a95132c15732412d22c1476fa83f27a"
    }
  ]
}
```

- `errors` (`calls-apps-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`calls-apps-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`calls-apps-list.response.200.errors.message`; string, required)
  - `documentation_url` (`calls-apps-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`calls-apps-list.response.200.errors.source`; object, optional)
    - `pointer` (`calls-apps-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`calls-apps-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`calls-apps-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`calls-apps-list.response.200.messages.message`; string, required)
  - `documentation_url` (`calls-apps-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`calls-apps-list.response.200.messages.source`; object, optional)
    - `pointer` (`calls-apps-list.response.200.messages.source.pointer`; string, optional)
- `success` (`calls-apps-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`calls-apps-list.response.200.result`; array of object, optional)
  - `created` (`calls-apps-list.response.200.result.created`; string, required) — The date and time the item was created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `modified` (`calls-apps-list.response.200.result.modified`; string, required) — The date and time the item was last modified.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `name` (`calls-apps-list.response.200.result.name`; string, required) — A short description of a Realtime SFU app, not shown to end users.
    - default: `""` · example: `"production-realtime-app"`
  - `uid` (`calls-apps-list.response.200.result.uid`; string, required) — A Cloudflare-generated unique identifier for a item.
    - maxLength: `32` · minLength: `32` · example: `"2a95132c15732412d22c1476fa83f27a"`

### 4XX

List apps response failure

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

- `errors` (`calls-apps-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`calls-apps-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`calls-apps-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`calls-apps-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/sfu/apps/legacy/methods/list/index.md
