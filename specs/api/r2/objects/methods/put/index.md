---
title: "Upload Object"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload Object

Path: API Reference › R2 › Objects

`PUT /accounts/{account_id}/r2/buckets/{bucket_name}/objects/{object_key}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/objects/{object_key}`

Uploads an object to an R2 bucket. The object body is provided as the request body. Returns metadata about the uploaded object.

The maximum upload size for this endpoint is 300 MB. For most workloads, we recommend using R2's [S3-compatible API](https://developers.cloudflare.com/r2/api/s3/api/) or a [Worker with an R2 binding](https://developers.cloudflare.com/r2/api/workers/workers-api-reference/) instead.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Workers R2 Storage Bucket Item Write`, `Workers R2 Storage Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-put-object.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-put-object.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `object_key` (`r2-put-object.path.object_key`; string, required) — The key (name) to assign to the object. May contain slashes for path-like keys. A slash (`/`) can be sent literally or percent-encoded as `%2F`; both address the same key. A key with `.` or `..` segments (such as `a/../b`) must have its slashes encoded, because URL parsing resolves those segments, and a key that is exactly `.` or `..` can't be used on this route. Percent-encode other reserved characters, including `?` (`%3F`), `#` (`%23`) and `%` (`%25`). A `+` is a literal plus sign.
  - example: `"path/to/my-object.txt"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-put-object.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`
- `Content-Type` (`r2-put-object.header.Content-Type`; string, optional) — The MIME type of the object being uploaded.
- `Content-Length` (`r2-put-object.header.Content-Length`; integer, optional) — The size of the object body in bytes.
- `cf-r2-storage-class` (`r2-put-object.header.cf-r2-storage-class`; string, optional) — Storage class for this object. Overrides the bucket default.
  - one of `"Standard"`, `"InfrequentAccess"` · default: `"Standard"`

## Request body (application/octet-stream)

_Required._

Type: `string`

- format: `binary`

## Example request

```text
string
```

## Code samples

### cf CLI

```cf
cf r2 objects put <object-key> \
    --bucket-name <bucket-name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/objects/$OBJECT_KEY \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/octet-stream' \
    --data-binary @request-body
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.r2.buckets.objects.upload(
  'path/to/my-object.txt',
  fs.createReadStream('path/to/file'),
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', bucket_name: 'example-bucket' },
);

console.log(response.etag);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.r2.buckets.objects.upload(
    object_key="path/to/my-object.txt",
    body=b"Example data",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    bucket_name="example-bucket",
)
print(response.etag)
```

### Go

```go
package main

import (
  "bytes"
  "context"
  "fmt"
  "io"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/r2"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.R2.Buckets.Objects.Upload(
    context.TODO(),
    "example-bucket",
    "path/to/my-object.txt",
    io.Reader(bytes.NewBuffer([]byte("Example data"))),
    r2.BucketObjectUploadParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Etag)
}

```

## Responses

### 200

Upload Object response.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {
    "etag": "d41d8cd98f00b204e9800998ecf8427e",
    "key": "path/to/my-object.txt",
    "size": "1048576",
    "storage_class": "Standard",
    "uploaded": "2024-01-15T10:30:00Z",
    "version": "3fd5b4a8-1234-5678-abcd-ef0123456789"
  },
  "success": true
}
```

- `errors` (`r2-put-object.response.200.errors`; array of object, required)
  - `code` (`r2-put-object.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-put-object.response.200.errors.message`; string, required)
- `messages` (`r2-put-object.response.200.messages`; array of string, required)
- `result` (`r2-put-object.response.200.result`; object, required) — Result of a successful object upload.
  - `etag` (`r2-put-object.response.200.result.etag`; string, optional) — The entity tag for the uploaded object.
    - example: `"d41d8cd98f00b204e9800998ecf8427e"`
  - `key` (`r2-put-object.response.200.result.key`; string, optional) — The key (name) of the uploaded object.
    - example: `"path/to/my-object.txt"`
  - `size` (`r2-put-object.response.200.result.size`; string, optional) — The size of the uploaded object in bytes (as a string).
    - example: `"1048576"`
  - `storage_class` (`r2-put-object.response.200.result.storage_class`; string, optional) — Storage class for newly uploaded objects, unless specified otherwise.
    - one of `"Standard"`, `"InfrequentAccess"` · default: `"Standard"`
  - `uploaded` (`r2-put-object.response.200.result.uploaded`; string, optional) — The date and time the object was uploaded.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `version` (`r2-put-object.response.200.result.version`; string, optional) — The version UUID of the uploaded object.
    - example: `"3fd5b4a8-1234-5678-abcd-ef0123456789"`
- `success` (`r2-put-object.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Upload Object response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`r2-put-object.response.4XX.errors`; array of object, required)
  - `code` (`r2-put-object.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-put-object.response.4XX.errors.message`; string, required)
- `messages` (`r2-put-object.response.4XX.messages`; array of string, required)
- `result` (`r2-put-object.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-put-object.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/objects/methods/put/index.md
