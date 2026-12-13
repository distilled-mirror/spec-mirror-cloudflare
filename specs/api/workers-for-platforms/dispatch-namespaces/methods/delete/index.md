---
title: "Delete Workers for Platforms Dispatch Namespace"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Workers for Platforms Dispatch Namespace

Path: API Reference › Workers For Platforms › Dispatch Namespaces

`DELETE /accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}`

Delete a Workers for Platforms dispatch namespace.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Namespace Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`namespace-worker-delete-namespace.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dispatch_namespace` (`namespace-worker-delete-namespace.path.dispatch_namespace`; string, required) — Name of the Workers for Platforms dispatch namespace.
  - pattern: `^.+$` · example: `"my-dispatch-namespace"`

## Code samples

### cf CLI

```cf
cf workers-for-platforms dispatch-namespaces delete <dispatch-namespace>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/dispatch/namespaces/$DISPATCH_NAMESPACE \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const namespace = await client.workersForPlatforms.dispatch.namespaces.delete(
  'my-dispatch-namespace',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(namespace);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
namespace = client.workers_for_platforms.dispatch.namespaces.delete(
    dispatch_namespace="my-dispatch-namespace",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(namespace)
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
  namespace, err := client.WorkersForPlatforms.Dispatch.Namespaces.Delete(
    context.TODO(),
    "my-dispatch-namespace",
    workers_for_platforms.DispatchNamespaceDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", namespace)
}

```

### Terraform

```terraform
resource "cloudflare_workers_for_platforms_dispatch_namespace" "example_workers_for_platforms_dispatch_namespace" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "my-dispatch-namespace"
}

# Import an existing cloudflare_workers_for_platforms_dispatch_namespace:
# terraform import cloudflare_workers_for_platforms_dispatch_namespace.example '<account_id>/<dispatch_namespace>'
```

## Responses

### 200

Delete a Workers for Platforms namespace.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": null
}
```

- `errors` (`namespace-worker-delete-namespace.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-delete-namespace.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-delete-namespace.response.200.errors.message`; string, required)
  - `documentation_url` (`namespace-worker-delete-namespace.response.200.errors.documentation_url`; string, optional)
  - `source` (`namespace-worker-delete-namespace.response.200.errors.source`; object, optional)
    - `pointer` (`namespace-worker-delete-namespace.response.200.errors.source.pointer`; string, optional)
- `messages` (`namespace-worker-delete-namespace.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-delete-namespace.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-delete-namespace.response.200.messages.message`; string, required)
  - `documentation_url` (`namespace-worker-delete-namespace.response.200.messages.documentation_url`; string, optional)
  - `source` (`namespace-worker-delete-namespace.response.200.messages.source`; object, optional)
    - `pointer` (`namespace-worker-delete-namespace.response.200.messages.source.pointer`; string, optional)
- `success` (`namespace-worker-delete-namespace.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`namespace-worker-delete-namespace.response.200.result`; object, optional, nullable)
  - one of `null`

### 4XX

Failure to delete Workers for Platforms namespace.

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

- `errors` (`namespace-worker-delete-namespace.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`namespace-worker-delete-namespace.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`namespace-worker-delete-namespace.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`namespace-worker-delete-namespace.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-for-platforms/dispatch-namespaces/methods/delete/index.md
