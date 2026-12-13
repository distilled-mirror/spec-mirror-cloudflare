---
title: "List images V2"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List images V2

Path: API Reference › Images

`GET /accounts/{account_id}/images/v2`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v2`

List up to 10000 images from CF Images, with up to 1000 results per page. Use the optional parameters below to get a specific range of images.
Pagination is supported via continuation_token.

**Metadata Filtering (Optional):**

You can optionally filter images by custom metadata fields using the `meta.<field>[<operator>]=<value>` syntax.

**Supported Operators:**
- `eq` / `eq:string` / `eq:number` / `eq:boolean` - Exact match
- `gt` / `gt:number` - Greater than (number only)
- `gte` / `gte:number` - Greater than or equal (number only)
- `lt` / `lt:number` - Less than (number only)
- `lte` / `lte:number` - Less than or equal (number only)
- `in` / `in:string` / `in:number` - Match any value in list (pipe-separated)

**Metadata Filter Constraints:**
- Maximum 5 metadata filters per request
- Maximum 5 levels of nesting (e.g., `meta.first.second.third.fourth.fifth`)
- Maximum 10 elements for list operators (`in`)
- Supports string, number, and boolean value types
- Range operators (`gt`, `gte`, `lt`, `lte`) only accept numeric values

**Filter Consistency:**
Filters are combined with AND logic. The system does not validate whether filter combinations are logically consistent. For example, `meta.priority[eq:number]=5&meta.priority[lte:number]=3` will return zero results because no value can satisfy both conditions simultaneously. It is the caller's responsibility to ensure filter combinations make sense.

**Examples:**
```
# List all images
/images/v2

# Filter by metadata [eq]
/images/v2?meta.status[eq:string]=active

# Filter by metadata [in]
/images/v2?meta.status[in]=pending|deleted|flagged

# Filter by metadata [in:number]
/images/v2?meta.ratings[in:number]=4|5

# Filter by metadata range [gte:number]
/images/v2?meta.priority[gte:number]=1

# Filter by bounded range
/images/v2?meta.priority[gte:number]=1&meta.priority[lte:number]=5

# Filter by nested metadata
/images/v2?meta.region.name[eq]=eu-west

# Combine metadata filters with creator
/images/v2?meta.status[eq]=active&creator=user123

# Multiple metadata filters (AND logic)
/images/v2?meta.status[eq]=active&meta.priority[eq:number]=5
```

Accepted token permissions (at least one required): `Images Metadata Read`, `Images Read`, `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-list-images-v2.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `continuation_token` (`cloudflare-images-list-images-v2.query.continuation_token`; string, optional) — Continuation token to fetch next page. Passed as a query param when requesting List V2 api endpoint.
  - maxLength: `32` · example: `"iD0bxlWFSVUWsDHbzIqvDkgBW4otifAAuGXLz1n8BQA"`
- `per_page` (`cloudflare-images-list-images-v2.query.per_page`; number, optional) — Number of items per page
  - maximum: `10000` · minimum: `10` · default: `1000`
- `sort_order` (`cloudflare-images-list-images-v2.query.sort_order`; string, optional) — Sorting order by upload time
  - one of `"asc"`, `"desc"` · default: `"desc"`
- `creator` (`cloudflare-images-list-images-v2.query.creator`; string, optional) — Internal user ID set within the creator field. Setting to empty string "" will return images where creator field is not set
- `meta.<field>[<operator>]` (`cloudflare-images-list-images-v2.query.meta.<field>[<operator>]`; string, optional) — Optional metadata filter(s). Multiple filters can be combined with AND logic. **Operators:** - `eq`, `eq:string`, `eq:number`, `eq:boolean` - Exact match - `gt`, `gt:number` - Greater than (number only) - `gte`, `gte:number` - Greater than or equal (number only) - `lt`, `lt:number` - Less than (number only) - `lte`, `lte:number` - Less than or equal (number only) - `in`, `in:string`, `in:number` - Match any value in pipe-separated list **Examples:** - `meta.status[eq]=active` - `meta.priority[eq:number]=5` - `meta.enabled[eq:boolean]=true` - `meta.priority[gte:number]=1` - `meta.score[lt:number]=100` - `meta.region[in]=us-east|us-west|eu-west` **Note:** Filter consistency is not validated. Contradictory filters (e.g., `meta.priority[eq:number]=5&meta.priority[lte:number]=3`) will return zero results.

