---
title: "List detected cookies"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List detected cookies

Path: API Reference › Client Side Security › Cookies

`GET /zones/{zone_id}/page_shield/cookies`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/page_shield/cookies`

Lists cookies detected on the zone.

Accepted token permissions (at least one required): `Page Shield`, `Domain Page Shield Read`, `Domain Page Shield`, `Page Shield Read`, `Zone Settings Write`, `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`page-shield-list-cookies.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `hosts` (`page-shield-list-cookies.query.hosts`; string, optional) — Includes cookies that match one or more URL-encoded hostnames separated by commas. Wildcards are supported at the start and end of each hostname to support starts with, ends with and contains. If no wildcards are used, results will be filtered by exact match
  - example: `"blog.cloudflare.com,www.example*,*cloudflare.com"`
- `page` (`page-shield-list-cookies.query.page`; string, optional) — The current page number of the paginated results. We additionally support a special value "all". When "all" is used, the API will return all the cookies with the applied filters in a single page. This feature is best-effort and it may only work for zones with a low number of cookies
  - example: `2`
- `per_page` (`page-shield-list-cookies.query.per_page`; number, optional) — The number of results per page.
  - maximum: `100` · minimum: `1` · example: `100`
- `order_by` (`page-shield-list-cookies.query.order_by`; string, optional) — The field used to sort returned cookies.
  - one of `"first_seen_at"`, `"last_seen_at"` · example: `"first_seen_at"`
- `direction` (`page-shield-list-cookies.query.direction`; string, optional) — The direction used to sort returned cookies.'
  - one of `"asc"`, `"desc"` · example: `"asc"`
- `page_url` (`page-shield-list-cookies.query.page_url`; string, optional) — Includes connections that match one or more page URLs (separated by commas) where they were last seen Wildcards are supported at the start and end of each page URL to support starts with, ends with and contains. If no wildcards are used, results will be filtered by exact match
  - example: `"example.com/page,*/checkout,example.com/*,*checkout*"`
- `export` (`page-shield-list-cookies.query.export`; string, optional) — Export the list of cookies as a file, limited to 50000 entries.
  - one of `"csv"` · example: `"csv"`
- `name` (`page-shield-list-cookies.query.name`; string, optional) — Filters the returned cookies that match the specified name. Wildcards are supported at the start and end to support starts with, ends with and contains. e.g. session*
  - maxLength: `1024` · example: `"session_id"`
- `secure` (`page-shield-list-cookies.query.secure`; boolean, optional) — Filters the returned cookies that are set with Secure
  - example: `true`
- `http_only` (`page-shield-list-cookies.query.http_only`; boolean, optional) — Filters the returned cookies that are set with HttpOnly
  - example: `true`
- `same_site` (`page-shield-list-cookies.query.same_site`; string, optional) — Filters the returned cookies that match the specified same_site attribute
  - one of `"lax"`, `"strict"`, `"none"` · example: `"strict"`
- `type` (`page-shield-list-cookies.query.type`; string, optional) — Filters the returned cookies that match the specified type attribute
  - one of `"first_party"`, `"unknown"` · example: `"first_party"`
- `path` (`page-shield-list-cookies.query.path`; string, optional) — Filters the returned cookies that match the specified path attribute
  - maxLength: `1024` · example: `"/"`
- `domain` (`page-shield-list-cookies.query.domain`; string, optional) — Filters the returned cookies that match the specified domain attribute
  - maxLength: `1024` · example: `"example.com"`

## Code samples

### cf CLI

```cf
cf client-side-security cookies list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/page_shield/cookies \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const cookieListResponse of client.pageShield.cookies.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(cookieListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.page_shield.cookies.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/page_shield"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.PageShield.Cookies.List(context.TODO(), page_shield.CookieListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_page_shield_cookies_list" "example_page_shield_cookies_list" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  direction = "asc"
  domain = "example.com"
  export = "csv"
  hosts = "blog.cloudflare.com,www.example*,*cloudflare.com"
  http_only = true
  name = "session_id"
  order_by = "first_seen_at"
  page = "2"
  page_url = "example.com/page,*/checkout,example.com/*,*checkout*"
  path = "/"
  per_page = 100
  same_site = "strict"
  secure = true
  type = "first_party"
}
```

## Responses

### 200

List Client-Side Security cookies response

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
      "domain_attribute": "cloudflare.com",
      "expires_attribute": "2021-10-02T09:57:54Z",
      "first_seen_at": "2021-08-18T10:51:08Z",
      "host": "blog.cloudflare.com",
      "http_only_attribute": true,
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "last_seen_at": "2021-09-02T09:57:54Z",
      "max_age_attribute": 3600,
      "name": "session_id",
      "page_urls": [
        "blog.cloudflare.com/page1",
        "blog.cloudflare.com/page2"
      ],
      "path_attribute": "/",
      "same_site_attribute": "strict",
      "secure_attribute": true,
      "type": "first_party"
    }
  ]
}
```

