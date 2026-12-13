---
title: "List Monitor Group References"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Monitor Group References

Path: API Reference › Load Balancers › Monitor Groups › References

`GET /accounts/{account_id}/load_balancers/monitor_groups/{monitor_group_id}/references`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/load_balancers/monitor_groups/{monitor_group_id}/references`

Get the list of resources that reference the provided monitor group.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `monitor_group_id` (`account-load-balancer-monitor-groups-list-monitor-group-references.path.monitor_group_id`; string, required)
  - example: `"f1aba936b94213e5b8dca0c0dbf1f9cc"`
- `account_id` (`account-load-balancer-monitor-groups-list-monitor-group-references.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf load-balancers monitor-groups references list \
    --monitor-group-id <monitor-group-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/load_balancers/monitor_groups/$MONITOR_GROUP_ID/references \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const referenceGetResponse of client.loadBalancers.monitorGroups.references.get(
  'f1aba936b94213e5b8dca0c0dbf1f9cc',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(referenceGetResponse.resource_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.load_balancers.monitor_groups.references.get(
    monitor_group_id="f1aba936b94213e5b8dca0c0dbf1f9cc",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.resource_id)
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
  page, err := client.LoadBalancers.MonitorGroups.References.Get(
    context.TODO(),
    "f1aba936b94213e5b8dca0c0dbf1f9cc",
    load_balancers.MonitorGroupReferenceGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

List Monitor Group References response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "reference_type": "referrer",
      "resource_id": "17b5962d775c646f3f9725cbc7a53df4",
      "resource_name": "primary-dc-1",
      "resource_type": "pool"
    }
  ]
}
```

- `errors` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.200.errors.message`; string, required)
- `messages` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.200.messages.message`; string, required)
- `success` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.200.result`; array of object, required) — List of resources that reference a given monitor group.
  - example: `[{"reference_type":"referrer","resource_id":"17b5962d775c646f3f9725cbc7a53df4","resource_name":"primary-dc-1","resource_type":"pool"}]`
  - `reference_type` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.200.result.reference_type`; string, optional)
    - one of `"*"`, `"referral"`, `"referrer"`
  - `resource_id` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.200.result.resource_id`; string, optional)
  - `resource_name` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.200.result.resource_name`; string, optional)
  - `resource_type` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.200.result.resource_type`; string, optional)

### 4XX

List Monitor Group References response failure.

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

- `errors` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancer-monitor-groups-list-monitor-group-references.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/monitor-groups/references/methods/list/index.md
