---
title: "List Bookmark applications"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Bookmark applications

> **Deprecated.**

Path: API Reference › Zero Trust › Access › Bookmarks

`GET /accounts/{account_id}/access/bookmarks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/bookmarks`

Lists Bookmark applications.

Accepted token permissions (at least one required): `Access: Apps Write`, `Access: Apps Revoke`, `Access: Apps Read`, `Access: Apps and Policies Revoke`, `Zero Trust Read`, `Zero Trust Write`, `Access: Apps and Policies Write`, `Access: Apps and Policies Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/bookmarks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const bookmark of client.zeroTrust.access.bookmarks.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(bookmark.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.bookmarks.list(
    account_id="699d98642c564d2e855e9661899b7252",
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
  page, err := client.ZeroTrust.Access.Bookmarks.List(context.TODO(), zero_trust.AccessBookmarkListParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List Bookmark applications response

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
      "app_launcher_visible": true,
      "created_at": "2014-01-01T05:20:00.12345Z",
      "domain": "example.com",
      "id": "string",
      "logo_url": "https://www.cloudflare.com/img/logo-web-badges/cf-logo-on-white-bg.svg",
      "name": "My Website",
      "updated_at": "2014-01-01T05:20:00.12345Z"
    }
  ]
}
```

- `errors` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.errors.message`; string, required)
  - `documentation_url` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.errors.source`; object, optional)
    - `pointer` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.messages.message`; string, required)
  - `documentation_url` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.messages.source`; object, optional)
    - `pointer` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.messages.source.pointer`; string, optional)
- `success` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.result_info`; object, optional)
  - `count` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.result`; array of object, optional)
  - `app_launcher_visible` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.result.app_launcher_visible`; boolean, optional) — Displays the application in the App Launcher.
    - example: `true`
  - `created_at` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `domain` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.result.domain`; string, optional) — The domain of the Bookmark application.
    - example: `"example.com"`
  - `id` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.result.id`; string, optional) — The unique identifier for the Bookmark application.
  - `logo_url` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.result.logo_url`; string, optional) — The image URL for the logo shown in the App Launcher dashboard.
    - example: `"https://www.cloudflare.com/img/logo-web-badges/cf-logo-on-white-bg.svg"`
  - `name` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.result.name`; string, optional) — The name of the Bookmark application.
    - example: `"My Website"`
  - `updated_at` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

List Bookmark applications response failure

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

- `errors` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-bookmark-applications-(-deprecated)-list-bookmark-applications.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/bookmarks/methods/list/index.md