- `success` (`page-shield-list-cookies.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`page-shield-list-cookies.response.200.result_info`; object, required)
  - `count` (`page-shield-list-cookies.response.200.result_info.count`; number, required) — Total number of results for the requested service
    - example: `1`
  - `page` (`page-shield-list-cookies.response.200.result_info.page`; number, required) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`page-shield-list-cookies.response.200.result_info.per_page`; number, required) — Number of results per page of results
    - example: `20`
  - `total_count` (`page-shield-list-cookies.response.200.result_info.total_count`; number, required) — Total results available without any search parameters
    - example: `2000`
  - `total_pages` (`page-shield-list-cookies.response.200.result_info.total_pages`; number, required) — Total number of pages
    - example: `100`
- `result` (`page-shield-list-cookies.response.200.result`; array of object, required)
  - `first_seen_at` (`page-shield-list-cookies.response.200.result.first_seen_at`; string, required)
    - format: `date-time` · example: `"2021-08-18T10:51:08Z"`
  - `host` (`page-shield-list-cookies.response.200.result.host`; string, required)
    - example: `"blog.cloudflare.com"`
  - `id` (`page-shield-list-cookies.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `last_seen_at` (`page-shield-list-cookies.response.200.result.last_seen_at`; string, required)
    - format: `date-time` · example: `"2021-09-02T09:57:54Z"`
  - `name` (`page-shield-list-cookies.response.200.result.name`; string, required)
    - example: `"session_id"`
  - `type` (`page-shield-list-cookies.response.200.result.type`; string, required)
    - one of `"first_party"`, `"unknown"` · example: `"first_party"`
  - `domain_attribute` (`page-shield-list-cookies.response.200.result.domain_attribute`; string, optional)
    - example: `"cloudflare.com"`
  - `expires_attribute` (`page-shield-list-cookies.response.200.result.expires_attribute`; string, optional)
    - format: `date-time` · example: `"2021-10-02T09:57:54Z"`
  - `http_only_attribute` (`page-shield-list-cookies.response.200.result.http_only_attribute`; boolean, optional)
    - example: `true`
  - `max_age_attribute` (`page-shield-list-cookies.response.200.result.max_age_attribute`; integer, optional)
    - example: `3600`
  - `page_urls` (`page-shield-list-cookies.response.200.result.page_urls`; array of string, optional)
    - example: `["blog.cloudflare.com/page1","blog.cloudflare.com/page2"]`
  - `path_attribute` (`page-shield-list-cookies.response.200.result.path_attribute`; string, optional)
    - example: `"/"`
  - `same_site_attribute` (`page-shield-list-cookies.response.200.result.same_site_attribute`; string, optional)
    - one of `"lax"`, `"strict"`, `"none"` · example: `"strict"`
  - `secure_attribute` (`page-shield-list-cookies.response.200.result.secure_attribute`; boolean, optional)
    - example: `true`
- `errors` (`page-shield-list-cookies.response.200.errors`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-list-cookies.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-list-cookies.response.200.errors.message`; string, required)
- `messages` (`page-shield-list-cookies.response.200.messages`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-list-cookies.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-list-cookies.response.200.messages.message`; string, required)

### 4XX

List Client-Side Security cookies response failure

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

- `errors` (`page-shield-list-cookies.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`page-shield-list-cookies.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `messages` (`page-shield-list-cookies.response.4XX.messages`; array of object, optional)
  - example: `[]`
- `result` (`page-shield-list-cookies.response.4XX.result`; object, optional, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/client-side-security/cookies/methods/list/index.md
