---
title: "Upload Worker Assets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload Worker Assets

Path: API Reference › Workers › Assets › Upload

`POST /accounts/{account_id}/workers/assets/upload`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/assets/upload`

Upload Worker assets ahead of creating a Worker version. To learn more about the direct uploads of assets, see https://developers.cloudflare.com/workers/static-assets/direct-upload/.

## Authentication

- `assets_jwt`

## Path parameters

- `account_id` (`worker-assets-upload.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `base64` (`worker-assets-upload.query.base64`; boolean, required) — Whether the file contents are base64-encoded. Must be `true`.
  - one of `true`

## Request body (multipart/form-data)

_Required._

Type: `map<string>`

## Example request

```text
{
  "property1": "string",
  "property2": "string"
}
```

## Code samples

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare();

const upload = await client.workers.assets.upload.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  base64: true,
  body: { foo: 'string' },
});

console.log(upload.jwt);
```

### Python

```python
from cloudflare import Cloudflare

client = Cloudflare()
upload = client.workers.assets.upload.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    base64=True,
    body={
        "foo": "string"
    },
)
print(upload.jwt)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/workers"
)

func main() {
  client := cloudflare.NewClient(

  )
  upload, err := client.Workers.Assets.Upload.New(context.TODO(), workers.AssetUploadNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Base64: cloudflare.F(workers.AssetUploadNewParamsBase64True),
    Body: map[string]string{
    "foo": "string",
    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", upload.JWT)
}

```

## Responses

### 201

Upload Assets response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "jwt": "string"
  }
}
```

- `errors` (`worker-assets-upload.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-assets-upload.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-assets-upload.response.201.errors.message`; string, required)
  - `documentation_url` (`worker-assets-upload.response.201.errors.documentation_url`; string, optional)
  - `source` (`worker-assets-upload.response.201.errors.source`; object, optional)
    - `pointer` (`worker-assets-upload.response.201.errors.source.pointer`; string, optional)
- `messages` (`worker-assets-upload.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-assets-upload.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-assets-upload.response.201.messages.message`; string, required)
  - `documentation_url` (`worker-assets-upload.response.201.messages.documentation_url`; string, optional)
  - `source` (`worker-assets-upload.response.201.messages.source`; object, optional)
    - `pointer` (`worker-assets-upload.response.201.messages.source.pointer`; string, optional)
- `success` (`worker-assets-upload.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-assets-upload.response.201.result`; object, optional)
  - `jwt` (`worker-assets-upload.response.201.result.jwt`; string, optional) — A "completion" JWT which can be redeemed when creating a Worker version.

### 202

Upload Assets response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`worker-assets-upload.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-assets-upload.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-assets-upload.response.202.errors.message`; string, required)
  - `documentation_url` (`worker-assets-upload.response.202.errors.documentation_url`; string, optional)
  - `source` (`worker-assets-upload.response.202.errors.source`; object, optional)
    - `pointer` (`worker-assets-upload.response.202.errors.source.pointer`; string, optional)
- `messages` (`worker-assets-upload.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-assets-upload.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-assets-upload.response.202.messages.message`; string, required)
  - `documentation_url` (`worker-assets-upload.response.202.messages.documentation_url`; string, optional)
  - `source` (`worker-assets-upload.response.202.messages.source`; object, optional)
    - `pointer` (`worker-assets-upload.response.202.messages.source.pointer`; string, optional)
- `success` (`worker-assets-upload.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-assets-upload.response.202.result`; object, optional)

### 4XX

Upload Assets response failure.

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

- `errors` (`worker-assets-upload.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-assets-upload.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-assets-upload.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-assets-upload.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/assets/upload/methods/create/index.md
