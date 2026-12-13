---
title: "List Buckets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Buckets

Path: API Reference › R2 › Buckets

`GET /accounts/{account_id}/r2/buckets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets`

Lists a page of R2 buckets in the account and selected jurisdiction. Use the returned cursor to retrieve the next page.

Accepted token permissions (at least one required): `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers R2 Storage Write`, `Workers R2 Storage Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-list-buckets.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `name_contains` (`r2-list-buckets.query.name_contains`; string, optional) — Bucket names to filter by. Only buckets with this phrase in their name will be returned.
  - example: `"my-bucket"`
- `start_after` (`r2-list-buckets.query.start_after`; string, optional) — Bucket name to start searching after. Buckets are ordered lexicographically.
  - example: `"my-bucket"`
- `per_page` (`r2-list-buckets.query.per_page`; number, optional) — Maximum number of buckets to return in a single call.
  - maximum: `1000` · minimum: `1` · default: `20`
- `order` (`r2-list-buckets.query.order`; string, optional) — Field to order buckets by.
  - one of `"name"`
- `direction` (`r2-list-buckets.query.direction`; string, optional) — Direction to order buckets.
  - one of `"asc"`, `"desc"` · example: `"desc"`
- `cursor` (`r2-list-buckets.query.cursor`; string, optional) — Pagination cursor received during the last List Buckets call. R2 buckets are paginated using cursors instead of page numbers.

## Header parameters

- `cf-r2-jurisdiction` (`r2-list-buckets.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 buckets list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const buckets = await client.r2.buckets.list({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(buckets.buckets);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
buckets = client.r2.buckets.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(buckets.buckets)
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
  buckets, err := client.R2.Buckets.List(context.TODO(), r2.BucketListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", buckets.Buckets)
}

```

## Responses

### 200

List Buckets response.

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
    "buckets": [
      {
        "creation_date": "string",
        "jurisdiction": "default",
        "location": "apac",
        "name": "example-bucket",
        "storage_class": "Standard"
      }
    ]
  },
  "success": true,
  "result_info": {
    "cursor": "1-JTdCJTIydiUyMiUzQTElMkMlMjJzdGFydEFmdGVyJTIyJTNBJTIyZGF2aWRwdWJsaWMlMjIlN0Q=",
    "per_page": 20,
    "total_count": 42
  }
}
```

- `errors` (`r2-list-buckets.response.200.errors`; array of object, required)
  - `code` (`r2-list-buckets.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-list-buckets.response.200.errors.message`; string, required)
- `messages` (`r2-list-buckets.response.200.messages`; array of string, required)
- `result` (`r2-list-buckets.response.200.result`; object, required)
  - `buckets` (`r2-list-buckets.response.200.result.buckets`; array of object, required)
    - `creation_date` (`r2-list-buckets.response.200.result.buckets.creation_date`; string, optional) — Creation timestamp.
    - `jurisdiction` (`r2-list-buckets.response.200.result.buckets.jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
      - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`
    - `location` (`r2-list-buckets.response.200.result.buckets.location`; string, optional) — Location of the bucket.
      - one of `"apac"`, `"eeur"`, `"enam"`, `"weur"`, `"wnam"`, `"oc"`
    - `name` (`r2-list-buckets.response.200.result.buckets.name`; string, optional) — Name of the bucket.
      - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
    - `storage_class` (`r2-list-buckets.response.200.result.buckets.storage_class`; string, optional) — Storage class for newly uploaded objects, unless specified otherwise.
      - one of `"Standard"`, `"InfrequentAccess"` · default: `"Standard"`
- `success` (`r2-list-buckets.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result_info` (`r2-list-buckets.response.200.result_info`; object, required)
  - `total_count` (`r2-list-buckets.response.200.result_info.total_count`; integer, required) — Total number of active buckets in the requested jurisdiction. This count is not affected by filtering or pagination and is eventually consistent for accounts with elevated bucket limits.
    - minimum: `0` · example: `42`
  - `cursor` (`r2-list-buckets.response.200.result_info.cursor`; string, optional) — A continuation token that should be used to fetch the next page of results.
    - example: `"1-JTdCJTIydiUyMiUzQTElMkMlMjJzdGFydEFmdGVyJTIyJTNBJTIyZGF2aWRwdWJsaWMlMjIlN0Q="`
  - `per_page` (`r2-list-buckets.response.200.result_info.per_page`; number, optional) — Maximum number of results on this page.
    - example: `20`

### 4XX

List Buckets response failure.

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

- `errors` (`r2-list-buckets.response.4XX.errors`; array of object, required)
  - `code` (`r2-list-buckets.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-list-buckets.response.4XX.errors.message`; string, required)
- `messages` (`r2-list-buckets.response.4XX.messages`; array of string, required)
- `result` (`r2-list-buckets.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-list-buckets.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/methods/list/index.md
