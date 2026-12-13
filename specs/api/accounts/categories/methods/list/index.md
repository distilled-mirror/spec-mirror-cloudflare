---
title: "List application categories"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List application categories

Path: API Reference › Accounts › Categories

`GET /accounts/{account_id}/resource-library/categories`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/resource-library/categories`

List the categories available for classifying applications, ordered by name, ignoring the case of the letters A to Z.
Results are paginated by `offset` or `cursor`.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`, `Resource Library Read`, `Resource Library Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getResourceLibraryCategories.path.account_id`; string, required) — Account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `limit` (`getResourceLibraryCategories.query.limit`; integer, optional) — Number of results to return. Defaults to 25; values are clamped to 1–250.
  - default: `25`
- `offset` (`getResourceLibraryCategories.query.offset`; integer, optional) — Number of results to skip. Defaults to 0; negative values are clamped to 0. Ignored when `cursor` is provided.
  - default: `0`
- `cursor` (`getResourceLibraryCategories.query.cursor`; string, optional) — Opaque value from `result_info.cursor` of the previous response. Returns the categories that follow it. `limit` may change between requests. An empty value is the same as no cursor. A modified cursor, or one returned by a different list, returns `400`.

## Code samples

### cf CLI

```cf
cf accounts categories list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/resource-library/categories \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const categoryListResponse of client.zeroTrust.resourceLibrary.categories.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(categoryListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.resource_library.categories.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.ResourceLibrary.Categories.List(context.TODO(), zero_trust.ResourceLibraryCategoryListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_resource_library_categories" "example_zero_trust_resource_library_categories" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get all application categories response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 10,
    "cursor": "string",
    "page": 0,
    "per_page": 25,
    "total_count": 2000,
    "total_pages": 80
  },
  "result": [
    {
      "created_at": "2025-01-01T00:00:00Z",
      "description": "Category description",
      "id": 12,
      "name": "Category name"
    }
  ]
}
```

- `errors` (`getResourceLibraryCategories.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`getResourceLibraryCategories.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`getResourceLibraryCategories.response.200.errors.message`; string, required)
  - `documentation_url` (`getResourceLibraryCategories.response.200.errors.documentation_url`; string, optional)
  - `source` (`getResourceLibraryCategories.response.200.errors.source`; object, optional)
    - `pointer` (`getResourceLibraryCategories.response.200.errors.source.pointer`; string, optional)
- `messages` (`getResourceLibraryCategories.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`getResourceLibraryCategories.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`getResourceLibraryCategories.response.200.messages.message`; string, required)
  - `documentation_url` (`getResourceLibraryCategories.response.200.messages.documentation_url`; string, optional)
  - `source` (`getResourceLibraryCategories.response.200.messages.source`; object, optional)
    - `pointer` (`getResourceLibraryCategories.response.200.messages.source.pointer`; string, optional)
- `success` (`getResourceLibraryCategories.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`getResourceLibraryCategories.response.200.result_info`; object, optional)
  - `count` (`getResourceLibraryCategories.response.200.result_info.count`; number, optional) — Returns the number of results in this response.
    - example: `10`
  - `cursor` (`getResourceLibraryCategories.response.200.result_info.cursor`; string, optional) — Returns an opaque cursor for the next page when more results follow. Send it as the `cursor` query parameter. Omitted on the last page.
  - `page` (`getResourceLibraryCategories.response.200.result_info.page`; number, optional) — Returns the zero-based result offset, not a page number. Returns 0 when the request used a cursor.
    - example: `0`
  - `per_page` (`getResourceLibraryCategories.response.200.result_info.per_page`; number, optional) — Returns the effective `limit` for this response.
    - example: `25`
  - `total_count` (`getResourceLibraryCategories.response.200.result_info.total_count`; number, optional) — Returns the number of results matching the request before pagination.
    - example: `2000`
  - `total_pages` (`getResourceLibraryCategories.response.200.result_info.total_pages`; number, optional) — Returns the number of pages at the effective `limit`, including 0 when there are no matches.
    - example: `80`
- `result` (`getResourceLibraryCategories.response.200.result`; array of object, optional) — Returns the list of categories.
  - `created_at` (`getResourceLibraryCategories.response.200.result.created_at`; string, required) — Returns the category creation time.
    - example: `"2025-01-01T00:00:00Z"`
  - `description` (`getResourceLibraryCategories.response.200.result.description`; string, required) — Returns the category description.
    - example: `"Category description"`
  - `id` (`getResourceLibraryCategories.response.200.result.id`; integer, required) — Numeric identifier for an application category.
    - format: `int64` · maximum: `4294967295` · minimum: `1` · example: `12`
  - `name` (`getResourceLibraryCategories.response.200.result.name`; string, required) — Returns the category name.
    - example: `"Category name"`

### 503

A cursor was sent while cursor pagination is not available.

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

- `errors` (`getResourceLibraryCategories.response.503.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getResourceLibraryCategories.response.503.messages`; array of object, required)
  - example: `[]`
- `result` (`getResourceLibraryCategories.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`getResourceLibraryCategories.response.503.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Get application categories response failure.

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

- `errors` (`getResourceLibraryCategories.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getResourceLibraryCategories.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`getResourceLibraryCategories.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`getResourceLibraryCategories.response.4XX.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/categories/methods/list/index.md
