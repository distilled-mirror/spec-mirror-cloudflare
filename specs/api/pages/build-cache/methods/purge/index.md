---
title: "Purge the Pages build cache"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Purge the Pages build cache

Path: API Reference › Pages › Build Cache

`POST /accounts/{account_id}/pages/projects/{project_name}/purge_build_cache`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pages/projects/{project_name}/purge_build_cache`

Remove cached build artifacts so subsequent builds run without the project's existing build cache.

Accepted token permissions (at least one required): `Pages Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `project_name` (`pages-purge-build-cache.path.project_name`; string, required) — Name of the Pages project. Must begin with a lowercase letter or digit and contain only lowercase letters, digits, and hyphens.
  - pattern: `^[a-z0-9][a-z0-9-]*$` · example: `"this-is-my-project-01"`
- `account_id` (`pages-purge-build-cache.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf pages build-cache purge <project-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pages/projects/$PROJECT_NAME/purge_build_cache \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.pages.projects.purgeBuildCache('this-is-my-project-01', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.pages.projects.purge_build_cache(
    project_name="this-is-my-project-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/pages"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Pages.Projects.PurgeBuildCache(
    context.TODO(),
    "this-is-my-project-01",
    pages.ProjectPurgeBuildCacheParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Purge build cache response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`pages-purge-build-cache.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`pages-purge-build-cache.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-purge-build-cache.response.200.errors.message`; string, required)
  - `documentation_url` (`pages-purge-build-cache.response.200.errors.documentation_url`; string, optional)
  - `source` (`pages-purge-build-cache.response.200.errors.source`; object, optional)
    - `pointer` (`pages-purge-build-cache.response.200.errors.source.pointer`; string, optional)
- `messages` (`pages-purge-build-cache.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`pages-purge-build-cache.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-purge-build-cache.response.200.messages.message`; string, required)
  - `documentation_url` (`pages-purge-build-cache.response.200.messages.documentation_url`; string, optional)
  - `source` (`pages-purge-build-cache.response.200.messages.source`; object, optional)
    - `pointer` (`pages-purge-build-cache.response.200.messages.source.pointer`; string, optional)
- `success` (`pages-purge-build-cache.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`pages-purge-build-cache.response.200.result`; object, required, nullable)

### 4XX

Purge build cache failure.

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

- `errors` (`pages-purge-build-cache.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`pages-purge-build-cache.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`pages-purge-build-cache.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`pages-purge-build-cache.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/pages/build-cache/methods/purge/index.md
