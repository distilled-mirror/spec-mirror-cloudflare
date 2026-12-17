---
title: "List Web Analytics sites"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Web Analytics sites

Path: API Reference › RUM › Site Info

`GET /accounts/{account_id}/rum/site_info/list`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rum/site_info/list`

Lists all Web Analytics sites of an account.

Accepted token permissions (at least one required): `Account Settings Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`web-analytics-list-sites.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `per_page` (`web-analytics-list-sites.query.per_page`; number, optional) — Number of items to return per page of results. Missing, invalid, or zero values fall back to the default of 10.
  - default: `10` · example: `10`
- `page` (`web-analytics-list-sites.query.page`; number, optional) — Current page within the paginated list of results. Missing, invalid, or zero values fall back to the default of 1.
  - default: `1` · example: `1`
- `order_by` (`web-analytics-list-sites.query.order_by`; string, optional) — The property used to sort the list of results.
  - one of `"host"`, `"created"` · example: `"host"`

## Code samples

### cf CLI

```cf
cf rum site-info list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rum/site_info/list \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const site of client.rum.siteInfo.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(site.auto_install);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.rum.site_info.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.auto_install)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/rum"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.RUM.SiteInfo.List(context.TODO(), rum.SiteInfoListParams{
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
data "cloudflare_web_analytics_site" "example_web_analytics_site" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  site_id = "023e105f4ecef8ad9ca31a8372d0c353"
}

data "cloudflare_web_analytics_sites" "example_web_analytics_sites" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  order_by = "host"
}
```

## Responses

### 200

List of Web Analytics sites.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "auto_install": true,
      "created": "2014-01-01T05:20:00.12345Z",
      "rules": [
        {
          "created": "2014-01-01T05:20:00.12345Z",
          "host": "example.com",
          "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
          "inclusive": true,
          "is_paused": false,
          "paths": [
            "*"
          ],
          "priority": 1000
        }
      ],
      "ruleset": {
        "enabled": true,
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "zone_name": "example.com",
        "zone_tag": "023e105f4ecef8ad9ca31a8372d0c353"
      },
      "site_tag": "023e105f4ecef8ad9ca31a8372d0c353",
      "site_token": "023e105f4ecef8ad9ca31a8372d0c353",
      "snippet": "<!-- Cloudflare Web Analytics --><script type='module' src='https://static.cloudflareinsights.com/beacon.min.js' data-cf-beacon='{\"token\": \"bc40a2d1b5834453aba85c1b9a3054da\"}'></script><!-- End Cloudflare Web Analytics -->"
    }
  ],
  "result_info": {
    "count": 10,
    "page": 1,
    "per_page": 10,
    "total_count": 25,
    "total_pages": 3
  }
}
```

- `errors` (`web-analytics-list-sites.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-list-sites.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-list-sites.response.200.errors.message`; string, required)
- `messages` (`web-analytics-list-sites.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-list-sites.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-list-sites.response.200.messages.message`; string, required)
- `success` (`web-analytics-list-sites.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`web-analytics-list-sites.response.200.result`; array of object, optional)
  - `auto_install` (`web-analytics-list-sites.response.200.result.auto_install`; boolean, optional) — If enabled, the JavaScript snippet is automatically injected for orange-clouded sites.
    - example: `true`
  - `created` (`web-analytics-list-sites.response.200.result.created`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `rules` (`web-analytics-list-sites.response.200.result.rules`; array of object, optional) — A list of rules.
    - `created` (`web-analytics-list-sites.response.200.result.rules.created`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `host` (`web-analytics-list-sites.response.200.result.rules.host`; string, optional) — The hostname the rule will be applied to.
      - example: `"example.com"`
    - `id` (`web-analytics-list-sites.response.200.result.rules.id`; string, optional) — The Web Analytics rule identifier.
      - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `inclusive` (`web-analytics-list-sites.response.200.result.rules.inclusive`; boolean, optional) — Whether the rule includes or excludes traffic from being measured.
      - example: `true`
    - `is_paused` (`web-analytics-list-sites.response.200.result.rules.is_paused`; boolean, optional) — Whether the rule is paused or not.
      - example: `false`
    - `paths` (`web-analytics-list-sites.response.200.result.rules.paths`; array of string, optional) — The paths the rule will be applied to.
      - example: `["*"]`
    - `priority` (`web-analytics-list-sites.response.200.result.rules.priority`; number, optional)
      - example: `1000`
  - `ruleset` (`web-analytics-list-sites.response.200.result.ruleset`; object, optional)
    - `enabled` (`web-analytics-list-sites.response.200.result.ruleset.enabled`; boolean, optional) — Whether the ruleset is enabled.
      - example: `true`
    - `id` (`web-analytics-list-sites.response.200.result.ruleset.id`; string, optional) — The Web Analytics ruleset identifier.
      - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `zone_name` (`web-analytics-list-sites.response.200.result.ruleset.zone_name`; string, optional)
      - example: `"example.com"`
    - `zone_tag` (`web-analytics-list-sites.response.200.result.ruleset.zone_tag`; string, optional) — The zone identifier.
      - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `site_tag` (`web-analytics-list-sites.response.200.result.site_tag`; string, optional) — The Web Analytics site identifier.
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `site_token` (`web-analytics-list-sites.response.200.result.site_token`; string, optional) — The Web Analytics site token.
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `snippet` (`web-analytics-list-sites.response.200.result.snippet`; string, optional) — Encoded JavaScript snippet.
    - example: `"<!-- Cloudflare Web Analytics --><script type='module' src='https://static.cloudflareinsights.com/beacon.min.js' data-cf-beacon='{\"token\": \"bc40a2d1b5834453aba85c1b9a3054da\"}'></script><!-- End Cloudflare Web Analytics -->"`
- `result_info` (`web-analytics-list-sites.response.200.result_info`; object, optional)
  - `count` (`web-analytics-list-sites.response.200.result_info.count`; integer, optional) — The total number of items on the current page.
    - example: `10`
  - `page` (`web-analytics-list-sites.response.200.result_info.page`; integer, optional) — Current page within the paginated list of results.
    - example: `1`
  - `per_page` (`web-analytics-list-sites.response.200.result_info.per_page`; integer, optional) — The maximum number of items to return per page of results.
    - example: `10`
  - `total_count` (`web-analytics-list-sites.response.200.result_info.total_count`; integer, optional) — The total number of items.
    - example: `25`
  - `total_pages` (`web-analytics-list-sites.response.200.result_info.total_pages`; integer, optional, nullable) — The total number of pages.
    - example: `3`

### 4XX

Failure response.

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

- `errors` (`web-analytics-list-sites.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web-analytics-list-sites.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web-analytics-list-sites.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web-analytics-list-sites.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rum/site-info/methods/list/index.md
