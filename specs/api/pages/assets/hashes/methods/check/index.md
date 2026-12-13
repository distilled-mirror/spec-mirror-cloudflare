---
title: "Check missing assets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Check missing assets

Path: API Reference › Pages › Assets › Hashes

`POST /pages/assets/check-missing`

URL: `https://api.cloudflare.com/client/v4/pages/assets/check-missing`

Check which of the provided file hashes are missing from the Pages
asset store. Returns a list of missing hashes that need to be uploaded.
Used as part of the Pages Direct Upload workflow.

Authenticate with the JWT obtained from the upload-token endpoint:
GET /accounts/{account_id}/pages/projects/{project_name}/upload-token

## Authentication

- `pages_upload_token`

## Request body

_Required._

- `hashes` (`pages-assets-check-missing.hashes`; array of string, required) — List of file content hashes to check for existence in the asset store.
  - example: `["a948904f2f0f479b8f936b8a0c5d9882","b026324c6904b2a9cb4b88d6d61c81d1"]`

## Example request

```json
{
  "hashes": [
    "a948904f2f0f479b8f936b8a0c5d9882",
    "b026324c6904b2a9cb4b88d6d61c81d1"
  ]
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/pages/assets/check-missing \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"hashes":["a948904f2f0f479b8f936b8a0c5d9882","b026324c6904b2a9cb4b88d6d61c81d1"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare();

// Automatically fetches more pages as needed.
for await (const assetCheckMissingResponse of client.pages.assets.checkMissing({
  hashes: ['a948904f2f0f479b8f936b8a0c5d9882', 'b026324c6904b2a9cb4b88d6d61c81d1'],
})) {
  console.log(assetCheckMissingResponse);
}
```

### Python

```python
from cloudflare import Cloudflare

client = Cloudflare()
page = client.pages.assets.check_missing(
    hashes=["a948904f2f0f479b8f936b8a0c5d9882", "b026324c6904b2a9cb4b88d6d61c81d1"],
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
  "github.com/cloudflare/cloudflare-go/pages"
)

func main() {
  client := cloudflare.NewClient(

  )
  page, err := client.Pages.Assets.CheckMissing(context.TODO(), pages.AssetCheckMissingParams{
    Hashes: cloudflare.F([]string{"a948904f2f0f479b8f936b8a0c5d9882", "b026324c6904b2a9cb4b88d6d61c81d1"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Check missing response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    "b026324c6904b2a9cb4b88d6d61c81d1"
  ],
  "success": true
}
```

- `errors` (`pages-assets-check-missing.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`pages-assets-check-missing.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-assets-check-missing.response.200.errors.message`; string, required)
  - `documentation_url` (`pages-assets-check-missing.response.200.errors.documentation_url`; string, optional)
  - `source` (`pages-assets-check-missing.response.200.errors.source`; object, optional)
    - `pointer` (`pages-assets-check-missing.response.200.errors.source.pointer`; string, optional)
- `messages` (`pages-assets-check-missing.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`pages-assets-check-missing.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-assets-check-missing.response.200.messages.message`; string, required)
  - `documentation_url` (`pages-assets-check-missing.response.200.messages.documentation_url`; string, optional)
  - `source` (`pages-assets-check-missing.response.200.messages.source`; object, optional)
    - `pointer` (`pages-assets-check-missing.response.200.messages.source.pointer`; string, optional)
- `success` (`pages-assets-check-missing.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`pages-assets-check-missing.response.200.result`; array of string, required) — List of file content hashes that are missing from the asset store and need to be uploaded.
  - example: `["b026324c6904b2a9cb4b88d6d61c81d1"]`

### 4XX

Check missing failure.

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

- `errors` (`pages-assets-check-missing.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`pages-assets-check-missing.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`pages-assets-check-missing.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`pages-assets-check-missing.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/pages/assets/hashes/methods/check/index.md
