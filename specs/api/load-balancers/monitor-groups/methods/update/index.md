---
title: "Update Monitor Group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Monitor Group

Path: API Reference › Load Balancers › Monitor Groups

`PUT /accounts/{account_id}/load_balancers/monitor_groups/{monitor_group_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/load_balancers/monitor_groups/{monitor_group_id}`

Modify a configured monitor group.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `monitor_group_id` (`account-load-balancer-monitor-groups-update-monitor-group.path.monitor_group_id`; string, required)
  - example: `"17b5962d775c646f3f9725cbc7a53df4"`
- `account_id` (`account-load-balancer-monitor-groups-update-monitor-group.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `description` (`account-load-balancer-monitor-groups-update-monitor-group.description`; string, required) — A short description of the monitor group
  - example: `"Primary datacenter monitors"`
- `members` (`account-load-balancer-monitor-groups-update-monitor-group.members`; array of object, required) — List of monitors in this group
  - `enabled` (`account-load-balancer-monitor-groups-update-monitor-group.members.enabled`; boolean, required) — Whether this monitor is enabled in the group
    - example: `true`
  - `monitor_id` (`account-load-balancer-monitor-groups-update-monitor-group.members.monitor_id`; string, required) — The ID of the Monitor to use for checking the health of origins within this pool.
  - `monitoring_only` (`account-load-balancer-monitor-groups-update-monitor-group.members.monitoring_only`; boolean, required) — Whether this monitor is used for monitoring only (does not affect pool health)
    - example: `false`
  - `must_be_healthy` (`account-load-balancer-monitor-groups-update-monitor-group.members.must_be_healthy`; boolean, required) — Whether this monitor must be healthy for the pool to be considered healthy
    - example: `true`

## Example request

```json
{
  "description": "Primary datacenter monitors",
  "members": [
    {
      "enabled": true,
      "monitor_id": "string",
      "monitoring_only": false,
      "must_be_healthy": true
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf load-balancers monitor-groups update <monitor-group-id> \
    --description <description> \
    --members <members>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/load_balancers/monitor_groups/$MONITOR_GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"description":"Primary datacenter monitors","id":{},"members":[{"enabled":true,"monitor_id":"<monitor_id>","monitoring_only":false,"must_be_healthy":true}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const monitorGroup = await client.loadBalancers.monitorGroups.update(
  '17b5962d775c646f3f9725cbc7a53df4',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    description: 'Primary datacenter monitors',
    members: [
      {
        enabled: true,
        monitor_id: 'monitor_id',
        monitoring_only: false,
        must_be_healthy: true,
      },
    ],
  },
);

console.log(monitorGroup.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
monitor_group = client.load_balancers.monitor_groups.update(
    monitor_group_id="17b5962d775c646f3f9725cbc7a53df4",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    description="Primary datacenter monitors",
    members=[{
        "enabled": True,
        "monitor_id": "monitor_id",
        "monitoring_only": False,
        "must_be_healthy": True,
    }],
)
print(monitor_group.id)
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
  monitorGroup, err := client.LoadBalancers.MonitorGroups.Update(
    context.TODO(),
    "17b5962d775c646f3f9725cbc7a53df4",
    load_balancers.MonitorGroupUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      MonitorGroup: load_balancers.MonitorGroupParam{
        Description: cloudflare.F("Primary datacenter monitors"),
        Members: cloudflare.F([]load_balancers.MonitorGroupMemberParam{load_balancers.MonitorGroupMemberParam{
          Enabled: cloudflare.F(true),
          MonitorID: cloudflare.F("monitor_id"),
          MonitoringOnly: cloudflare.F(false),
          MustBeHealthy: cloudflare.F(true),
        }}),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", monitorGroup.ID)
}

```

### Terraform

```terraform
resource "cloudflare_load_balancer_monitor_group" "example_load_balancer_monitor_group" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  description = "Primary datacenter monitors"
  members = [{
    enabled = true
    monitor_id = "monitor_id"
    monitoring_only = false
    must_be_healthy = true
  }]
}

# Import an existing cloudflare_load_balancer_monitor_group:
# terraform import cloudflare_load_balancer_monitor_group.example '<account_id>/<monitor_group_id>'
```

## Responses

### 200

Update Monitor Group response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
}
```

- `errors` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.errors.message`; string, required)
- `messages` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.messages.message`; string, required)
- `success` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.result`; object, required)
  - `description` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.result.description`; string, required) — A short description of the monitor group
    - example: `"Primary datacenter monitors"`
  - `id` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.result.id`; string, required) — The ID of the Monitor Group to use for checking the health of origins within this pool.
  - `members` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.result.members`; array of object, required) — List of monitors in this group
    - `enabled` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.result.members.enabled`; boolean, required) — Whether this monitor is enabled in the group
      - example: `true`
    - `monitor_id` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.result.members.monitor_id`; string, required) — The ID of the Monitor to use for checking the health of origins within this pool.
    - `monitoring_only` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.result.members.monitoring_only`; boolean, required) — Whether this monitor is used for monitoring only (does not affect pool health)
      - example: `false`
    - `must_be_healthy` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.result.members.must_be_healthy`; boolean, required) — Whether this monitor must be healthy for the pool to be considered healthy
      - example: `true`
    - `created_at` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.result.members.created_at`; string, optional) — The timestamp of when the monitor was added to the group
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `updated_at` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.result.members.updated_at`; string, optional) — The timestamp of when the monitor group member was last updated
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `created_on` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.result.created_on`; string, optional) — The timestamp of when the monitor group was created
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_on` (`account-load-balancer-monitor-groups-update-monitor-group.response.200.result.modified_on`; string, optional) — The timestamp of when the monitor group was last updated
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 412

Precondition Failed - Referenced monitor does not exist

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

- `errors` (`account-load-balancer-monitor-groups-update-monitor-group.response.412.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancer-monitor-groups-update-monitor-group.response.412.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancer-monitor-groups-update-monitor-group.response.412.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancer-monitor-groups-update-monitor-group.response.412.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Update Monitor Group response failure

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

- `errors` (`account-load-balancer-monitor-groups-update-monitor-group.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancer-monitor-groups-update-monitor-group.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancer-monitor-groups-update-monitor-group.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancer-monitor-groups-update-monitor-group.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/monitor-groups/methods/update/index.md
