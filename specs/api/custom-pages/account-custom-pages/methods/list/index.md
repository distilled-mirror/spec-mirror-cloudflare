---
title: "List custom pages"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List custom pages

Path: API Reference › Custom Pages › Account Custom Pages

`GET /{account_or_zone}/{account_or_zone_id}/custom_pages`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/custom_pages`

Lists all custom page configurations for an account or zone.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`custom-pages-for-an-account-list-custom-pages.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`custom-pages-for-an-account-list-custom-pages.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf custom-pages account-custom-pages list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/custom_pages \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const customPageListResponse of client.customPages.list({ account_id: 'account_id' })) {
  console.log(customPageListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.custom_pages.list(
    account_id="account_id",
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
  "github.com/cloudflare/cloudflare-go/custom_pages"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.CustomPages.List(context.TODO(), custom_pages.CustomPageListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_custom_pages_list" "example_custom_pages_list" {
  account_id = "account_id"
  zone_id = "zone_id"
}
```

## Responses

### 200

List custom pages response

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
      "created_on": "2014-01-01T05:20:00.12345Z",
      "description": "Basic Challenge",
      "id": "basic_challenge",
      "modified_on": "2014-01-01T05:20:00.12345Z",
      "preview_target": "block:basic-sec-captcha",
      "required_tokens": [
        "::CAPTCHA_BOX::"
      ],
      "state": "default",
      "url": "http://www.example.com"
    }
  ]
}
```

- `errors` (`custom-pages-for-an-account-list-custom-pages.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-pages-for-an-account-list-custom-pages.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-pages-for-an-account-list-custom-pages.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-pages-for-an-account-list-custom-pages.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-pages-for-an-account-list-custom-pages.response.200.errors.source`; object, optional)
    - `pointer` (`custom-pages-for-an-account-list-custom-pages.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-pages-for-an-account-list-custom-pages.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-pages-for-an-account-list-custom-pages.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-pages-for-an-account-list-custom-pages.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-pages-for-an-account-list-custom-pages.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-pages-for-an-account-list-custom-pages.response.200.messages.source`; object, optional)
    - `pointer` (`custom-pages-for-an-account-list-custom-pages.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-pages-for-an-account-list-custom-pages.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`custom-pages-for-an-account-list-custom-pages.response.200.result_info`; object, optional)
  - `count` (`custom-pages-for-an-account-list-custom-pages.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`custom-pages-for-an-account-list-custom-pages.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`custom-pages-for-an-account-list-custom-pages.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`custom-pages-for-an-account-list-custom-pages.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`custom-pages-for-an-account-list-custom-pages.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`custom-pages-for-an-account-list-custom-pages.response.200.result`; array of object, optional)
  - `created_on` (`custom-pages-for-an-account-list-custom-pages.response.200.result.created_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`custom-pages-for-an-account-list-custom-pages.response.200.result.description`; string, optional)
    - example: `"Basic Challenge"`
  - `id` (`custom-pages-for-an-account-list-custom-pages.response.200.result.id`; string, optional)
    - example: `"basic_challenge"`
  - `modified_on` (`custom-pages-for-an-account-list-custom-pages.response.200.result.modified_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `preview_target` (`custom-pages-for-an-account-list-custom-pages.response.200.result.preview_target`; string, optional)
    - example: `"block:basic-sec-captcha"`
  - `required_tokens` (`custom-pages-for-an-account-list-custom-pages.response.200.result.required_tokens`; array of string, optional)
    - example: `["::CAPTCHA_BOX::"]`
  - `state` (`custom-pages-for-an-account-list-custom-pages.response.200.result.state`; string, optional) — The custom page state.
    - one of `"default"`, `"customized"` · example: `"default"`
  - `url` (`custom-pages-for-an-account-list-custom-pages.response.200.result.url`; string, optional) — The URL associated with the custom page.
    - format: `uri` · default: `""` · example: `"http://www.example.com"`

### 4XX

List custom pages response failure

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

- `errors` (`custom-pages-for-an-account-list-custom-pages.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-pages-for-an-account-list-custom-pages.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-pages-for-an-account-list-custom-pages.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-pages-for-an-account-list-custom-pages.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/custom-pages/account-custom-pages/methods/list/index.md
