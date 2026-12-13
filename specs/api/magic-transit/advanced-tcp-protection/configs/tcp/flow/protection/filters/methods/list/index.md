---
title: "List all TCP Flow Protection filters."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List all TCP Flow Protection filters.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › TCP › Flow › Protection › Filters

`GET /accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/filters`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/filters`

List all TCP Flow Protection filters for an account.

Accepted token permissions (at least one required): `DDoS Protection Write`, `DDoS Protection Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`listTcpFlowProtectionFiltersForAccount.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `mode` (`listTcpFlowProtectionFiltersForAccount.query.mode`; string, optional) — The mode of the filters to get. Optional. Valid values: 'enabled', 'disabled', 'monitoring'.
- `page` (`listTcpFlowProtectionFiltersForAccount.query.page`; integer, optional) — The page number for pagination. Defaults to 1.
  - format: `int64`
- `per_page` (`listTcpFlowProtectionFiltersForAccount.query.per_page`; integer, optional) — The number of items per page. Must be between 10 and 1000. Defaults to 25.
  - format: `int64`
- `order` (`listTcpFlowProtectionFiltersForAccount.query.order`; string, optional) — The field to order by. Defaults to 'prefix'.
- `direction` (`listTcpFlowProtectionFiltersForAccount.query.direction`; string, optional) — The direction of ordering (ASC or DESC). Defaults to 'ASC'.

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs tcp flow protection filters list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/tcp_flow_protection/filters \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const filterListResponse of client.DDoSProtection.advancedTCPProtection.tcpFlowProtection.filters.list(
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
page = client.ddos_protection.advanced_tcp_protection.tcp_flow_protection.filters.list(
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
  page, err := client.DDoSProtection.AdvancedTCPProtection.TCPFlowProtection.Filters.List(context.TODO(), ddos_protection.AdvancedTCPProtectionTCPFlowProtectionFilterListParams{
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

List all TCP Flow Protection filters response.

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

- `errors` (`listTcpFlowProtectionFiltersForAccount.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`listTcpFlowProtectionFiltersForAccount.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`listTcpFlowProtectionFiltersForAccount.response.200.errors.message`; string, required)
  - `documentation_url` (`listTcpFlowProtectionFiltersForAccount.response.200.errors.documentation_url`; string, optional)
  - `source` (`listTcpFlowProtectionFiltersForAccount.response.200.errors.source`; object, optional)
    - `pointer` (`listTcpFlowProtectionFiltersForAccount.response.200.errors.source.pointer`; string, optional)
- `messages` (`listTcpFlowProtectionFiltersForAccount.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`listTcpFlowProtectionFiltersForAccount.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`listTcpFlowProtectionFiltersForAccount.response.200.messages.message`; string, required)
  - `documentation_url` (`listTcpFlowProtectionFiltersForAccount.response.200.messages.documentation_url`; string, optional)
  - `source` (`listTcpFlowProtectionFiltersForAccount.response.200.messages.source`; object, optional)
    - `pointer` (`listTcpFlowProtectionFiltersForAccount.response.200.messages.source.pointer`; string, optional)
- `success` (`listTcpFlowProtectionFiltersForAccount.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`listTcpFlowProtectionFiltersForAccount.response.200.result_info`; object, optional)
  - `count` (`listTcpFlowProtectionFiltersForAccount.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`listTcpFlowProtectionFiltersForAccount.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`listTcpFlowProtectionFiltersForAccount.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`listTcpFlowProtectionFiltersForAccount.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`listTcpFlowProtectionFiltersForAccount.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`listTcpFlowProtectionFiltersForAccount.response.200.result`; array of object, optional)
  - `created_on` (`listTcpFlowProtectionFiltersForAccount.response.200.result.created_on`; string, required) — The creation timestamp of the expression filter.
    - format: `date-time`
  - `expression` (`listTcpFlowProtectionFiltersForAccount.response.200.result.expression`; string, required) — The filter expression.
    - example: `"ip.dst in { 192.0.2.0/24 198.51.100.0/24 } and tcp.srcport in { 80 443 10000..65535 }"`
  - `id` (`listTcpFlowProtectionFiltersForAccount.response.200.result.id`; string, required) — The unique ID of the expression filter.
  - `mode` (`listTcpFlowProtectionFiltersForAccount.response.200.result.mode`; string, required) — The filter's mode. Must be one of 'enabled', 'disabled', 'monitoring'.
  - `modified_on` (`listTcpFlowProtectionFiltersForAccount.response.200.result.modified_on`; string, required) — The last modification timestamp of the expression filter.
    - format: `date-time`

### 4XX

List all TCP Flow Protection filters failure.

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

- `errors` (`listTcpFlowProtectionFiltersForAccount.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`listTcpFlowProtectionFiltersForAccount.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`listTcpFlowProtectionFiltersForAccount.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`listTcpFlowProtectionFiltersForAccount.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/tcp/flow/protection/filters/methods/list/index.md
