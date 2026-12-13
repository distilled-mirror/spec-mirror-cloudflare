---
title: "List Versions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Versions

> **Deprecated.**

Path: API Reference › Workers › Legacy › Scripts › Versions

`GET /accounts/{account_id}/workers/scripts/{script_name}/versions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/versions`

List of Worker Versions. The first version in the list is the latest version.

Accepted token permissions (at least one required): `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Workers Metadata Read-Only`, `Individual Workers Admin`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Metadata Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-versions-list-versions.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-versions-list-versions.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Query parameters

- `deployable` (`worker-versions-list-versions.query.deployable`; boolean, optional) — Only return versions that can be used in a deployment. Ignores pagination.
  - default: `false`
- `page` (`worker-versions-list-versions.query.page`; integer, optional) — Current page.
  - minimum: `1` · default: `1`
- `per_page` (`worker-versions-list-versions.query.per_page`; integer, optional) — Items per-page.
  - minimum: `1` · default: `10`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/versions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const versionListResponse of client.workers.scripts.versions.list(
  'this-is_my_script-01',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(versionListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.workers.scripts.versions.list(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result.items[0]
print(page.id)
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
  page, err := client.Workers.Scripts.Versions.List(
    context.TODO(),
    "this-is_my_script-01",
    workers.ScriptVersionListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

List Versions response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "items": [
      {
        "id": "18f97339-c287-4872-9bdd-e2135c07ec12",
        "metadata": {
          "author_email": "user@example.com",
          "author_id": "408cbcdfd4dda4617efef40b04d168a1",
          "created_on": "2022-11-08T17:19:29.176266Z",
          "modified_on": "2022-11-08T17:19:29.176266Z",
          "source": "api"
        },
        "number": 1
      }
    ]
  }
}
```

- `errors` (`worker-versions-list-versions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-versions-list-versions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-versions-list-versions.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-versions-list-versions.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-versions-list-versions.response.200.errors.source`; object, optional)
    - `pointer` (`worker-versions-list-versions.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-versions-list-versions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-versions-list-versions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-versions-list-versions.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-versions-list-versions.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-versions-list-versions.response.200.messages.source`; object, optional)
    - `pointer` (`worker-versions-list-versions.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-versions-list-versions.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-versions-list-versions.response.200.result`; object, required)
  - `items` (`worker-versions-list-versions.response.200.result.items`; array of object, optional)
    - `id` (`worker-versions-list-versions.response.200.result.items.id`; string, optional) — Unique identifier for the version.
      - example: `"18f97339-c287-4872-9bdd-e2135c07ec12"`
    - `metadata` (`worker-versions-list-versions.response.200.result.items.metadata`; object, optional)
      - example: `{"author_email":"user@example.com","author_id":"408cbcdfd4dda4617efef40b04d168a1","created_on":"2022-11-08T17:19:29.176266Z","modified_on":"2022-11-08T17:19:29.176266Z","source":"api"}`
      - `author_email` (`worker-versions-list-versions.response.200.result.items.metadata.author_email`; string, optional) — Email of the user who created the version.
        - example: `"user@example.com"`
      - `author_id` (`worker-versions-list-versions.response.200.result.items.metadata.author_id`; string, optional) — Identifier of the user who created the version.
        - example: `"408cbcdfd4dda4617efef40b04d168a1"`
      - `created_on` (`worker-versions-list-versions.response.200.result.items.metadata.created_on`; string, optional) — When the version was created.
        - example: `"2022-11-08T17:19:29.176266Z"`
      - `hasPreview` (`worker-versions-list-versions.response.200.result.items.metadata.hasPreview`; boolean, optional) — Whether the version can be previewed.
      - `modified_on` (`worker-versions-list-versions.response.200.result.items.metadata.modified_on`; string, optional) — When the version was last modified.
        - example: `"2022-11-08T17:19:29.176266Z"`
      - `source` (`worker-versions-list-versions.response.200.result.items.metadata.source`; string, optional) — The source of the version upload.
        - one of `"unknown"`, `"api"`, `"wrangler"`, `"terraform"`, `"dash"`, `"cf_cli"`, `"dash_template"`, `"integration"`, `"quick_editor"`, `"playground"`, `"workersci"` · example: `"api"`
    - `number` (`worker-versions-list-versions.response.200.result.items.number`; number, optional) — Sequential version number.
      - example: `1`

### 4XX

List Versions response failure.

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

- `errors` (`worker-versions-list-versions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-versions-list-versions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-versions-list-versions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-versions-list-versions.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/legacy/scripts/versions/methods/list/index.md
