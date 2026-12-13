---
title: "List Worker Tails"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Worker Tails

Path: API Reference › Workers › Tail

`GET /accounts/{account_id}/workers/scripts/{script_name}/tails`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/tails`

Get a list of tails currently deployed on a Worker.

Accepted token permissions (at least one required): `Workers Tail Read`, `Workers Scripts Write`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Workers Metadata Read-Only`, `Individual Workers Admin`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Metadata Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-tail-logs-list-tails.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-tail-logs-list-tails.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/tails \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tail = await client.workers.scripts.tail.get('this-is_my_script-01', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(tail.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tail = client.workers.scripts.tail.get(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(tail.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workers"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  tail, err := client.Workers.Scripts.Tail.Get(
    context.TODO(),
    "this-is_my_script-01",
    workers.ScriptTailGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tail.ID)
}

```

## Responses

### 200

List Tails response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "expires_at": "string",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "url": "string"
  }
}
```

- `errors` (`worker-tail-logs-list-tails.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-tail-logs-list-tails.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-tail-logs-list-tails.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-tail-logs-list-tails.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-tail-logs-list-tails.response.200.errors.source`; object, optional)
    - `pointer` (`worker-tail-logs-list-tails.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-tail-logs-list-tails.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-tail-logs-list-tails.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-tail-logs-list-tails.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-tail-logs-list-tails.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-tail-logs-list-tails.response.200.messages.source`; object, optional)
    - `pointer` (`worker-tail-logs-list-tails.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-tail-logs-list-tails.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-tail-logs-list-tails.response.200.result`; object, required)
  - `expires_at` (`worker-tail-logs-list-tails.response.200.result.expires_at`; string, required)
  - `id` (`worker-tail-logs-list-tails.response.200.result.id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `url` (`worker-tail-logs-list-tails.response.200.result.url`; string, required)

### 4XX

List Tails response failure.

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

- `errors` (`worker-tail-logs-list-tails.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-tail-logs-list-tails.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-tail-logs-list-tails.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-tail-logs-list-tails.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/tail/methods/list/index.md
