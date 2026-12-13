---
title: "Create Workers for Platforms Assets Upload Session"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Workers for Platforms Assets Upload Session

Path: API Reference › Workers For Platforms › Dispatch Namespaces › Scripts › Assets › Upload

`POST /accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/assets-upload-session`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/assets-upload-session`

Start uploading a collection of assets for use in a Workers for Platforms script version. To learn more about the direct uploads of assets, see https://developers.cloudflare.com/workers/static-assets/direct-upload/.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Namespace Admin`, `Workers Namespace Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`namespace-worker-script-update-create-assets-upload-session.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dispatch_namespace` (`namespace-worker-script-update-create-assets-upload-session.path.dispatch_namespace`; string, required) — Name of the Workers for Platforms dispatch namespace.
  - pattern: `^.+$` · example: `"my-dispatch-namespace"`
- `script_name` (`namespace-worker-script-update-create-assets-upload-session.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Request body

_Required._

- `manifest` (`namespace-worker-script-update-create-assets-upload-session.manifest`; map of workers\_manifest-value, required) — A manifest ([path]: {hash, size}) map of files to upload. As an example, `/blog/hello-world.html` would be a valid path key.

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
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/dispatch/namespaces/$DISPATCH_NAMESPACE/scripts/$SCRIPT_NAME/assets-upload-session \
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

const assetUpload = await client.workersForPlatforms.dispatch.namespaces.scripts.assetUpload.create(
  'this-is_my_script-01',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    dispatch_namespace: 'my-dispatch-namespace',
    manifest: { foo: { hash: 'hash', size: 0 } },
  },
);

console.log(assetUpload.buckets);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
asset_upload = client.workers_for_platforms.dispatch.namespaces.scripts.asset_upload.create(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    dispatch_namespace="my-dispatch-namespace",
    manifest={
        "foo": {
            "hash": "hash",
            "size": 0,
        }
    },
)
print(asset_upload.buckets)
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
  assetUpload, err := client.WorkersForPlatforms.Dispatch.Namespaces.Scripts.AssetUpload.New(
    context.TODO(),
    "my-dispatch-namespace",
    "this-is_my_script-01",
    workers_for_platforms.DispatchNamespaceScriptAssetUploadNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Manifest: cloudflare.F(map[string]workers_for_platforms.DispatchNamespaceScriptAssetUploadNewParamsManifest{
      "foo": workers_for_platforms.DispatchNamespaceScriptAssetUploadNewParamsManifest{
        Hash: cloudflare.F("hash"),
        Size: cloudflare.F(int64(0)),
      },
      }),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", assetUpload.Buckets)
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

- `errors` (`namespace-worker-script-update-create-assets-upload-session.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-script-update-create-assets-upload-session.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-script-update-create-assets-upload-session.response.200.errors.message`; string, required)
  - `documentation_url` (`namespace-worker-script-update-create-assets-upload-session.response.200.errors.documentation_url`; string, optional)
  - `source` (`namespace-worker-script-update-create-assets-upload-session.response.200.errors.source`; object, optional)
    - `pointer` (`namespace-worker-script-update-create-assets-upload-session.response.200.errors.source.pointer`; string, optional)
- `messages` (`namespace-worker-script-update-create-assets-upload-session.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-script-update-create-assets-upload-session.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-script-update-create-assets-upload-session.response.200.messages.message`; string, required)
  - `documentation_url` (`namespace-worker-script-update-create-assets-upload-session.response.200.messages.documentation_url`; string, optional)
  - `source` (`namespace-worker-script-update-create-assets-upload-session.response.200.messages.source`; object, optional)
    - `pointer` (`namespace-worker-script-update-create-assets-upload-session.response.200.messages.source.pointer`; string, optional)
- `success` (`namespace-worker-script-update-create-assets-upload-session.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`namespace-worker-script-update-create-assets-upload-session.response.200.result`; object, optional)
  - `buckets` (`namespace-worker-script-update-create-assets-upload-session.response.200.result.buckets`; array of array\<string\>, optional) — The requests to make to upload assets.
  - `jwt` (`namespace-worker-script-update-create-assets-upload-session.response.200.result.jwt`; string, optional) — A JWT to use as authentication for uploading assets.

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

- `errors` (`namespace-worker-script-update-create-assets-upload-session.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`namespace-worker-script-update-create-assets-upload-session.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`namespace-worker-script-update-create-assets-upload-session.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`namespace-worker-script-update-create-assets-upload-session.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-for-platforms/dispatch-namespaces/scripts/assets/upload/methods/create-session/index.md
