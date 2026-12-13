---
title: "List Objects"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Objects

Path: API Reference › R2 › Objects

`GET /accounts/{account_id}/r2/buckets/{bucket_name}/objects`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/objects`

Lists objects in an R2 bucket. Returns object metadata including key, size, etag, last modified date, HTTP metadata, and custom metadata.

For most workloads, we recommend using R2's [S3-compatible API](https://developers.cloudflare.com/r2/api/s3/api/) or a [Worker with an R2 binding](https://developers.cloudflare.com/r2/api/workers/workers-api-reference/) instead.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers R2 Storage Bucket Item Write`, `Workers R2 Storage Bucket Item Read`, `Workers R2 Storage Write`, `Workers R2 Storage Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-list-objects.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-list-objects.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`

## Query parameters

- `per_page` (`r2-list-objects.query.per_page`; integer, optional) — Maximum number of objects to return per page.
  - maximum: `1000` · minimum: `1` · default: `20`
- `prefix` (`r2-list-objects.query.prefix`; string, optional) — Restricts results to only those objects whose keys begin with the specified prefix.
- `delimiter` (`r2-list-objects.query.delimiter`; string, optional) — A single character used to group keys. All keys that contain the delimiter between the prefix and the first occurrence of the delimiter after the prefix are grouped under a single result element.
- `cursor` (`r2-list-objects.query.cursor`; string, optional) — Pagination cursor received from a previous List Objects call. Used to retrieve the next page of results.
- `start_after` (`r2-list-objects.query.start_after`; string, optional) — Returns objects with keys that come after the specified key in lexicographic order.

## Header parameters

- `cf-r2-jurisdiction` (`r2-list-objects.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 objects list \
    --bucket-name <bucket-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/objects \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const objectListResponse of client.r2.buckets.objects.list('example-bucket', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(objectListResponse.custom_metadata);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.r2.buckets.objects.list(
    bucket_name="example-bucket",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.custom_metadata)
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
  page, err := client.R2.Buckets.Objects.List(
    context.TODO(),
    "example-bucket",
    r2.BucketObjectListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List Objects response.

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
  "result": [
    {
      "custom_metadata": {},
      "etag": "d41d8cd98f00b204e9800998ecf8427e",
      "http_metadata": {
        "cacheControl": "max-age=3600",
        "cacheExpiry": "2024-12-31T23:59:59Z",
        "contentDisposition": "attachment; filename=\"example.jpg\"",
        "contentEncoding": "gzip",
        "contentLanguage": "en-US",
        "contentType": "image/jpeg"
      },
      "key": "path/to/my-object.txt",
      "last_modified": "2024-01-15T10:30:00Z",
      "size": 1048576,
      "ssec": false,
      "storage_class": "Standard"
    }
  ],
  "result_info": {
    "cursor": "eyJrZXkiOiJwYXRoL3RvL215LW9iamVjdC50eHQifQ==",
    "delimited": [
      "path/to/",
      "another/path/"
    ],
    "is_truncated": true,
    "per_page": 20
  },
  "success": true
}
```

- `errors` (`r2-list-objects.response.200.errors`; array of object, required)
  - `code` (`r2-list-objects.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-list-objects.response.200.errors.message`; string, required)
- `messages` (`r2-list-objects.response.200.messages`; array of string, required)
- `result` (`r2-list-objects.response.200.result`; array of object, required)
  - `custom_metadata` (`r2-list-objects.response.200.result.custom_metadata`; map of string, optional) — Custom metadata key-value pairs associated with the object.
    - example: `{}`
  - `etag` (`r2-list-objects.response.200.result.etag`; string, optional) — The entity tag for the object. In JSON list/get responses this is the raw hex digest (without surrounding quotes). The HTTP `ETag` response header on Get Object follows RFC 7232 and IS wrapped in surrounding double-quotes.
    - example: `"d41d8cd98f00b204e9800998ecf8427e"`
  - `http_metadata` (`r2-list-objects.response.200.result.http_metadata`; object, optional) — HTTP metadata associated with an R2 object.
    - `cacheControl` (`r2-list-objects.response.200.result.http_metadata.cacheControl`; string, optional) — Specifies caching behavior for the object.
      - example: `"max-age=3600"`
    - `cacheExpiry` (`r2-list-objects.response.200.result.http_metadata.cacheExpiry`; string, optional) — The date and time at which the object's cache entry expires.
      - format: `date-time` · example: `"2024-12-31T23:59:59Z"`
    - `contentDisposition` (`r2-list-objects.response.200.result.http_metadata.contentDisposition`; string, optional) — Specifies presentational information for the object.
      - example: `"attachment; filename=\"example.jpg\""`
    - `contentEncoding` (`r2-list-objects.response.200.result.http_metadata.contentEncoding`; string, optional) — Specifies the content encoding applied to the object.
      - example: `"gzip"`
    - `contentLanguage` (`r2-list-objects.response.200.result.http_metadata.contentLanguage`; string, optional) — The language of the object content.
      - example: `"en-US"`
    - `contentType` (`r2-list-objects.response.200.result.http_metadata.contentType`; string, optional) — The MIME type of the object.
      - example: `"image/jpeg"`
  - `key` (`r2-list-objects.response.200.result.key`; string, optional) — The object key (name).
    - example: `"path/to/my-object.txt"`
  - `last_modified` (`r2-list-objects.response.200.result.last_modified`; string, optional) — The date and time the object was last modified.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `size` (`r2-list-objects.response.200.result.size`; integer, optional) — The size of the object in bytes.
    - example: `1048576`
  - `ssec` (`r2-list-objects.response.200.result.ssec`; boolean, optional) — Whether the object is encrypted with a customer-supplied encryption key.
    - example: `false`
  - `storage_class` (`r2-list-objects.response.200.result.storage_class`; string, optional) — Storage class for newly uploaded objects, unless specified otherwise.
    - one of `"Standard"`, `"InfrequentAccess"` · default: `"Standard"`
- `success` (`r2-list-objects.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result_info` (`r2-list-objects.response.200.result_info`; object, optional) — Pagination information for list objects responses.
  - `cursor` (`r2-list-objects.response.200.result_info.cursor`; string, optional) — Pagination cursor to use in the next List Objects call to retrieve the next page of results.
    - example: `"eyJrZXkiOiJwYXRoL3RvL215LW9iamVjdC50eHQifQ=="`
  - `delimited` (`r2-list-objects.response.200.result_info.delimited`; array of string, optional) — Common prefixes found when a delimiter is specified. Each entry represents a group of keys sharing a common prefix up to the delimiter. Equivalent to S3's `CommonPrefixes` in `ListObjectsV2`; the field name differs because of the existing R2 API wire format.
    - example: `["path/to/","another/path/"]`
  - `is_truncated` (`r2-list-objects.response.200.result_info.is_truncated`; boolean, optional) — Whether the result was truncated. If true, use the cursor to retrieve the next page.
    - example: `true`
  - `per_page` (`r2-list-objects.response.200.result_info.per_page`; integer, optional) — The maximum number of objects returned per page.
    - example: `20`

### 4XX

List Objects response failure.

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

- `errors` (`r2-list-objects.response.4XX.errors`; array of object, required)
  - `code` (`r2-list-objects.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-list-objects.response.4XX.errors.message`; string, required)
- `messages` (`r2-list-objects.response.4XX.messages`; array of string, required)
- `result` (`r2-list-objects.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-list-objects.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/objects/methods/list/index.md
