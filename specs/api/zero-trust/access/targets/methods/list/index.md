---
title: "List all targets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List all targets

Path: API Reference › Zero Trust › Access › Targets

`GET /accounts/{account_id}/infrastructure/targets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/infrastructure/targets`

Lists and sorts an account's targets. Filters are optional and are ANDed
together.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`infra-targets-list.path.account_id`; string, required) — Account identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `hostname` (`infra-targets-list.query.hostname`; string, optional) — Hostname of a target
- `hostname_contains` (`infra-targets-list.query.hostname_contains`; string, optional) — Partial match to the hostname of a target
- `virtual_network_id` (`infra-targets-list.query.virtual_network_id`; string, optional) — Private virtual network identifier of the target
  - format: `uuid`
- `ip_v4` (`infra-targets-list.query.ip_v4`; string, optional) — IPv4 address of the target
- `ip_v6` (`infra-targets-list.query.ip_v6`; string, optional) — IPv6 address of the target
- `created_before` (`infra-targets-list.query.created_before`; string, optional) — Date and time at which the target was created before (inclusive)
  - format: `date-time`
- `created_after` (`infra-targets-list.query.created_after`; string, optional) — Date and time at which the target was created after (inclusive)
  - format: `date-time`
- `modified_before` (`infra-targets-list.query.modified_before`; string, optional) — Date and time at which the target was modified before (inclusive)
  - format: `date-time`
- `modified_after` (`infra-targets-list.query.modified_after`; string, optional) — Date and time at which the target was modified after (inclusive)
  - format: `date-time`
- `ips` (`infra-targets-list.query.ips`; array of string, optional) — Filters for targets that have any of the following IP addresses. Specify `ips` multiple times in query parameter to build list of candidates.
- `target_ids` (`infra-targets-list.query.target_ids`; array of string, optional) — Filters for targets that have any of the following UUIDs. Specify `target_ids` multiple times in query parameter to build list of candidates.
- `ip_like` (`infra-targets-list.query.ip_like`; string, optional) — Filters for targets whose IP addresses look like the specified string. Supports `*` as a wildcard character
- `ipv4_start` (`infra-targets-list.query.ipv4_start`; string, optional) — Defines an IPv4 filter range's starting value (inclusive). Requires `ipv4_end` to be specified as well.
- `ipv4_end` (`infra-targets-list.query.ipv4_end`; string, optional) — Defines an IPv4 filter range's ending value (inclusive). Requires `ipv4_start` to be specified as well.
- `ipv6_start` (`infra-targets-list.query.ipv6_start`; string, optional) — Defines an IPv6 filter range's starting value (inclusive). Requires `ipv6_end` to be specified as well.
- `ipv6_end` (`infra-targets-list.query.ipv6_end`; string, optional) — Defines an IPv6 filter range's ending value (inclusive). Requires `ipv6_start` to be specified as well.
- `tag` (`infra-targets-list.query.tag`; array of string, optional) — Filter by tag key:value pairs. Multiple `tag` params are AND'd. Format: `tag=key:value` (e.g., `tag=environment:production`). Key and value must both be non-empty; `tag=:value` and `tag=key:` return 400.
- `target_type` (`infra-targets-list.query.target_type`; string, optional) — Filters by target type: `ip`, `hostname`, or `all` (the default).
  - one of `"ip"`, `"hostname"`, `"all"`
- `hostname_suffix` (`infra-targets-list.query.hostname_suffix`; string, optional) — Filters for targets whose hostname is this name or one of its subdomains, on label boundaries (`acme.com` matches `acme.com` and `ssh.acme.com`, not `notacme.com`). Matches the hostnames of hostname targets and the hostname labels of IP targets; combine it with `target_type=hostname` to list only hostname targets.
- `page` (`infra-targets-list.query.page`; integer, optional) — Current page in the response
  - format: `int32` · minimum: `1` · default: `1`
- `per_page` (`infra-targets-list.query.per_page`; integer, optional) — Max amount of entries returned per page
  - format: `int32` · maximum: `1000` · minimum: `1` · default: `1000`
- `order` (`infra-targets-list.query.order`; string, optional) — The field to sort by.
  - one of `"hostname"`, `"created_at"`
- `direction` (`infra-targets-list.query.direction`; string, optional) — The sorting direction.
  - one of `"asc"`, `"desc"`

## Code samples

### cf CLI

```cf
cf zero-trust access targets list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/infrastructure/targets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const targetListResponse of client.zeroTrust.access.infrastructure.targets.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(targetListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.infrastructure.targets.list(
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Access.Infrastructure.Targets.List(context.TODO(), zero_trust.AccessInfrastructureTargetListParams{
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
data "cloudflare_zero_trust_access_infrastructure_target" "example_zero_trust_access_infrastructure_target" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  target_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}

data "cloudflare_zero_trust_access_infrastructure_targets" "example_zero_trust_access_infrastructure_targets" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  created_after = "2019-12-27T18:11:19.117Z"
  created_before = "2019-12-27T18:11:19.117Z"
  direction = "asc"
  hostname = "hostname"
  hostname_contains = "hostname_contains"
  ip_like = "ip_like"
  ip_v4 = "ip_v4"
  ip_v6 = "ip_v6"
  ips = ["string"]
  ipv4_end = "ipv4_end"
  ipv4_start = "ipv4_start"
  ipv6_end = "ipv6_end"
  ipv6_start = "ipv6_start"
  modified_after = "2019-12-27T18:11:19.117Z"
  modified_before = "2019-12-27T18:11:19.117Z"
  order = "hostname"
  tag = ["string"]
  target_ids = ["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"]
  virtual_network_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}
```

