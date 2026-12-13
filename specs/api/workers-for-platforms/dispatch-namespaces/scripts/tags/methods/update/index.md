---
title: "Replace Workers for Platforms Script Tags"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace Workers for Platforms Script Tags

Path: API Reference › Workers For Platforms › Dispatch Namespaces › Scripts › Tags

`PUT /accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/tags`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/tags`

Replace tags for a script uploaded to a Workers for Platforms dispatch namespace.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Editor`, `Workers Namespace Admin`, `Workers Namespace Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`namespace-worker-put-script-tags.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dispatch_namespace` (`namespace-worker-put-script-tags.path.dispatch_namespace`; string, required) — Name of the Workers for Platforms dispatch namespace.
  - pattern: `^.+$` · example: `"my-dispatch-namespace"`
- `script_name` (`namespace-worker-put-script-tags.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Request body

_Required._

Type: `array<string>`, nullable

- maxLength: `1024` · pattern: `^[^,&]*$` · example: `["my-team","my-public-api"]`

## Example request

```json
[
  "my-team",
  "my-public-api"
]
```

## Code samples

### cf CLI

```cf
cf workers-for-platforms dispatch-namespaces scripts tags update <script-name> \
    --dispatch-namespace <dispatch-namespace>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/dispatch/namespaces/$DISPATCH_NAMESPACE/scripts/$SCRIPT_NAME/tags \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '["my-team","my-public-api"]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const tagUpdateResponse of client.workersForPlatforms.dispatch.namespaces.scripts.tags.update(
  'this-is_my_script-01',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    dispatch_namespace: 'my-dispatch-namespace',
    body: ['my-team', 'my-public-api'],
  },
)) {
  console.log(tagUpdateResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.workers_for_platforms.dispatch.namespaces.scripts.tags.update(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    dispatch_namespace="my-dispatch-namespace",
    body=["my-team", "my-public-api"],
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workers_for_platforms"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.WorkersForPlatforms.Dispatch.Namespaces.Scripts.Tags.Update(
    context.TODO(),
    "my-dispatch-namespace",
    "this-is_my_script-01",
    workers_for_platforms.DispatchNamespaceScriptTagUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: []string{"my-team", "my-public-api"},
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Fetch script tags.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    "my-tag"
  ]
}
```

- `errors` (`namespace-worker-put-script-tags.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-put-script-tags.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-put-script-tags.response.200.errors.message`; string, required)
  - `documentation_url` (`namespace-worker-put-script-tags.response.200.errors.documentation_url`; string, optional)
  - `source` (`namespace-worker-put-script-tags.response.200.errors.source`; object, optional)
    - `pointer` (`namespace-worker-put-script-tags.response.200.errors.source.pointer`; string, optional)
- `messages` (`namespace-worker-put-script-tags.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-put-script-tags.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-put-script-tags.response.200.messages.message`; string, required)
  - `documentation_url` (`namespace-worker-put-script-tags.response.200.messages.documentation_url`; string, optional)
  - `source` (`namespace-worker-put-script-tags.response.200.messages.source`; object, optional)
    - `pointer` (`namespace-worker-put-script-tags.response.200.messages.source.pointer`; string, optional)
- `success` (`namespace-worker-put-script-tags.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`namespace-worker-put-script-tags.response.200.result`; array of string, required)
  - maxLength: `1024` · pattern: `^[^,&]*$` · example: `["my-tag"]`

### 4XX

Fetch script tags failure.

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

- `errors` (`namespace-worker-put-script-tags.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`namespace-worker-put-script-tags.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`namespace-worker-put-script-tags.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`namespace-worker-put-script-tags.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-for-platforms/dispatch-namespaces/scripts/tags/methods/update/index.md
