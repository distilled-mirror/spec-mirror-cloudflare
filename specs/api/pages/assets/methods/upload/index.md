---
title: "Upload asset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload asset

Path: API Reference › Pages › Assets

`POST /pages/assets/upload`

URL: `https://api.cloudflare.com/client/v4/pages/assets/upload`

Upload one or more files to the Pages asset store. Each file is
identified by its content hash and is uploaded using the same JSON shape
as the Cloudflare KV bulk write API. Used as part of the Pages Direct
Upload workflow.

Authenticate with the JWT obtained from the upload-token endpoint:
GET /accounts/{account_id}/pages/projects/{project_name}/upload-token

## Authentication

- `pages_upload_token`

## Request body

_Required._

- `base64` (`pages-assets-upload.base64`; boolean, required) — Whether value is base64 encoded.
  - example: `true`
- `key` (`pages-assets-upload.key`; string, required) — The first 32 lowercase hex characters of `BLAKE3(base64(file bytes) + extension)`. Use the file extension without its leading dot, or the empty string for a file without an extension. Reuse this ID in `check-missing`, `upload`, `upsert-hashes`, and the deployment `manifest`. This example is for `hello.txt` containing `Hello, World!` with no trailing newline.
  - example: `"7d210d8a1c7bde2e87e5d0e0a8d701ba"`
- `metadata` (`pages-assets-upload.metadata`; object, required)
  - `contentType` (`pages-assets-upload.metadata.contentType`; string, required) — MIME type for the uploaded file.
    - example: `"text/plain"`
- `value` (`pages-assets-upload.value`; string, required) — File content. When base64 is true, this value is base64 encoded.
  - example: `"SGVsbG8sIFdvcmxkIQ=="`

## Example request

```json
[
  {
    "base64": true,
    "key": "7d210d8a1c7bde2e87e5d0e0a8d701ba",
    "metadata": {
      "contentType": "text/plain"
    },
    "value": "SGVsbG8sIFdvcmxkIQ=="
  }
]
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/pages/assets/upload \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"base64":true,"key":"7d210d8a1c7bde2e87e5d0e0a8d701ba","metadata":{"contentType":"text/plain"},"value":"SGVsbG8sIFdvcmxkIQ=="}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare();

const response = await client.pages.assets.upload({
  body: [
    {
      base64: true,
      key: 'b026324c6904b2a9cb4b88d6d61c81d1',
      metadata: { contentType: 'text/plain' },
      value: 'SGVsbG8sIFdvcmxkIQ==',
    },
  ],
});

console.log(response.errors);
```

### Python

```python
from cloudflare import Cloudflare

client = Cloudflare()
response = client.pages.assets.upload(
    body=[{
        "base64": True,
        "key": "b026324c6904b2a9cb4b88d6d61c81d1",
        "metadata": {
            "content_type": "text/plain"
        },
        "value": "SGVsbG8sIFdvcmxkIQ==",
    }],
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
  response, err := client.Pages.Assets.Upload(context.TODO(), pages.AssetUploadParams{
    Body: []pages.AssetUploadParamsBody{pages.AssetUploadParamsBody{
      Base64: cloudflare.F(true),
      Key: cloudflare.F("b026324c6904b2a9cb4b88d6d61c81d1"),
      Metadata: cloudflare.F(pages.AssetUploadParamsBodyMetadata{
        ContentType: cloudflare.F("text/plain"),
      }),
      Value: cloudflare.F("SGVsbG8sIFdvcmxkIQ=="),
    }},
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Errors)
}

```

## Responses

### 200

Upload asset response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`pages-assets-upload.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`pages-assets-upload.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-assets-upload.response.200.errors.message`; string, required)
  - `documentation_url` (`pages-assets-upload.response.200.errors.documentation_url`; string, optional)
  - `source` (`pages-assets-upload.response.200.errors.source`; object, optional)
    - `pointer` (`pages-assets-upload.response.200.errors.source.pointer`; string, optional)
- `messages` (`pages-assets-upload.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`pages-assets-upload.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-assets-upload.response.200.messages.message`; string, required)
  - `documentation_url` (`pages-assets-upload.response.200.messages.documentation_url`; string, optional)
  - `source` (`pages-assets-upload.response.200.messages.source`; object, optional)
    - `pointer` (`pages-assets-upload.response.200.messages.source.pointer`; string, optional)
- `success` (`pages-assets-upload.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Upload asset failure.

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

- `errors` (`pages-assets-upload.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`pages-assets-upload.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`pages-assets-upload.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`pages-assets-upload.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/pages/assets/methods/upload/index.md
