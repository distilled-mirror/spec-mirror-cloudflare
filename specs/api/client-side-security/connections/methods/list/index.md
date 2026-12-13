---
title: "List detected connections"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List detected connections

Path: API Reference › Client Side Security › Connections

`GET /zones/{zone_id}/page_shield/connections`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/page_shield/connections`

Lists outbound connections made by webpages in the zone.

Accepted token permissions (at least one required): `Page Shield`, `Domain Page Shield Read`, `Domain Page Shield`, `Page Shield Read`, `Zone Settings Write`, `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`page-shield-list-connections.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `exclude_urls` (`page-shield-list-connections.query.exclude_urls`; string, optional) — Excludes connections whose URL contains one of the URL-encoded URLs separated by commas.
  - example: `"blog.cloudflare.com,www.example"`
- `urls` (`page-shield-list-connections.query.urls`; string, optional) — Includes connections whose URL contain one or more URL-encoded URLs separated by commas.
  - example: `"blog.cloudflare.com,www.example"`
- `hosts` (`page-shield-list-connections.query.hosts`; string, optional) — Includes connections that match one or more URL-encoded hostnames separated by commas. Wildcards are supported at the start and end of each hostname to support starts with, ends with and contains. If no wildcards are used, results will be filtered by exact match
  - example: `"blog.cloudflare.com,www.example*,*cloudflare.com"`
- `page` (`page-shield-list-connections.query.page`; string, optional) — The current page number of the paginated results. We additionally support a special value "all". When "all" is used, the API will return all the connections with the applied filters in a single page. This feature is best-effort and it may only work for zones with a low number of connections
  - example: `2`
- `per_page` (`page-shield-list-connections.query.per_page`; number, optional) — The number of results per page.
  - maximum: `100` · minimum: `1` · example: `100`
- `order_by` (`page-shield-list-connections.query.order_by`; string, optional) — The field used to sort returned connections.
  - one of `"first_seen_at"`, `"last_seen_at"` · example: `"first_seen_at"`
- `direction` (`page-shield-list-connections.query.direction`; string, optional) — The direction used to sort returned connections.
  - one of `"asc"`, `"desc"` · example: `"asc"`
- `prioritize_malicious` (`page-shield-list-connections.query.prioritize_malicious`; boolean, optional) — When true, malicious connections appear first in the returned connections.
  - example: `true`
- `exclude_cdn_cgi` (`page-shield-list-connections.query.exclude_cdn_cgi`; boolean, optional) — When true, excludes connections seen in a `/cdn-cgi` path from the returned connections. The default value is true.
  - example: `true`
- `status` (`page-shield-list-connections.query.status`; string, optional) — Filters the returned connections using a comma-separated list of connection statuses. Accepted values: `active`, `infrequent`, and `inactive`. The default value is `active`.
  - example: `"active,inactive"`
- `page_url` (`page-shield-list-connections.query.page_url`; string, optional) — Includes connections that match one or more page URLs (separated by commas) where they were last seen Wildcards are supported at the start and end of each page URL to support starts with, ends with and contains. If no wildcards are used, results will be filtered by exact match
  - example: `"example.com/page,*/checkout,example.com/*,*checkout*"`
- `export` (`page-shield-list-connections.query.export`; string, optional) — Export the list of connections as a file, limited to 50000 entries.
  - one of `"csv"` · example: `"csv"`

## Code samples

### cf CLI

```cf
cf client-side-security connections list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/page_shield/connections \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const connectionListResponse of client.pageShield.connections.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(connectionListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.page_shield.connections.list(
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
  page, err := client.PageShield.Connections.List(context.TODO(), page_shield.ConnectionListParams{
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
data "cloudflare_page_shield_connections_list" "example_page_shield_connections_list" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  direction = "asc"
  exclude_cdn_cgi = true
  exclude_urls = "blog.cloudflare.com,www.example"
  export = "csv"
  hosts = "blog.cloudflare.com,www.example*,*cloudflare.com"
  order_by = "first_seen_at"
  page = "2"
  page_url = "example.com/page,*/checkout,example.com/*,*checkout*"
  per_page = 100
  prioritize_malicious = true
  status = "active,inactive"
  urls = "blog.cloudflare.com,www.example"
}
```

## Responses

### 200

List Client-Side Security connections response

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
      "added_at": "2021-08-18T10:51:10.09615Z",
      "domain_reported_malicious": false,
      "first_page_url": "blog.cloudflare.com/page",
      "first_seen_at": "2021-08-18T10:51:08Z",
      "host": "blog.cloudflare.com",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "last_seen_at": "2021-09-02T09:57:54Z",
      "malicious_domain_categories": [
        "Malware"
      ],
      "malicious_url_categories": [
        "Malware"
      ],
      "page_urls": [
        "blog.cloudflare.com/page1",
        "blog.cloudflare.com/page2"
      ],
      "url": "https://cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/4.6.0/js/bootstrap.min.js",
      "url_contains_cdn_cgi_path": false,
      "url_reported_malicious": false
    }
  ]
}
```

- `success` (`page-shield-list-connections.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`page-shield-list-connections.response.200.result_info`; object, required)
  - `count` (`page-shield-list-connections.response.200.result_info.count`; number, required) — Total number of results for the requested service
    - example: `1`
  - `page` (`page-shield-list-connections.response.200.result_info.page`; number, required) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`page-shield-list-connections.response.200.result_info.per_page`; number, required) — Number of results per page of results
    - example: `20`
  - `total_count` (`page-shield-list-connections.response.200.result_info.total_count`; number, required) — Total results available without any search parameters
    - example: `2000`
  - `total_pages` (`page-shield-list-connections.response.200.result_info.total_pages`; number, required) — Total number of pages
    - example: `100`
- `errors` (`page-shield-list-connections.response.200.errors`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-list-connections.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-list-connections.response.200.errors.message`; string, required)
- `messages` (`page-shield-list-connections.response.200.messages`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-list-connections.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-list-connections.response.200.messages.message`; string, required)
- `result` (`page-shield-list-connections.response.200.result`; array of object, optional)
  - `added_at` (`page-shield-list-connections.response.200.result.added_at`; string, required)
    - format: `date-time` · example: `"2021-08-18T10:51:10.09615Z"`
  - `first_seen_at` (`page-shield-list-connections.response.200.result.first_seen_at`; string, required)
    - format: `date-time` · example: `"2021-08-18T10:51:08Z"`
  - `host` (`page-shield-list-connections.response.200.result.host`; string, required)
    - example: `"blog.cloudflare.com"`
  - `id` (`page-shield-list-connections.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `last_seen_at` (`page-shield-list-connections.response.200.result.last_seen_at`; string, required)
    - format: `date-time` · example: `"2021-09-02T09:57:54Z"`
  - `url` (`page-shield-list-connections.response.200.result.url`; string, required)
    - example: `"https://cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/4.6.0/js/bootstrap.min.js"`
  - `url_contains_cdn_cgi_path` (`page-shield-list-connections.response.200.result.url_contains_cdn_cgi_path`; boolean, required)
    - example: `false`
  - `domain_reported_malicious` (`page-shield-list-connections.response.200.result.domain_reported_malicious`; boolean, optional)
    - example: `false`
  - `first_page_url` (`page-shield-list-connections.response.200.result.first_page_url`; string, optional)
    - example: `"blog.cloudflare.com/page"`
  - `malicious_domain_categories` (`page-shield-list-connections.response.200.result.malicious_domain_categories`; array of string, optional)
    - example: `["Malware"]`
  - `malicious_url_categories` (`page-shield-list-connections.response.200.result.malicious_url_categories`; array of string, optional)
    - example: `["Malware"]`
  - `page_urls` (`page-shield-list-connections.response.200.result.page_urls`; array of string, optional)
    - example: `["blog.cloudflare.com/page1","blog.cloudflare.com/page2"]`
  - `url_reported_malicious` (`page-shield-list-connections.response.200.result.url_reported_malicious`; boolean, optional)
    - example: `false`

### 4XX

List Client-Side Security connections response failure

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

- `errors` (`page-shield-list-connections.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`page-shield-list-connections.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `messages` (`page-shield-list-connections.response.4XX.messages`; array of object, optional)
  - example: `[]`
- `result` (`page-shield-list-connections.response.4XX.result`; object, optional, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/client-side-security/connections/methods/list/index.md
