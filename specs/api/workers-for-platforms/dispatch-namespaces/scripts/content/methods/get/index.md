---
title: "Get Workers for Platforms Script Content"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Workers for Platforms Script Content

Path: API Reference › Workers For Platforms › Dispatch Namespaces › Scripts › Content

`GET /accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/content`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/content`

Fetch content from a script uploaded to a Workers for Platforms dispatch namespace.

Accepted token permissions (at least one required): `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Workers Namespace Admin`, `Workers Namespace Editor`, `Workers Namespace Content Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`namespace-worker-get-script-content.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dispatch_namespace` (`namespace-worker-get-script-content.path.dispatch_namespace`; string, required) — Name of the Workers for Platforms dispatch namespace.
  - pattern: `^.+$` · example: `"my-dispatch-namespace"`
- `script_name` (`namespace-worker-get-script-content.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/dispatch/namespaces/$DISPATCH_NAMESPACE/scripts/$SCRIPT_NAME/content \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const content = await client.workersForPlatforms.dispatch.namespaces.scripts.content.get(
  'this-is_my_script-01',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', dispatch_namespace: 'my-dispatch-namespace' },
);

console.log(content);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
content = client.workers_for_platforms.dispatch.namespaces.scripts.content.get(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    dispatch_namespace="my-dispatch-namespace",
)
print(content)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workers_for_platforms"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  content, err := client.WorkersForPlatforms.Dispatch.Namespaces.Scripts.Content.Get(
    context.TODO(),
    "my-dispatch-namespace",
    "this-is_my_script-01",
    workers_for_platforms.DispatchNamespaceScriptContentGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", content)
}

```

## Responses

### 200

Get script content.

#### Example

```text
string
```

#### Body (*/*)

Type: `string`

- format: `binary`

### 204

The Worker has no script content, such as a Worker that only serves static assets.

### 4XX

Get script content failure.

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

- `errors` (`namespace-worker-get-script-content.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`namespace-worker-get-script-content.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`namespace-worker-get-script-content.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`namespace-worker-get-script-content.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-for-platforms/dispatch-namespaces/scripts/content/methods/get/index.md
