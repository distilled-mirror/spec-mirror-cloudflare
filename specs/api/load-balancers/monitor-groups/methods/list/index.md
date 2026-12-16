---
title: "List Monitor Groups"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Monitor Groups

Path: API Reference › Load Balancers › Monitor Groups

`GET /accounts/{account_id}/load_balancers/monitor_groups`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/load_balancers/monitor_groups`

List configured monitor groups.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-load-balancer-monitor-groups-list-monitor-groups.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`account-load-balancer-monitor-groups-list-monitor-groups.query.page`; integer, optional) — Page number, starting at 1. Defaults to 1 when pagination is requested. Ignored when a nonzero offset is provided. Omit all pagination parameters to return all records.
  - minimum: `1`
- `per_page` (`account-load-balancer-monitor-groups-list-monitor-groups.query.per_page`; integer, optional) — Maximum number of records per page. Must be 1 or a multiple of 5, up to 1000. Defaults to 25 when pagination is requested and neither per_page nor limit is provided. Takes precedence over limit. Omit all pagination parameters to return all records.
  - maximum: `1000` · minimum: `1`
- `limit` (`account-load-balancer-monitor-groups-list-monitor-groups.query.limit`; integer, optional) — Alias for per_page. Must be 1 or a multiple of 5, up to 1000. Defaults to 25 when pagination is requested and neither per_page nor limit is provided. Ignored when per_page is provided. Omit all pagination parameters to return all records.
  - maximum: `1000` · minimum: `1`
- `offset` (`account-load-balancer-monitor-groups-list-monitor-groups.query.offset`; integer, optional) — Number of records to skip. Must be zero or a multiple of the effective page size (per_page or limit). Defaults to zero when pagination is requested. A nonzero value takes precedence over page. Omit all pagination parameters to return all records.
  - minimum: `0`

## Code samples

### cf CLI

```cf
cf load-balancers monitor-groups list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/load_balancers/monitor_groups \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const monitorGroup of client.loadBalancers.monitorGroups.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(monitorGroup.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.load_balancers.monitor_groups.list(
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
  "github.com/cloudflare/cloudflare-go/load_balancers"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.LoadBalancers.MonitorGroups.List(context.TODO(), load_balancers.MonitorGroupListParams{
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
data "cloudflare_load_balancer_monitor_groups" "example_load_balancer_monitor_groups" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List Monitor Groups response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "created_on": "2014-01-01T05:20:00.12345Z",
      "description": "Primary datacenter monitors",
      "id": "string",
      "members": [
        {
          "created_at": "2014-01-01T05:20:00.12345Z",
          "enabled": true,
          "monitor_id": "string",
          "monitoring_only": false,
          "must_be_healthy": true,
          "updated_at": "2014-01-01T05:20:00.12345Z"
        }
      ],
      "modified_on": "2014-01-01T05:20:00.12345Z"
    }
  ],
  "result_info": {
    "count": 20,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  }
}
```

- `errors` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.errors.message`; string, required)
- `messages` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.messages.message`; string, required)
- `success` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result`; array of object, required)
  - `description` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result.description`; string, required) — A short description of the monitor group
    - example: `"Primary datacenter monitors"`
  - `id` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result.id`; string, required) — The ID of the Monitor Group to use for checking the health of origins within this pool.
  - `members` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result.members`; array of object, required) — List of monitors in this group
    - `enabled` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result.members.enabled`; boolean, required) — Whether this monitor is enabled in the group
      - example: `true`
    - `monitor_id` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result.members.monitor_id`; string, required) — The ID of the Monitor to use for checking the health of origins within this pool.
    - `monitoring_only` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result.members.monitoring_only`; boolean, required) — Whether this monitor is used for monitoring only (does not affect pool health)
      - example: `false`
    - `must_be_healthy` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result.members.must_be_healthy`; boolean, required) — Whether this monitor must be healthy for the pool to be considered healthy
      - example: `true`
    - `created_at` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result.members.created_at`; string, optional) — The timestamp of when the monitor was added to the group
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `updated_at` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result.members.updated_at`; string, optional) — The timestamp of when the monitor group member was last updated
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `created_on` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result.created_on`; string, optional) — The timestamp of when the monitor group was created
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_on` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result.modified_on`; string, optional) — The timestamp of when the monitor group was last updated
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `result_info` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result_info`; object, optional)
  - `count` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result_info.count`; number, optional) — Total number of results on the current page.
    - example: `20`
  - `page` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result_info.per_page`; number, optional) — Number of results per page.
    - example: `20`
  - `total_count` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`account-load-balancer-monitor-groups-list-monitor-groups.response.200.result_info.total_pages`; number, optional) — Total number of pages available.
    - example: `100`

### 4XX

List Monitor Groups response failure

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

- `errors` (`account-load-balancer-monitor-groups-list-monitor-groups.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancer-monitor-groups-list-monitor-groups.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancer-monitor-groups-list-monitor-groups.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancer-monitor-groups-list-monitor-groups.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/monitor-groups/methods/list/index.md
