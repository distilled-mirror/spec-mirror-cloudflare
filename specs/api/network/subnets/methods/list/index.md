---
title: "List Subnets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Subnets

Path: API Reference › Network › Subnets

`GET /accounts/{account_id}/zerotrust/subnets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zerotrust/subnets`

Lists and filters subnets in an account.

Accepted token permissions (at least one required): `Cloudflare One Networks Write`, `Cloudflare One Networks Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`zero-trust-networks-subnets-list.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `name` (`zero-trust-networks-subnets-list.query.name`; string, optional) — If set, only list subnets with the given name
  - example: `"IPv4%20Cloudflare%20Source%20IPs"`
- `comment` (`zero-trust-networks-subnets-list.query.comment`; string, optional) — If set, only list subnets with the given comment.
  - example: `"example%20comment"`
- `network` (`zero-trust-networks-subnets-list.query.network`; string, optional) — If set, only list the subnet whose network exactly matches the given CIDR.
- `existed_at` (`zero-trust-networks-subnets-list.query.existed_at`; string, optional) — If provided, include only resources that were created (and not deleted) before this time. URL encoded.
  - format: `url-encoded-date-time` · example: `"2019-10-12T07%3A20%3A50.52Z"`
- `address_family` (`zero-trust-networks-subnets-list.query.address_family`; string, optional) — If set, only include subnets in the given address family - `v4` or `v6`
  - one of `"v4"`, `"v6"` · example: `"v4"`
- `is_default_network` (`zero-trust-networks-subnets-list.query.is_default_network`; boolean, optional) — If `true`, only include default subnets. If `false`, exclude default subnets subnets. If not set, all subnets will be included.
- `is_deleted` (`zero-trust-networks-subnets-list.query.is_deleted`; boolean, optional) — If `true`, only include deleted subnets. If `false`, exclude deleted subnets. If not set, all subnets will be included.
- `sort_order` (`zero-trust-networks-subnets-list.query.sort_order`; string, optional) — Sort order of the results. `asc` means oldest to newest, `desc` means newest to oldest. If not set, they will not be in any particular order.
  - one of `"asc"`, `"desc"`
- `subnet_types` (`zero-trust-networks-subnets-list.query.subnet_types`; string, optional) — If set, the types of subnets to include, separated by comma.
  - one of `"cloudflare_source"`, `"initial_resolved_ip"`, `"warp"` · example: `"cloudflare_source,warp"`
- `per_page` (`zero-trust-networks-subnets-list.query.per_page`; number, optional) — Number of results to display.
  - maximum: `1000` · minimum: `1`
- `page` (`zero-trust-networks-subnets-list.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`

## Code samples

### cf CLI

```cf
cf network subnets list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zerotrust/subnets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const subnet of client.zeroTrust.networks.subnets.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(subnet.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.networks.subnets.list(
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
  page, err := client.ZeroTrust.Networks.Subnets.List(context.TODO(), zero_trust.NetworkSubnetListParams{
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

List subnets response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "capacity": {
        "total": 254,
        "used": 42
      },
      "comment": "example comment",
      "created_at": "2021-01-25T18:22:34.317854Z",
      "deleted_at": "2009-11-10T23:00:00Z",
      "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
      "is_default_network": false,
      "name": "IPv4 Cloudflare Source IPs",
      "network": "100.64.0.0/12",
      "subnet_type": "cloudflare_source"
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`zero-trust-networks-subnets-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-networks-subnets-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-networks-subnets-list.response.200.errors.message`; string, required)
  - `context` (`zero-trust-networks-subnets-list.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`zero-trust-networks-subnets-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-networks-subnets-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-networks-subnets-list.response.200.messages.message`; string, required)
  - `context` (`zero-trust-networks-subnets-list.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`zero-trust-networks-subnets-list.response.200.result`; array of object, required)
  - `capacity` (`zero-trust-networks-subnets-list.response.200.result.capacity`; object, optional) — IP capacity information for the subnet.
    - `total` (`zero-trust-networks-subnets-list.response.200.result.capacity.total`; integer, optional) — Total number of assignable IPs in the subnet.
      - example: `254`
    - `used` (`zero-trust-networks-subnets-list.response.200.result.capacity.used`; integer, optional) — Number of assigned IPs in the subnet.
      - example: `42`
  - `comment` (`zero-trust-networks-subnets-list.response.200.result.comment`; string, optional) — An optional description of the subnet.
    - default: `""` · example: `"example comment"`
  - `created_at` (`zero-trust-networks-subnets-list.response.200.result.created_at`; string, optional) — Timestamp of when the resource was created.
    - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
  - `deleted_at` (`zero-trust-networks-subnets-list.response.200.result.deleted_at`; string, optional) — Timestamp of when the resource was deleted. If `null`, the resource has not been deleted.
    - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
  - `id` (`zero-trust-networks-subnets-list.response.200.result.id`; string, optional) — The UUID of the subnet.
    - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `is_default_network` (`zero-trust-networks-subnets-list.response.200.result.is_default_network`; boolean, optional) — If `true`, this is the default subnet for the account. There can only be one default subnet per account.
    - default: `false`
  - `name` (`zero-trust-networks-subnets-list.response.200.result.name`; string, optional) — A user-friendly name for the subnet.
    - example: `"IPv4 Cloudflare Source IPs"`
  - `network` (`zero-trust-networks-subnets-list.response.200.result.network`; string, optional) — The private IPv4 or IPv6 range defining the subnet, in CIDR notation.
    - example: `"100.64.0.0/12"`
  - `subnet_type` (`zero-trust-networks-subnets-list.response.200.result.subnet_type`; string, optional) — The type of subnet.
    - one of `"cloudflare_source"`, `"initial_resolved_ip"`, `"warp"` · example: `"cloudflare_source"`
- `success` (`zero-trust-networks-subnets-list.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`zero-trust-networks-subnets-list.response.200.result_info`; object, optional)
  - `count` (`zero-trust-networks-subnets-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`zero-trust-networks-subnets-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`zero-trust-networks-subnets-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`zero-trust-networks-subnets-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

### 4XX

List subnets response failure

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`zero-trust-networks-subnets-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-networks-subnets-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-networks-subnets-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-networks-subnets-list.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `result_info` (`zero-trust-networks-subnets-list.response.4XX.result_info`; object, optional)
  - `count` (`zero-trust-networks-subnets-list.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`zero-trust-networks-subnets-list.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`zero-trust-networks-subnets-list.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`zero-trust-networks-subnets-list.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`


Source: https://docs.cf-api-docs.workers.dev/api/network/subnets/methods/list/index.md
