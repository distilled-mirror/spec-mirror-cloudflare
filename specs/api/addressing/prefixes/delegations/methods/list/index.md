---
title: "List Prefix Delegations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Prefix Delegations

Path: API Reference › Addressing › Prefixes › Delegations

`GET /accounts/{account_id}/addressing/prefixes/{prefix_id}/delegations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/prefixes/{prefix_id}/delegations`

List all delegations for a given account IP prefix.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `prefix_id` (`ip-address-management-prefix-delegation-list-prefix-delegations.path.prefix_id`; string, required) — Identifier of an IP Prefix.
  - maxLength: `32` · example: `"2af39739cc4e3b5910c918468bb89828"`
- `account_id` (`ip-address-management-prefix-delegation-list-prefix-delegations.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`

## Code samples

### cf CLI

```cf
cf addressing prefixes delegations list \
    --prefix-id <prefix-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/prefixes/$PREFIX_ID/delegations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const delegations of client.addressing.prefixes.delegations.list(
  '2af39739cc4e3b5910c918468bb89828',
  { account_id: '258def64c72dae45f3e4c8516e2111f2' },
)) {
  console.log(delegations.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.addressing.prefixes.delegations.list(
    prefix_id="2af39739cc4e3b5910c918468bb89828",
    account_id="258def64c72dae45f3e4c8516e2111f2",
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
  "github.com/cloudflare/cloudflare-go/addressing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Addressing.Prefixes.Delegations.List(
    context.TODO(),
    "2af39739cc4e3b5910c918468bb89828",
    addressing.PrefixDelegationListParams{
      AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List Prefix Delegations response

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
      "cidr": "192.0.2.0/24",
      "created_at": "2014-01-01T05:20:00.12345Z",
      "delegated_account_id": "b1946ac92492d2347c6235b4d2611184",
      "id": "d933b1530bc56c9953cf8ce166da8004",
      "modified_at": "2014-01-01T05:20:00.12345Z",
      "parent_prefix_id": "2af39739cc4e3b5910c918468bb89828"
    }
  ]
}
```

- `errors` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.errors.source`; object, optional)
    - `pointer` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.messages.source`; object, optional)
    - `pointer` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.result_info`; object, optional)
  - `count` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.result`; array of object, optional)
  - `cidr` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.result.cidr`; string, optional) — IP Prefix in Classless Inter-Domain Routing format.
    - example: `"192.0.2.0/24"`
  - `created_at` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `delegated_account_id` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.result.delegated_account_id`; string, optional) — Account identifier for the account to which prefix is being delegated.
    - maxLength: `32` · example: `"b1946ac92492d2347c6235b4d2611184"`
  - `id` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.result.id`; string, optional) — Identifier of a Delegation.
    - maxLength: `32` · example: `"d933b1530bc56c9953cf8ce166da8004"`
  - `modified_at` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `parent_prefix_id` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.200.result.parent_prefix_id`; string, optional) — Identifier of an IP Prefix.
    - maxLength: `32` · example: `"2af39739cc4e3b5910c918468bb89828"`

### 4XX

List Prefix Delegations response failure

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

- `errors` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.4XX.result_info`; object, optional)
  - `count` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`ip-address-management-prefix-delegation-list-prefix-delegations.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/prefixes/delegations/methods/list/index.md
