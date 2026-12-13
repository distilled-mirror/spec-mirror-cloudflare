---
title: "Delete Workers for Platforms Script"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Workers for Platforms Script

Path: API Reference › Workers For Platforms › Dispatch Namespaces › Scripts

`DELETE /accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}`

Delete a script from a Workers for Platforms dispatch namespace. This call has no response body on a successful delete.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Namespace Admin`, `Workers Namespace Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`namespace-worker-script-delete-worker.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dispatch_namespace` (`namespace-worker-script-delete-worker.path.dispatch_namespace`; string, required) — Name of the Workers for Platforms dispatch namespace.
  - pattern: `^.+$` · example: `"my-dispatch-namespace"`
- `script_name` (`namespace-worker-script-delete-worker.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Query parameters

- `force` (`namespace-worker-script-delete-worker.query.force`; boolean, optional) — If true, delete the script even when other Workers still reference it. Service bindings in those Workers may be left broken. Durable Object namespaces implemented by the deleted script are deleted even if other Workers reference them.

## Code samples

### cf CLI

```cf
cf workers-for-platforms dispatch-namespaces scripts delete <script-name> \
    --dispatch-namespace <dispatch-namespace>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/dispatch/namespaces/$DISPATCH_NAMESPACE/scripts/$SCRIPT_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const script = await client.workersForPlatforms.dispatch.namespaces.scripts.delete(
  'this-is_my_script-01',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', dispatch_namespace: 'my-dispatch-namespace' },
);

console.log(script);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
script = client.workers_for_platforms.dispatch.namespaces.scripts.delete(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    dispatch_namespace="my-dispatch-namespace",
)
print(script)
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
  script, err := client.WorkersForPlatforms.Dispatch.Namespaces.Scripts.Delete(
    context.TODO(),
    "my-dispatch-namespace",
    "this-is_my_script-01",
    workers_for_platforms.DispatchNamespaceScriptDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", script)
}

```

## Responses

### 200

Delete Worker response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": null
}
```

- `errors` (`namespace-worker-script-delete-worker.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-script-delete-worker.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-script-delete-worker.response.200.errors.message`; string, required)
  - `documentation_url` (`namespace-worker-script-delete-worker.response.200.errors.documentation_url`; string, optional)
  - `source` (`namespace-worker-script-delete-worker.response.200.errors.source`; object, optional)
    - `pointer` (`namespace-worker-script-delete-worker.response.200.errors.source.pointer`; string, optional)
- `messages` (`namespace-worker-script-delete-worker.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-script-delete-worker.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-script-delete-worker.response.200.messages.message`; string, required)
  - `documentation_url` (`namespace-worker-script-delete-worker.response.200.messages.documentation_url`; string, optional)
  - `source` (`namespace-worker-script-delete-worker.response.200.messages.source`; object, optional)
    - `pointer` (`namespace-worker-script-delete-worker.response.200.messages.source.pointer`; string, optional)
- `success` (`namespace-worker-script-delete-worker.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`namespace-worker-script-delete-worker.response.200.result`; object, optional, nullable)
  - one of `null`

### 4XX

Delete Worker response failure.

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

- `errors` (`namespace-worker-script-delete-worker.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`namespace-worker-script-delete-worker.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`namespace-worker-script-delete-worker.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`namespace-worker-script-delete-worker.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-for-platforms/dispatch-namespaces/scripts/methods/delete/index.md
