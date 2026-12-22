---
title: "Get Object"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Object

Path: API Reference › R2 › Objects

`GET /accounts/{account_id}/r2/buckets/{bucket_name}/objects/{object_key}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/objects/{object_key}`

Retrieves an object from an R2 bucket. Returns the object body along with metadata headers.

For most workloads, we recommend using R2's [S3-compatible API](https://developers.cloudflare.com/r2/api/s3/api/) or a [Worker with an R2 binding](https://developers.cloudflare.com/r2/api/workers/workers-api-reference/) instead.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers R2 Storage Bucket Item Write`, `Workers R2 Storage Bucket Item Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-get-object.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-get-object.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `object_key` (`r2-get-object.path.object_key`; string, required) — The key (name) of the object to retrieve. May contain slashes for path-like keys. A slash (`/`) can be sent literally or percent-encoded as `%2F`; both address the same key. A key with `.` or `..` segments (such as `a/../b`) must have its slashes encoded, because URL parsing resolves those segments, and a key that is exactly `.` or `..` can't be used on this route. Percent-encode other reserved characters, including `?` (`%3F`), `#` (`%23`) and `%` (`%25`). A `+` is a literal plus sign.
  - example: `"path/to/my-object.txt"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-get-object.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`
- `If-None-Match` (`r2-get-object.header.If-None-Match`; string, optional) — Returns the object only if its ETag does not match the given value.
- `If-Modified-Since` (`r2-get-object.header.If-Modified-Since`; string, optional) — Returns the object only if it has been modified since the specified time. Must be formatted as an HTTP-date (RFC 7231), e.g. `Tue, 15 Jan 2024 10:30:00 GMT`.

## Code samples

### cf CLI

```cf
cf r2 objects get <object-key> \
    --bucket-name <bucket-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/objects/$OBJECT_KEY \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const object = await client.r2.buckets.objects.get('path/to/my-object.txt', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  bucket_name: 'example-bucket',
});

console.log(object);

const content = await object.blob();
console.log(content);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
object = client.r2.buckets.objects.get(
    object_key="path/to/my-object.txt",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    bucket_name="example-bucket",
)
print(object)
content = object.read()
print(content)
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
  object, err := client.R2.Buckets.Objects.Get(
    context.TODO(),
    "example-bucket",
    "path/to/my-object.txt",
    r2.BucketObjectGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", object)
}

```

## Responses

### 200

Get Object response. Returns the object body with metadata headers.

#### Example

```text
string
```

Headers:

- `Content-Length` (`r2-get-object.response.200.header.Content-Length`; integer, optional) — The size of the object in bytes.
- `ETag` (`r2-get-object.response.200.header.ETag`; string, optional) — The entity tag for the object, wrapped in double-quotes per RFC 7232, e.g. `"d41d8cd98f00b204e9800998ecf8427e"`.
- `Last-Modified` (`r2-get-object.response.200.header.Last-Modified`; string, optional) — The date and time the object was last modified, formatted as an HTTP-date (RFC 7231), e.g. `Tue, 15 Jan 2024 10:30:00 GMT`.
- `cf-r2-storage-class` (`r2-get-object.response.200.header.cf-r2-storage-class`; string, optional) — The storage class of the object.
  - one of `"Standard"`, `"InfrequentAccess"` · default: `"Standard"`

#### Body (application/octet-stream)

Type: `string`

- format: `binary`

### 304

Not Modified. Returned when conditional request headers indicate the object has not changed.

### 4XX

Get Object response failure.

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

- `errors` (`r2-get-object.response.4XX.errors`; array of object, required)
  - `code` (`r2-get-object.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-object.response.4XX.errors.message`; string, required)
- `messages` (`r2-get-object.response.4XX.messages`; array of string, required)
- `result` (`r2-get-object.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-get-object.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/objects/methods/get/index.md
