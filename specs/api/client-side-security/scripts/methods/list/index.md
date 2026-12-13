---
title: "List detected scripts"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List detected scripts

Path: API Reference › Client Side Security › Scripts

`GET /zones/{zone_id}/page_shield/scripts`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/page_shield/scripts`

Lists scripts detected on webpages in the zone, with filtering and pagination.

Accepted token permissions (at least one required): `Page Shield`, `Domain Page Shield Read`, `Domain Page Shield`, `Page Shield Read`, `Zone Settings Write`, `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`page-shield-list-scripts.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `exclude_urls` (`page-shield-list-scripts.query.exclude_urls`; string, optional) — Excludes scripts whose URL contains one of the URL-encoded URLs separated by commas.
  - example: `"blog.cloudflare.com,www.example"`
- `urls` (`page-shield-list-scripts.query.urls`; string, optional) — Includes scripts whose URL contain one or more URL-encoded URLs separated by commas.
  - example: `"blog.cloudflare.com,www.example"`
- `hosts` (`page-shield-list-scripts.query.hosts`; string, optional) — Includes scripts that match one or more URL-encoded hostnames separated by commas. Wildcards are supported at the start and end of each hostname to support starts with, ends with and contains. If no wildcards are used, results will be filtered by exact match
  - example: `"blog.cloudflare.com,www.example*,*cloudflare.com"`
- `page` (`page-shield-list-scripts.query.page`; string, optional) — The current page number of the paginated results. We additionally support a special value "all". When "all" is used, the API will return all the scripts with the applied filters in a single page. This feature is best-effort and it may only work for zones with a low number of scripts
  - example: `2`
- `per_page` (`page-shield-list-scripts.query.per_page`; number, optional) — The number of results per page.
  - maximum: `100` · minimum: `1` · example: `100`
- `order_by` (`page-shield-list-scripts.query.order_by`; string, optional) — The field used to sort returned scripts.
  - one of `"first_seen_at"`, `"last_seen_at"` · example: `"first_seen_at"`
- `direction` (`page-shield-list-scripts.query.direction`; string, optional) — The direction used to sort returned scripts.
  - one of `"asc"`, `"desc"` · example: `"asc"`
- `prioritize_malicious` (`page-shield-list-scripts.query.prioritize_malicious`; boolean, optional) — When true, malicious scripts appear first in the returned scripts.
  - example: `true`
- `exclude_cdn_cgi` (`page-shield-list-scripts.query.exclude_cdn_cgi`; boolean, optional) — When true, excludes scripts seen in a `/cdn-cgi` path from the returned scripts. The default value is true.
  - default: `true` · example: `true`
- `exclude_duplicates` (`page-shield-list-scripts.query.exclude_duplicates`; boolean, optional) — When true, excludes duplicate scripts. We consider a script duplicate of another if their javascript content matches and they share the same url host and zone hostname. In such case, we return the most recent script for the URL host and zone hostname combination.
  - default: `true` · example: `true`
- `status` (`page-shield-list-scripts.query.status`; string, optional) — Filters the returned scripts using a comma-separated list of scripts statuses. Accepted values: `active`, `infrequent`, and `inactive`. The default value is `active`.
  - example: `"active,inactive"`
- `page_url` (`page-shield-list-scripts.query.page_url`; string, optional) — Includes scripts that match one or more page URLs (separated by commas) where they were last seen Wildcards are supported at the start and end of each page URL to support starts with, ends with and contains. If no wildcards are used, results will be filtered by exact match
  - example: `"example.com/page,*/checkout,example.com/*,*checkout*"`
- `export` (`page-shield-list-scripts.query.export`; string, optional) — Export the list of scripts as a file, limited to 50000 entries.
  - one of `"csv"` · example: `"csv"`

## Code samples

### cf CLI

```cf
cf client-side-security scripts list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/page_shield/scripts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const scriptListResponse of client.pageShield.scripts.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(scriptListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.page_shield.scripts.list(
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
  page, err := client.PageShield.Scripts.List(context.TODO(), page_shield.ScriptListParams{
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
data "cloudflare_page_shield_scripts_list" "example_page_shield_scripts_list" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  direction = "asc"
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

List Client-Side Security scripts response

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
      "cryptomining_score": 1,
      "dataflow_score": 1,
      "domain_reported_malicious": false,
      "fetched_at": "string",
      "first_page_url": "blog.cloudflare.com/page",
      "first_seen_at": "2021-08-18T10:51:08Z",
      "hash": "stringstringstringstringstringstringstringstringstringstringstri",
      "host": "blog.cloudflare.com",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "js_integrity_score": 1,
      "last_seen_at": "2021-09-02T09:57:54Z",
      "magecart_score": 1,
      "malicious_domain_categories": [
        "Malware"
      ],
      "malicious_url_categories": [
        "Malware"
      ],
      "malware_score": 1,
      "obfuscation_score": 1,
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

- `success` (`page-shield-list-scripts.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`page-shield-list-scripts.response.200.result_info`; object, required)
  - `count` (`page-shield-list-scripts.response.200.result_info.count`; number, required) — Total number of results for the requested service
    - example: `1`
  - `page` (`page-shield-list-scripts.response.200.result_info.page`; number, required) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`page-shield-list-scripts.response.200.result_info.per_page`; number, required) — Number of results per page of results
    - example: `20`
  - `total_count` (`page-shield-list-scripts.response.200.result_info.total_count`; number, required) — Total results available without any search parameters
    - example: `2000`
  - `total_pages` (`page-shield-list-scripts.response.200.result_info.total_pages`; number, required) — Total number of pages
    - example: `100`
- `result` (`page-shield-list-scripts.response.200.result`; array of object, required)
  - `added_at` (`page-shield-list-scripts.response.200.result.added_at`; string, required)
    - format: `date-time` · example: `"2021-08-18T10:51:10.09615Z"`
  - `first_seen_at` (`page-shield-list-scripts.response.200.result.first_seen_at`; string, required)
    - format: `date-time` · example: `"2021-08-18T10:51:08Z"`
  - `host` (`page-shield-list-scripts.response.200.result.host`; string, required)
    - example: `"blog.cloudflare.com"`
  - `id` (`page-shield-list-scripts.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `last_seen_at` (`page-shield-list-scripts.response.200.result.last_seen_at`; string, required)
    - format: `date-time` · example: `"2021-09-02T09:57:54Z"`
  - `url` (`page-shield-list-scripts.response.200.result.url`; string, required)
    - example: `"https://cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/4.6.0/js/bootstrap.min.js"`
  - `url_contains_cdn_cgi_path` (`page-shield-list-scripts.response.200.result.url_contains_cdn_cgi_path`; boolean, required)
    - example: `false`
  - `cryptomining_score` (`page-shield-list-scripts.response.200.result.cryptomining_score`; integer, optional, nullable) — The cryptomining score of the JavaScript content.
    - maximum: `99` · minimum: `1`
  - `dataflow_score` (`page-shield-list-scripts.response.200.result.dataflow_score`; integer, optional, nullable, deprecated) — The dataflow score of the JavaScript content. This field has been deprecated in favour of js_integrity_score.
    - maximum: `99` · minimum: `1`
  - `domain_reported_malicious` (`page-shield-list-scripts.response.200.result.domain_reported_malicious`; boolean, optional)
    - example: `false`
  - `fetched_at` (`page-shield-list-scripts.response.200.result.fetched_at`; string, optional, nullable) — The timestamp of when the script was last fetched.
  - `first_page_url` (`page-shield-list-scripts.response.200.result.first_page_url`; string, optional)
    - example: `"blog.cloudflare.com/page"`
  - `hash` (`page-shield-list-scripts.response.200.result.hash`; string, optional, nullable) — The computed hash of the analyzed script.
    - maxLength: `64` · minLength: `64`
  - `js_integrity_score` (`page-shield-list-scripts.response.200.result.js_integrity_score`; integer, optional, nullable) — The integrity score of the JavaScript content.
    - maximum: `99` · minimum: `1`
  - `magecart_score` (`page-shield-list-scripts.response.200.result.magecart_score`; integer, optional, nullable) — The magecart score of the JavaScript content.
    - maximum: `99` · minimum: `1`
  - `malicious_domain_categories` (`page-shield-list-scripts.response.200.result.malicious_domain_categories`; array of string, optional)
    - example: `["Malware"]`
  - `malicious_url_categories` (`page-shield-list-scripts.response.200.result.malicious_url_categories`; array of string, optional)
    - example: `["Malware"]`
  - `malware_score` (`page-shield-list-scripts.response.200.result.malware_score`; integer, optional, nullable) — The malware score of the JavaScript content.
    - maximum: `99` · minimum: `1`
  - `obfuscation_score` (`page-shield-list-scripts.response.200.result.obfuscation_score`; integer, optional, nullable, deprecated) — The obfuscation score of the JavaScript content. This field has been deprecated in favour of js_integrity_score.
    - maximum: `99` · minimum: `1`
  - `page_urls` (`page-shield-list-scripts.response.200.result.page_urls`; array of string, optional)
    - example: `["blog.cloudflare.com/page1","blog.cloudflare.com/page2"]`
  - `url_reported_malicious` (`page-shield-list-scripts.response.200.result.url_reported_malicious`; boolean, optional)
    - example: `false`
- `errors` (`page-shield-list-scripts.response.200.errors`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-list-scripts.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-list-scripts.response.200.errors.message`; string, required)
- `messages` (`page-shield-list-scripts.response.200.messages`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-list-scripts.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-list-scripts.response.200.messages.message`; string, required)

### 4XX

List Client-Side Security scripts response failure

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

- `errors` (`page-shield-list-scripts.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`page-shield-list-scripts.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `messages` (`page-shield-list-scripts.response.4XX.messages`; array of object, optional)
  - example: `[]`
- `result` (`page-shield-list-scripts.response.4XX.result`; object, optional, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/client-side-security/scripts/methods/list/index.md
