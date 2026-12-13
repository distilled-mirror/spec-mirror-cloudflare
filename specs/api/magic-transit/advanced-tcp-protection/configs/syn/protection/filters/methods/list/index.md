---
title: "List all SYN Protection filters."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List all SYN Protection filters.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › SYN › Protection › Filters

`GET /accounts/{account_id}/magic/advanced_tcp_protection/configs/syn_protection/filters`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/syn_protection/filters`

List all SYN Protection filters for an account.

Accepted token permissions (at least one required): `DDoS Protection Write`, `DDoS Protection Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`listSynProtectionFiltersForAccount.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `mode` (`listSynProtectionFiltersForAccount.query.mode`; string, optional) — The mode of the filters to get. Optional. Valid values: 'enabled', 'disabled', 'monitoring'.
- `page` (`listSynProtectionFiltersForAccount.query.page`; integer, optional) — The page number for pagination. Defaults to 1.
  - format: `int64`
- `per_page` (`listSynProtectionFiltersForAccount.query.per_page`; integer, optional) — The number of items per page. Must be between 10 and 1000. Defaults to 25.
  - format: `int64`
- `order` (`listSynProtectionFiltersForAccount.query.order`; string, optional) — The field to order by. Defaults to 'prefix'.
- `direction` (`listSynProtectionFiltersForAccount.query.direction`; string, optional) — The direction of ordering (ASC or DESC). Defaults to 'ASC'.

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs syn protection filters list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/syn_protection/filters \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const filterListResponse of client.DDoSProtection.advancedTCPProtection.synProtection.filters.list(
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(filterListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.ddos_protection.advanced_tcp_protection.syn_protection.filters.list(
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
  "github.com/cloudflare/cloudflare-go/ddos_protection"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.DDoSProtection.AdvancedTCPProtection.SynProtection.Filters.List(context.TODO(), ddos_protection.AdvancedTCPProtectionSynProtectionFilterListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List all SYN Protection filters response.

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
      "created_on": "2019-08-24T14:15:22Z",
      "expression": "ip.dst in { 192.0.2.0/24 198.51.100.0/24 } and tcp.srcport in { 80 443 10000..65535 }",
      "id": "string",
      "mode": "string",
      "modified_on": "2019-08-24T14:15:22Z"
    }
  ]
}
```

- `errors` (`listSynProtectionFiltersForAccount.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`listSynProtectionFiltersForAccount.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`listSynProtectionFiltersForAccount.response.200.errors.message`; string, required)
  - `documentation_url` (`listSynProtectionFiltersForAccount.response.200.errors.documentation_url`; string, optional)
  - `source` (`listSynProtectionFiltersForAccount.response.200.errors.source`; object, optional)
    - `pointer` (`listSynProtectionFiltersForAccount.response.200.errors.source.pointer`; string, optional)
- `messages` (`listSynProtectionFiltersForAccount.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`listSynProtectionFiltersForAccount.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`listSynProtectionFiltersForAccount.response.200.messages.message`; string, required)
  - `documentation_url` (`listSynProtectionFiltersForAccount.response.200.messages.documentation_url`; string, optional)
  - `source` (`listSynProtectionFiltersForAccount.response.200.messages.source`; object, optional)
    - `pointer` (`listSynProtectionFiltersForAccount.response.200.messages.source.pointer`; string, optional)
- `success` (`listSynProtectionFiltersForAccount.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`listSynProtectionFiltersForAccount.response.200.result_info`; object, optional)
  - `count` (`listSynProtectionFiltersForAccount.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`listSynProtectionFiltersForAccount.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`listSynProtectionFiltersForAccount.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`listSynProtectionFiltersForAccount.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`listSynProtectionFiltersForAccount.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`listSynProtectionFiltersForAccount.response.200.result`; array of object, optional)
  - `created_on` (`listSynProtectionFiltersForAccount.response.200.result.created_on`; string, required) — The creation timestamp of the expression filter.
    - format: `date-time`
  - `expression` (`listSynProtectionFiltersForAccount.response.200.result.expression`; string, required) — The filter expression.
    - example: `"ip.dst in { 192.0.2.0/24 198.51.100.0/24 } and tcp.srcport in { 80 443 10000..65535 }"`
  - `id` (`listSynProtectionFiltersForAccount.response.200.result.id`; string, required) — The unique ID of the expression filter.
  - `mode` (`listSynProtectionFiltersForAccount.response.200.result.mode`; string, required) — The filter's mode. Must be one of 'enabled', 'disabled', 'monitoring'.
  - `modified_on` (`listSynProtectionFiltersForAccount.response.200.result.modified_on`; string, required) — The last modification timestamp of the expression filter.
    - format: `date-time`

### 4XX

List all SYN Protection filters failure.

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

- `errors` (`listSynProtectionFiltersForAccount.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`listSynProtectionFiltersForAccount.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`listSynProtectionFiltersForAccount.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`listSynProtectionFiltersForAccount.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/syn/protection/filters/methods/list/index.md
