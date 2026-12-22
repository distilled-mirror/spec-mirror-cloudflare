---
title: "Delete Workers for Platforms Script Tag"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Workers for Platforms Script Tag

Path: API Reference › Workers For Platforms › Dispatch Namespaces › Scripts › Tags

`DELETE /accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/tags/{tag}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/tags/{tag}`

Delete a tag from a script uploaded to a Workers for Platforms dispatch namespace.

On `api-version` dates on or after `2026-10-01`, `tag` identifies a key and the operation returns the complete updated tag map. Deleting a missing key succeeds. Earlier versions retain the legacy string-tag behavior and return a null result.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Namespace Admin`, `Workers Namespace Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`namespace-worker-delete-script-tag.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dispatch_namespace` (`namespace-worker-delete-script-tag.path.dispatch_namespace`; string, required) — Name of the Workers for Platforms dispatch namespace.
  - pattern: `^.+$` · example: `"my-dispatch-namespace"`
- `script_name` (`namespace-worker-delete-script-tag.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`
- `tag` (`namespace-worker-delete-script-tag.path.tag`; one of, required)
  - one of the following:
    - `string` — A typed tag key containing only Unicode letters or numbers, underscores, periods, or hyphens. The complete UTF-8 encoded tag (the key plus `=` and the value when the value is non-empty) must not exceed 1024 bytes. Cloudflare-reserved prefixes are not accepted.
    - `string`

## Header parameters

- `api-version` (`namespace-worker-delete-script-tag.header.api-version`; string, optional) — Requested API compatibility date in `YYYY-MM-DD[.release]` format (UTC). The optional release suffix contains lowercase letters; for example, `2026-10-01.epoch`. Typed Worker tag operations require a date on or after `2026-10-01`.
  - pattern: `^\d{4}-\d{2}-\d{2}(\.[a-z]+)?$` · example: `"2026-10-01.epoch"`

## Code samples

### cf CLI

```cf
cf workers-for-platforms dispatch-namespaces scripts tags delete <tag> \
    --dispatch-namespace <dispatch-namespace> \
    --script-name <script-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/dispatch/namespaces/$DISPATCH_NAMESPACE/scripts/$SCRIPT_NAME/tags/$TAG \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tag = await client.workersForPlatforms.dispatch.namespaces.scripts.tags.delete(
  'environment',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    dispatch_namespace: 'my-dispatch-namespace',
    script_name: 'this-is_my_script-01',
  },
);

console.log(tag);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tag = client.workers_for_platforms.dispatch.namespaces.scripts.tags.delete(
    tag="environment",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    dispatch_namespace="my-dispatch-namespace",
    script_name="this-is_my_script-01",
)
print(tag)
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
  tag, err := client.WorkersForPlatforms.Dispatch.Namespaces.Scripts.Tags.Delete(
    context.TODO(),
    "my-dispatch-namespace",
    "this-is_my_script-01",
    "environment",
    workers_for_platforms.DispatchNamespaceScriptTagDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tag)
}

```

## Responses

### 200

Delete script tag.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "environment": "production",
    "team": "my-team"
  }
}
```

Headers:

- `api-version` (`namespace-worker-delete-script-tag.response.200.header.api-version`; string, optional) — The resolved API compatibility date used to serve this request.
  - pattern: `^\d{4}-\d{2}-\d{2}$`

Body:

Every option has:

- `errors` (`<option>.errors`; array of object, required)
  - example: `[]`
  - `code` (`<option>.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`<option>.errors.message`; string, required)
  - `documentation_url` (`<option>.errors.documentation_url`; string, optional)
  - `source` (`<option>.errors.source`; object, optional)
    - `pointer` (`<option>.errors.source.pointer`; string, optional)
- `messages` (`<option>.messages`; array of object, required)
  - example: `[]`
  - `code` (`<option>.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`<option>.messages.message`; string, required)
  - `documentation_url` (`<option>.messages.documentation_url`; string, optional)
  - `source` (`<option>.messages.source`; object, optional)
    - `pointer` (`<option>.messages.source.pointer`; string, optional)
- `success` (`<option>.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

One of the following, each adding:

- `object` (`namespace-worker-delete-script-tag.response.200.1`)
  - `result` (`namespace-worker-delete-script-tag.response.200.1.result`; map of string, required) — Tags associated with the Worker, as a key/value object. Each complete UTF-8 encoded tag (the key plus `=` and the value when the value is non-empty) must not exceed 1024 bytes.
    - example: `{"environment":"production","team":"my-team"}`
- `object` (`namespace-worker-delete-script-tag.response.200.2`)
  - `result` (`namespace-worker-delete-script-tag.response.200.2.result`; object, optional, nullable)
    - one of `null`

### 4XX

Delete script tag failure.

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

- `errors` (`namespace-worker-delete-script-tag.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`namespace-worker-delete-script-tag.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`namespace-worker-delete-script-tag.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`namespace-worker-delete-script-tag.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-for-platforms/dispatch-namespaces/scripts/tags/methods/delete/index.md