## Responses

### 200

Successfully retrieved all targets in the account.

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
      "created_at": "2019-08-24T14:15:22Z",
      "hostname": "infra-access-target",
      "id": "0191dce4-9ab4-7fce-b660-8e5dec5172da",
      "ip": {
        "ipv4": {
          "ip_addr": "187.26.29.249",
          "virtual_network_id": "c77b744e-acc8-428f-9257-6878c046ed55"
        },
        "ipv6": {
          "ip_addr": "64c0:64e8:f0b4:8dbf:7104:72b0:ec8f:f5e0",
          "virtual_network_id": "c77b744e-acc8-428f-9257-6878c046ed55"
        }
      },
      "modified_at": "2019-08-24T14:15:22Z",
      "tags": {
        "property1": "string",
        "property2": "string"
      },
      "target_type": "ip"
    }
  ]
}
```

- `errors` (`infra-targets-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`infra-targets-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`infra-targets-list.response.200.errors.message`; string, required)
  - `documentation_url` (`infra-targets-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`infra-targets-list.response.200.errors.source`; object, optional)
    - `pointer` (`infra-targets-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`infra-targets-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`infra-targets-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`infra-targets-list.response.200.messages.message`; string, required)
  - `documentation_url` (`infra-targets-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`infra-targets-list.response.200.messages.source`; object, optional)
    - `pointer` (`infra-targets-list.response.200.messages.source.pointer`; string, optional)
- `success` (`infra-targets-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`infra-targets-list.response.200.result_info`; object, optional)
  - `count` (`infra-targets-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`infra-targets-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`infra-targets-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`infra-targets-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`infra-targets-list.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`infra-targets-list.response.200.result`; array of object, optional)
  - `created_at` (`infra-targets-list.response.200.result.created_at`; string, required) — Date and time at which the target was created
    - format: `date-time` · example: `"2019-08-24T14:15:22Z"`
  - `hostname` (`infra-targets-list.response.200.result.hostname`; string, required) — For an IP target, a non-unique label for the target. For a hostname target, the canonical fully qualified domain name that identifies the target.
    - example: `"infra-access-target"`
  - `id` (`infra-targets-list.response.200.result.id`; string, required) — Target identifier
    - format: `uuid` · maxLength: `36` · example: `"0191dce4-9ab4-7fce-b660-8e5dec5172da"`
  - `modified_at` (`infra-targets-list.response.200.result.modified_at`; string, required) — Date and time at which the target was modified
    - format: `date-time` · example: `"2019-08-24T14:15:22Z"`
  - `target_type` (`infra-targets-list.response.200.result.target_type`; string, required) — The type of target: `ip` or `hostname`. Only IP targets have `ip`.
    - one of `"ip"`, `"hostname"` · example: `"ip"`
  - `ip` (`infra-targets-list.response.200.result.ip`; object, optional) — The IPv4/IPv6 address that identifies where to reach a target
    - `ipv4` (`infra-targets-list.response.200.result.ip.ipv4`; object, optional) — The target's IPv4 address
      - `ip_addr` (`infra-targets-list.response.200.result.ip.ipv4.ip_addr`; string, optional) — IP address of the target
        - example: `"187.26.29.249"`
      - `virtual_network_id` (`infra-targets-list.response.200.result.ip.ipv4.virtual_network_id`; string, optional) — (optional) Private virtual network identifier for the target. If omitted, the default virtual network ID will be used.
        - format: `uuid` · example: `"c77b744e-acc8-428f-9257-6878c046ed55"`
    - `ipv6` (`infra-targets-list.response.200.result.ip.ipv6`; object, optional) — The target's IPv6 address
      - `ip_addr` (`infra-targets-list.response.200.result.ip.ipv6.ip_addr`; string, optional) — IP address of the target
        - example: `"64c0:64e8:f0b4:8dbf:7104:72b0:ec8f:f5e0"`
      - `virtual_network_id` (`infra-targets-list.response.200.result.ip.ipv6.virtual_network_id`; string, optional) — (optional) Private virtual network identifier for the target. If omitted, the default virtual network ID will be used.
        - format: `uuid` · example: `"c77b744e-acc8-428f-9257-6878c046ed55"`
  - `tags` (`infra-targets-list.response.200.result.tags`; map of string, optional, nullable) — Tags assigned to the target. Empty when no tags are assigned.

### 4XX

Failed to retrieve all targets in the account.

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

- `errors` (`infra-targets-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`infra-targets-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`infra-targets-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`infra-targets-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/targets/methods/list/index.md
