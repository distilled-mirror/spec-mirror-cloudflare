---
title: "Delete TURN key (deprecated endpoint)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete TURN key (deprecated endpoint)

> **Deprecated.**

Path: API Reference › Realtime › TURN › Keys › Legacy

`DELETE /accounts/{account_id}/calls/turn_keys/{key_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/calls/turn_keys/{key_id}`

Deletes a Realtime TURN key. Deprecated. Use `DELETE /accounts/{account_id}/realtime/turn_keys/{key_id}` instead (requires Realtime API token permissions rather than Calls permissions). Scheduled for removal on 2027-09-15.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`, `Calls Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `key_id` (`calls-delete-turn-key.path.key_id`; string, required) — A Cloudflare-generated unique identifier for a item.
  - maxLength: `32` · minLength: `32` · example: `"2a95132c15732412d22c1476fa83f27a"`
- `account_id` (`calls-delete-turn-key.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf realtime turn keys delete <key-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/calls/turn_keys/$KEY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const turn = await client.calls.turn.delete('2a95132c15732412d22c1476fa83f27a', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(turn.uid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
turn = client.calls.turn.delete(
    key_id="2a95132c15732412d22c1476fa83f27a",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(turn.uid)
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
  turn, err := client.Calls.TURN.Delete(
    context.TODO(),
    "2a95132c15732412d22c1476fa83f27a",
    calls.TURNDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", turn.UID)
}

```

### Terraform

```terraform
resource "cloudflare_calls_turn_app" "example_calls_turn_app" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "my-turn-key"
}

# Import an existing cloudflare_calls_turn_app:
# terraform import cloudflare_calls_turn_app.example '<account_id>/<key_id>'
```

## Responses

### 200

Delete TURN key response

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

- `errors` (`calls-delete-turn-key.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`calls-delete-turn-key.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`calls-delete-turn-key.response.200.errors.message`; string, required)
  - `documentation_url` (`calls-delete-turn-key.response.200.errors.documentation_url`; string, optional)
  - `source` (`calls-delete-turn-key.response.200.errors.source`; object, optional)
    - `pointer` (`calls-delete-turn-key.response.200.errors.source.pointer`; string, optional)
- `messages` (`calls-delete-turn-key.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`calls-delete-turn-key.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`calls-delete-turn-key.response.200.messages.message`; string, required)
  - `documentation_url` (`calls-delete-turn-key.response.200.messages.documentation_url`; string, optional)
  - `source` (`calls-delete-turn-key.response.200.messages.source`; object, optional)
    - `pointer` (`calls-delete-turn-key.response.200.messages.source.pointer`; string, optional)
- `success` (`calls-delete-turn-key.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`calls-delete-turn-key.response.200.result`; object, optional)
  - `created` (`calls-delete-turn-key.response.200.result.created`; string, required) — The date and time the item was created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `modified` (`calls-delete-turn-key.response.200.result.modified`; string, required) — The date and time the item was last modified.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `name` (`calls-delete-turn-key.response.200.result.name`; string, required) — A short description of a Realtime SFU app, not shown to end users.
    - default: `""` · example: `"production-realtime-app"`
  - `uid` (`calls-delete-turn-key.response.200.result.uid`; string, required) — A Cloudflare-generated unique identifier for a item.
    - maxLength: `32` · minLength: `32` · example: `"2a95132c15732412d22c1476fa83f27a"`

### 4XX

Delete TURN key response failure


Source: https://docs.cf-api-docs.workers.dev/api/realtime/turn/keys/legacy/methods/delete/index.md
