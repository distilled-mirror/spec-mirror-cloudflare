---
title: "Create Worker Assets Upload Session"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Worker Assets Upload Session

Path: API Reference › Workers › Assets › Upload

`POST /accounts/{account_id}/workers/scripts/{script_name}/assets-upload-session`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/assets-upload-session`

Start uploading a collection of assets for use in a Worker version. To learn more about the direct uploads of assets, see https://developers.cloudflare.com/workers/static-assets/direct-upload/.

Accepted token permissions (at least one required): `Workers Admin`, `Workers Scripts Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-script-update-create-assets-upload-session.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-script-update-create-assets-upload-session.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Request body

_Required._

- `manifest` (`worker-script-update-create-assets-upload-session.manifest`; map of workers\_manifest-value, required) — A manifest ([path]: {hash, size}) map of files to upload. As an example, `/blog/hello-world.html` would be a valid path key.

## Example request

```json
{
  "manifest": {
    "property1": {
      "hash": "string",
      "size": 0
    },
    "property2": {
      "hash": "string",
      "size": 0
    }
  }
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/assets-upload-session \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"manifest":{}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const upload = await client.workers.scripts.assets.upload.create('this-is_my_script-01', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  manifest: { foo: { hash: 'hash', size: 0 } },
});

console.log(upload.buckets);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
upload = client.workers.scripts.assets.upload.create(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    manifest={
        "foo": {
            "hash": "hash",
            "size": 0,
        }
    },
)
print(upload.buckets)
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
  upload, err := client.Workers.Scripts.Assets.Upload.New(
    context.TODO(),
    "this-is_my_script-01",
    workers.ScriptAssetUploadNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Manifest: cloudflare.F(map[string]workers.ScriptAssetUploadNewParamsManifest{
      "foo": workers.ScriptAssetUploadNewParamsManifest{
        Hash: cloudflare.F("hash"),
        Size: cloudflare.F(int64(0)),
      },
      }),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", upload.Buckets)
}

```

## Responses

### 200

Create Assets Upload Session response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "buckets": [
      [
        "string"
      ]
    ],
    "jwt": "string"
  }
}
```

- `errors` (`worker-script-update-create-assets-upload-session.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-script-update-create-assets-upload-session.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-script-update-create-assets-upload-session.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-script-update-create-assets-upload-session.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-script-update-create-assets-upload-session.response.200.errors.source`; object, optional)
    - `pointer` (`worker-script-update-create-assets-upload-session.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-script-update-create-assets-upload-session.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-script-update-create-assets-upload-session.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-script-update-create-assets-upload-session.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-script-update-create-assets-upload-session.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-script-update-create-assets-upload-session.response.200.messages.source`; object, optional)
    - `pointer` (`worker-script-update-create-assets-upload-session.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-script-update-create-assets-upload-session.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-script-update-create-assets-upload-session.response.200.result`; object, optional)
  - `buckets` (`worker-script-update-create-assets-upload-session.response.200.result.buckets`; array of array\<string\>, optional) — The requests to make to upload assets.
  - `jwt` (`worker-script-update-create-assets-upload-session.response.200.result.jwt`; string, optional) — A JWT to use as authentication for uploading assets.

### 4XX

Create Assets Upload Session response failure.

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

- `errors` (`worker-script-update-create-assets-upload-session.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-script-update-create-assets-upload-session.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-script-update-create-assets-upload-session.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-script-update-create-assets-upload-session.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/assets/upload/methods/create-session/index.md
