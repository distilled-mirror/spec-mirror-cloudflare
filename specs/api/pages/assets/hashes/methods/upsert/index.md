---
title: "Upsert asset hashes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upsert asset hashes

Path: API Reference › Pages › Assets › Hashes

`POST /pages/assets/upsert-hashes`

URL: `https://api.cloudflare.com/client/v4/pages/assets/upsert-hashes`

Register the provided file hashes as recently uploaded to the Pages
asset store. Used as part of the Pages Direct Upload workflow so future
deployments can avoid re-uploading files that are already present.

Authenticate with the JWT obtained from the upload-token endpoint:
GET /accounts/{account_id}/pages/projects/{project_name}/upload-token

## Authentication

- `pages_upload_token`

## Request body

_Required._

- `hashes` (`pages-assets-upsert-hashes.hashes`; array of string, required) — List of file content hashes to register in the asset store.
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
curl -X POST https://api.cloudflare.com/client/v4/pages/assets/upsert-hashes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"hashes":["a948904f2f0f479b8f936b8a0c5d9882","b026324c6904b2a9cb4b88d6d61c81d1"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare();

const response = await client.pages.assets.upsertHashes({
  hashes: ['a948904f2f0f479b8f936b8a0c5d9882', 'b026324c6904b2a9cb4b88d6d61c81d1'],
});

console.log(response.errors);
```

### Python

```python
from cloudflare import Cloudflare

client = Cloudflare()
response = client.pages.assets.upsert_hashes(
    hashes=["a948904f2f0f479b8f936b8a0c5d9882", "b026324c6904b2a9cb4b88d6d61c81d1"],
)
print(response.errors)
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
  response, err := client.Pages.Assets.UpsertHashes(context.TODO(), pages.AssetUpsertHashesParams{
    Hashes: cloudflare.F([]string{"a948904f2f0f479b8f936b8a0c5d9882", "b026324c6904b2a9cb4b88d6d61c81d1"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Errors)
}

```

## Responses

### 200

Upsert hashes response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`pages-assets-upsert-hashes.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`pages-assets-upsert-hashes.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-assets-upsert-hashes.response.200.errors.message`; string, required)
  - `documentation_url` (`pages-assets-upsert-hashes.response.200.errors.documentation_url`; string, optional)
  - `source` (`pages-assets-upsert-hashes.response.200.errors.source`; object, optional)
    - `pointer` (`pages-assets-upsert-hashes.response.200.errors.source.pointer`; string, optional)
- `messages` (`pages-assets-upsert-hashes.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`pages-assets-upsert-hashes.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-assets-upsert-hashes.response.200.messages.message`; string, required)
  - `documentation_url` (`pages-assets-upsert-hashes.response.200.messages.documentation_url`; string, optional)
  - `source` (`pages-assets-upsert-hashes.response.200.messages.source`; object, optional)
    - `pointer` (`pages-assets-upsert-hashes.response.200.messages.source.pointer`; string, optional)
- `success` (`pages-assets-upsert-hashes.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Upsert hashes failure.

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

- `errors` (`pages-assets-upsert-hashes.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`pages-assets-upsert-hashes.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`pages-assets-upsert-hashes.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`pages-assets-upsert-hashes.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/pages/assets/hashes/methods/upsert/index.md
