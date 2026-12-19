---
title: "Create an SFU app (deprecated endpoint)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an SFU app (deprecated endpoint)

> **Deprecated.**

Path: API Reference › Realtime › SFU › Apps › Legacy

`POST /accounts/{account_id}/calls/apps`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/calls/apps`

Creates a Realtime SFU app. Deprecated. Use `POST /accounts/{account_id}/realtime/sfu_apps` instead (requires Realtime API token permissions rather than Calls permissions). Scheduled for removal on 2027-09-15.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`, `Calls Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`calls-apps-create-a-new-app.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`calls-apps-create-a-new-app.name`; string, optional) — A short description of a Realtime SFU app, not shown to end users.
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
cf realtime sfu apps create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/calls/apps \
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

const sfu = await client.calls.sfu.create({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(sfu.uid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
sfu = client.calls.sfu.create(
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
  sfu, err := client.Calls.SFU.New(context.TODO(), calls.SFUNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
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

### 201

Created a new app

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
    "secret": "66bcf64aa8907b9f9d90ac17746a77ce394c393b92b3916633dc02846e608ad4",
    "uid": "2a95132c15732412d22c1476fa83f27a"
  }
}
```

- `errors` (`calls-apps-create-a-new-app.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`calls-apps-create-a-new-app.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`calls-apps-create-a-new-app.response.201.errors.message`; string, required)
  - `documentation_url` (`calls-apps-create-a-new-app.response.201.errors.documentation_url`; string, optional)
  - `source` (`calls-apps-create-a-new-app.response.201.errors.source`; object, optional)
    - `pointer` (`calls-apps-create-a-new-app.response.201.errors.source.pointer`; string, optional)
- `messages` (`calls-apps-create-a-new-app.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`calls-apps-create-a-new-app.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`calls-apps-create-a-new-app.response.201.messages.message`; string, required)
  - `documentation_url` (`calls-apps-create-a-new-app.response.201.messages.documentation_url`; string, optional)
  - `source` (`calls-apps-create-a-new-app.response.201.messages.source`; object, optional)
    - `pointer` (`calls-apps-create-a-new-app.response.201.messages.source.pointer`; string, optional)
- `success` (`calls-apps-create-a-new-app.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`calls-apps-create-a-new-app.response.201.result`; object, optional)
  - `created` (`calls-apps-create-a-new-app.response.201.result.created`; string, required) — The date and time the item was created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `modified` (`calls-apps-create-a-new-app.response.201.result.modified`; string, required) — The date and time the item was last modified.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `name` (`calls-apps-create-a-new-app.response.201.result.name`; string, required) — A short description of a Realtime SFU app, not shown to end users.
    - default: `""` · example: `"production-realtime-app"`
  - `secret` (`calls-apps-create-a-new-app.response.201.result.secret`; string, required) — Bearer token
    - maxLength: `64` · minLength: `64` · example: `"66bcf64aa8907b9f9d90ac17746a77ce394c393b92b3916633dc02846e608ad4"`
  - `uid` (`calls-apps-create-a-new-app.response.201.result.uid`; string, required) — A Cloudflare-generated unique identifier for a item.
    - maxLength: `32` · minLength: `32` · example: `"2a95132c15732412d22c1476fa83f27a"`

### 4XX

Create app response failure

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

- `errors` (`calls-apps-create-a-new-app.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`calls-apps-create-a-new-app.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`calls-apps-create-a-new-app.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`calls-apps-create-a-new-app.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/sfu/apps/legacy/methods/create/index.md
