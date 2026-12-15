---
title: "Delete Object"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Object

Path: API Reference › R2 › Objects

`DELETE /accounts/{account_id}/r2/buckets/{bucket_name}/objects/{object_key}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/objects/{object_key}`

Deletes an object from an R2 bucket.

For most workloads, we recommend using R2's [S3-compatible API](https://developers.cloudflare.com/r2/api/s3/api/) or a [Worker with an R2 binding](https://developers.cloudflare.com/r2/api/workers/workers-api-reference/) instead.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Workers R2 Storage Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-delete-object.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-delete-object.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `object_key` (`r2-delete-object.path.object_key`; string, required) — The key (name) of the object to delete. May contain slashes for path-like keys. A slash (`/`) can be sent literally or percent-encoded as `%2F`; both address the same key. A key with `.` or `..` segments (such as `a/../b`) must have its slashes encoded, because URL parsing resolves those segments, and a key that is exactly `.` or `..` can't be used on this route. Percent-encode other reserved characters, including `?` (`%3F`), `#` (`%23`) and `%` (`%25`). A `+` is a literal plus sign.
  - example: `"path/to/my-object.txt"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-delete-object.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 objects delete <object-key> \
    --bucket-name <bucket-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/objects/$OBJECT_KEY \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const object = await client.r2.buckets.objects.delete('path/to/my-object.txt', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  bucket_name: 'example-bucket',
});

console.log(object.key);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
object = client.r2.buckets.objects.delete(
    object_key="path/to/my-object.txt",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    bucket_name="example-bucket",
)
print(object.key)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/r2"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  object, err := client.R2.Buckets.Objects.Delete(
    context.TODO(),
    "example-bucket",
    "path/to/my-object.txt",
    r2.BucketObjectDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", object.Key)
}

```

## Responses

### 200

Delete Object response.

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
    "key": "path/to/my-object.txt"
  },
  "success": true
}
```

- `errors` (`r2-delete-object.response.200.errors`; array of object, required)
  - `code` (`r2-delete-object.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-delete-object.response.200.errors.message`; string, required)
- `messages` (`r2-delete-object.response.200.messages`; array of string, required)
- `result` (`r2-delete-object.response.200.result`; object, required) — Result of a successful object deletion.
  - `key` (`r2-delete-object.response.200.result.key`; string, optional) — The key (name) of the deleted object.
    - example: `"path/to/my-object.txt"`
- `success` (`r2-delete-object.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Delete Object response failure.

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

- `errors` (`r2-delete-object.response.4XX.errors`; array of object, required)
  - `code` (`r2-delete-object.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-delete-object.response.4XX.errors.message`; string, required)
- `messages` (`r2-delete-object.response.4XX.messages`; array of string, required)
- `result` (`r2-delete-object.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-delete-object.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/objects/methods/delete/index.md
