---
title: "List custom assets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List custom assets

Path: API Reference › Custom Pages › Account Assets

`GET /{account_or_zone}/{account_or_zone_id}/custom_pages/assets`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/custom_pages/assets`

Lists custom assets for an account or zone.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`custom-assets-for-an-account-list-custom-assets.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`custom-assets-for-an-account-list-custom-assets.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`custom-assets-for-an-account-list-custom-assets.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`custom-assets-for-an-account-list-custom-assets.query.per_page`; integer, optional) — Number of custom assets per page.
  - maximum: `200` · minimum: `1` · default: `20`

## Code samples

### cf CLI

```cf
cf custom-pages account-assets list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/custom_pages/assets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const assetListResponse of client.customPages.assets.list({
  account_id: 'account_id',
})) {
  console.log(assetListResponse.description);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.custom_pages.assets.list(
    account_id="account_id",
)
page = page.result[0]
print(page.description)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/custom_pages"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.CustomPages.Assets.List(context.TODO(), custom_pages.AssetListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_custom_page_assets" "example_custom_page_assets" {
  account_id = "account_id"
  zone_id = "zone_id"
}
```

## Responses

### 200

List custom assets response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "description": "Custom 500 error page",
      "last_updated": "2014-01-01T05:20:00.12345Z",
      "name": "my_custom_error_page",
      "size_bytes": 1024,
      "url": "https://example.com/error.html"
    }
  ]
}
```

- `errors` (`custom-assets-for-an-account-list-custom-assets.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-assets-for-an-account-list-custom-assets.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-assets-for-an-account-list-custom-assets.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-assets-for-an-account-list-custom-assets.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-assets-for-an-account-list-custom-assets.response.200.errors.source`; object, optional)
    - `pointer` (`custom-assets-for-an-account-list-custom-assets.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-assets-for-an-account-list-custom-assets.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-assets-for-an-account-list-custom-assets.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-assets-for-an-account-list-custom-assets.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-assets-for-an-account-list-custom-assets.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-assets-for-an-account-list-custom-assets.response.200.messages.source`; object, optional)
    - `pointer` (`custom-assets-for-an-account-list-custom-assets.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-assets-for-an-account-list-custom-assets.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`custom-assets-for-an-account-list-custom-assets.response.200.result_info`; object, optional)
  - `count` (`custom-assets-for-an-account-list-custom-assets.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`custom-assets-for-an-account-list-custom-assets.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`custom-assets-for-an-account-list-custom-assets.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`custom-assets-for-an-account-list-custom-assets.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`custom-assets-for-an-account-list-custom-assets.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`custom-assets-for-an-account-list-custom-assets.response.200.result`; array of object, optional)
  - `description` (`custom-assets-for-an-account-list-custom-assets.response.200.result.description`; string, optional) — A short description of the custom asset.
    - example: `"Custom 500 error page"`
  - `last_updated` (`custom-assets-for-an-account-list-custom-assets.response.200.result.last_updated`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`custom-assets-for-an-account-list-custom-assets.response.200.result.name`; string, optional) — The unique name of the custom asset. Can only contain letters (A-Z, a-z), numbers (0-9), and underscores (_).
    - minLength: `1` · pattern: `^[A-Za-z0-9_]+$` · example: `"my_custom_error_page"`
  - `size_bytes` (`custom-assets-for-an-account-list-custom-assets.response.200.result.size_bytes`; integer, optional) — The size of the asset content in bytes.
    - example: `1024`
  - `url` (`custom-assets-for-an-account-list-custom-assets.response.200.result.url`; string, optional) — The URL where the asset content is fetched from.
    - format: `uri` · example: `"https://example.com/error.html"`

### 4XX

List custom assets response failure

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

- `errors` (`custom-assets-for-an-account-list-custom-assets.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-assets-for-an-account-list-custom-assets.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-assets-for-an-account-list-custom-assets.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-assets-for-an-account-list-custom-assets.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/custom-pages/account-assets/methods/list/index.md