## Code samples

### cf CLI

```cf
cf images list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v2 \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const v2s = await client.images.v2.list({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(v2s.continuation_token);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
v2s = client.images.v2.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(v2s.continuation_token)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/images"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  v2s, err := client.Images.V2.List(context.TODO(), images.V2ListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", v2s.ContinuationToken)
}

```

## Responses

### 200

List images response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "continuation_token": "iD0bxlWFSVUWsDHbzIqvDkgBW4otifAAuGXLz1n8BQA",
    "images": [
      {
        "creator": "107b9558-dd06-4bbd-5fef-9c2c16bb7900",
        "filename": "logo.png",
        "id": "107b9558-dd06-4bbd-5fef-9c2c16bb7900",
        "meta": {
          "key": "value"
        },
        "requireSignedURLs": true,
        "uploaded": "2014-01-02T02:20:00.123Z",
        "variants": [
          "https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/thumbnail",
          "https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/hero",
          "https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/original"
        ]
      }
    ]
  },
  "success": true
}
```

- `errors` (`cloudflare-images-list-images-v2.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-list-images-v2.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-list-images-v2.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-list-images-v2.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-list-images-v2.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-list-images-v2.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-list-images-v2.response.200.result`; object, required)
  - `images` (`cloudflare-images-list-images-v2.response.200.result.images`; array of object, optional)
    - `creator` (`cloudflare-images-list-images-v2.response.200.result.images.creator`; string, optional, nullable) — Can set the creator field with an internal user ID.
      - maxLength: `1024` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
    - `filename` (`cloudflare-images-list-images-v2.response.200.result.images.filename`; string, optional) — Image file name.
      - maxLength: `255` · example: `"logo.png"`
    - `id` (`cloudflare-images-list-images-v2.response.200.result.images.id`; string, optional) — Image unique identifier.
      - maxLength: `32` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
    - `meta` (`cloudflare-images-list-images-v2.response.200.result.images.meta`; object, optional) — User modifiable key-value store. Can be used for keeping references to another system of record for managing images. Metadata must not exceed 1024 bytes.
      - example: `{"key":"value"}`
    - `requireSignedURLs` (`cloudflare-images-list-images-v2.response.200.result.images.requireSignedURLs`; boolean, optional) — Indicates whether the image can be a accessed only using it's UID. If set to true, a signed token needs to be generated with a signing key to view the image.
      - default: `false` · example: `true`
    - `uploaded` (`cloudflare-images-list-images-v2.response.200.result.images.uploaded`; string, optional) — When the media item was uploaded.
      - format: `date-time` · example: `"2014-01-02T02:20:00.123Z"`
    - `variants` (`cloudflare-images-list-images-v2.response.200.result.images.variants`; images\_image\_variants (array), optional) — Object specifying available variants for an image.
      - example: `["https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/thumbnail","https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/hero","https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/original"]`
      - any of the following: `images_image_thumbnail_url`, `images_image_hero_url`, `images_image_original_url`
- `success` (`cloudflare-images-list-images-v2.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 400

Bad request

#### Example

```json
{
  "errors": [
    {
      "code": 5400,
      "message": "Unsupported metadata filter operator: 'not-eq'"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`cloudflare-images-list-images-v2.response.400.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-images-list-images-v2.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-images-list-images-v2.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-images-list-images-v2.response.400.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`

### 4XX

List images response failure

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

- `errors` (`cloudflare-images-list-images-v2.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-images-list-images-v2.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-images-list-images-v2.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-images-list-images-v2.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/images/methods/list/index.md
