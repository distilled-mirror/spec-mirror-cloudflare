---
title: "List Internal DNS Views"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Internal DNS Views

Path: API Reference › DNS › Views

`GET /accounts/{account_id}/dns_settings/views`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dns_settings/views`

List DNS Internal Views for an Account

Accepted token permissions (at least one required): `DNS View Write`, `DNS View Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`dns-views-for-an-account-list-internal-dns-views.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `name` (`dns-views-for-an-account-list-internal-dns-views.query.name`; string, optional) — Exact value of the DNS view name. This is a convenience alias for `name.exact`.
  - example: `"my view"`
- `name.exact` (`dns-views-for-an-account-list-internal-dns-views.query.name.exact`; string, optional) — Exact value of the DNS view name.
  - example: `"my view"`
- `name.contains` (`dns-views-for-an-account-list-internal-dns-views.query.name.contains`; string, optional) — Substring of the DNS view name.
  - example: `"view"`
- `name.startswith` (`dns-views-for-an-account-list-internal-dns-views.query.name.startswith`; string, optional) — Prefix of the DNS view name.
  - example: `"my"`
- `name.endswith` (`dns-views-for-an-account-list-internal-dns-views.query.name.endswith`; string, optional) — Suffix of the DNS view name.
  - example: `"ew"`
- `zone_id` (`dns-views-for-an-account-list-internal-dns-views.query.zone_id`; string, optional) — A zone ID that exists in the zones list for the view.
  - example: `"ae29bea30e2e427ba9cd8d78b628177b"`
- `zone_name` (`dns-views-for-an-account-list-internal-dns-views.query.zone_name`; string, optional) — A zone name that exists in the zones list for the view.
  - example: `"www.example.com"`
- `match` (`dns-views-for-an-account-list-internal-dns-views.query.match`; string, optional) — Whether to match all search requirements or at least one (any). If set to `all`, acts like a logical AND between filters. If set to `any`, acts like a logical OR instead.
  - one of `"any"`, `"all"` · default: `"all"` · example: `"any"`
- `page` (`dns-views-for-an-account-list-internal-dns-views.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`dns-views-for-an-account-list-internal-dns-views.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `5000000` · minimum: `1` · default: `100` · example: `5`
- `order` (`dns-views-for-an-account-list-internal-dns-views.query.order`; string, optional) — Field to order DNS views by.
  - one of `"name"`, `"created_on"`, `"modified_on"` · default: `"name"`
- `direction` (`dns-views-for-an-account-list-internal-dns-views.query.direction`; string, optional) — Direction to order DNS views in.
  - one of `"asc"`, `"desc"` · default: `"asc"`

## Code samples

### cf CLI

```cf
cf dns views list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dns_settings/views \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const viewListResponse of client.dns.settings.account.views.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(viewListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.dns.settings.account.views.list(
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
  "github.com/cloudflare/cloudflare-go/dns"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.DNS.Settings.Account.Views.List(context.TODO(), dns.SettingAccountViewListParams{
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
data "cloudflare_account_dns_settings_internal_view" "example_account_dns_settings_internal_view" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  view_id = "023e105f4ecef8ad9ca31a8372d0c353"
}

data "cloudflare_account_dns_settings_internal_views" "example_account_dns_settings_internal_views" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = {
    contains = "view"
    endswith = "ew"
    exact = "my view"
    startswith = "my"
  }
  order = "name"
  zone_id = "ae29bea30e2e427ba9cd8d78b628177b"
  zone_name = "www.example.com"
}
```

## Responses

### 200

List Internal DNS Views response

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
      "created_time": "2014-01-01T05:20:00.12345Z",
      "modified_time": "2014-01-01T05:20:00.12345Z",
      "name": "my view",
      "zones": [
        "372e67954025e0ba6aaa6d586b9e0b59"
      ],
      "id": "023e105f4ecef8ad9ca31a8372d0c353"
    }
  ]
}
```

- `errors` (`dns-views-for-an-account-list-internal-dns-views.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-views-for-an-account-list-internal-dns-views.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-views-for-an-account-list-internal-dns-views.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-views-for-an-account-list-internal-dns-views.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-views-for-an-account-list-internal-dns-views.response.200.errors.source`; object, optional)
    - `pointer` (`dns-views-for-an-account-list-internal-dns-views.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-views-for-an-account-list-internal-dns-views.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-views-for-an-account-list-internal-dns-views.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-views-for-an-account-list-internal-dns-views.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-views-for-an-account-list-internal-dns-views.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-views-for-an-account-list-internal-dns-views.response.200.messages.source`; object, optional)
    - `pointer` (`dns-views-for-an-account-list-internal-dns-views.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-views-for-an-account-list-internal-dns-views.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`dns-views-for-an-account-list-internal-dns-views.response.200.result_info`; object, optional)
  - `count` (`dns-views-for-an-account-list-internal-dns-views.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`dns-views-for-an-account-list-internal-dns-views.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`dns-views-for-an-account-list-internal-dns-views.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`dns-views-for-an-account-list-internal-dns-views.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`dns-views-for-an-account-list-internal-dns-views.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`dns-views-for-an-account-list-internal-dns-views.response.200.result`; array of object, optional)
  - `created_time` (`dns-views-for-an-account-list-internal-dns-views.response.200.result.created_time`; string, required) — When the view was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_time` (`dns-views-for-an-account-list-internal-dns-views.response.200.result.modified_time`; string, required) — When the view was last modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`dns-views-for-an-account-list-internal-dns-views.response.200.result.name`; string, required) — The name of the view.
    - maxLength: `255` · minLength: `1` · example: `"my view"`
  - `zones` (`dns-views-for-an-account-list-internal-dns-views.response.200.result.zones`; array of string, required) — The list of zones linked to this view.
    - maxLength: `32` · minLength: `32`
  - `id` (`dns-views-for-an-account-list-internal-dns-views.response.200.result.id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

List Internal DNS Views response failure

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": null
}
```

- `errors` (`dns-views-for-an-account-list-internal-dns-views.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-views-for-an-account-list-internal-dns-views.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`dns-views-for-an-account-list-internal-dns-views.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`dns-views-for-an-account-list-internal-dns-views.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`dns-views-for-an-account-list-internal-dns-views.response.4XX.result_info`; object, optional)
  - `count` (`dns-views-for-an-account-list-internal-dns-views.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`dns-views-for-an-account-list-internal-dns-views.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`dns-views-for-an-account-list-internal-dns-views.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`dns-views-for-an-account-list-internal-dns-views.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`dns-views-for-an-account-list-internal-dns-views.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/dns/views/methods/list/index.md
