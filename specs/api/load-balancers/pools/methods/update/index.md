---
title: "Update Pool"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Pool

Path: API Reference › Load Balancers › Pools

`PUT /accounts/{account_id}/load_balancers/pools/{pool_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/load_balancers/pools/{pool_id}`

Modify a configured pool.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `pool_id` (`account-load-balancer-pools-update-pool.path.pool_id`; string, required)
  - example: `"17b5962d775c646f3f9725cbc7a53df4"`
- `account_id` (`account-load-balancer-pools-update-pool.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`account-load-balancer-pools-update-pool.name`; string, required) — A short name (tag) for the pool. Only alphanumeric characters, hyphens, and underscores are allowed.
  - example: `"primary-dc-1"`
- `origins` (`account-load-balancer-pools-update-pool.origins`; array of object, required) — The list of origins within this pool. Traffic directed at this pool is balanced across all currently healthy origins, provided the pool itself is healthy.
  - `address` (`account-load-balancer-pools-update-pool.origins.address`; string, optional) — The IP address (IPv4 or IPv6) of the origin, or its publicly addressable hostname. Hostnames entered here should resolve directly to the origin, and not be a hostname proxied by Cloudflare. To set an internal/reserved address, virtual_network_id must also be set.
    - example: `"0.0.0.0"`
  - `enabled` (`account-load-balancer-pools-update-pool.origins.enabled`; boolean, optional) — Whether to enable (the default) this origin within the pool. Disabled origins will not receive traffic and are excluded from health checks. The origin will only be disabled for the current pool.
    - default: `true` · example: `true`
  - `flatten_cname` (`account-load-balancer-pools-update-pool.origins.flatten_cname`; boolean, optional) — Whether to flatten CNAME records for this origin, resolving them to A/AAAA records before returning to the client. When true (the default), the director resolves CNAME addresses to their underlying A/AAAA records. When false, the origin address is returned as a raw CNAME record without resolution. This setting mirrors the DNS API record flatten_cname setting.
    - default: `true`
  - `header` (`account-load-balancer-pools-update-pool.origins.header`; object, optional) — The request header is used to pass additional information with an HTTP request. Currently supported header is 'Host'.
    - `Host` (`account-load-balancer-pools-update-pool.origins.header.Host`; array of string, optional) — The 'Host' header allows to override the hostname set in the HTTP request. Current support is 1 'Host' header override per origin.
  - `name` (`account-load-balancer-pools-update-pool.origins.name`; string, optional) — A human-identifiable name for the origin.
    - example: `"app-server-1"`
  - `port` (`account-load-balancer-pools-update-pool.origins.port`; integer, optional) — The port for upstream connections. A value of 0 means the default port for the protocol will be used.
    - default: `0`
  - `virtual_network_id` (`account-load-balancer-pools-update-pool.origins.virtual_network_id`; string, optional) — The virtual network subnet ID the origin belongs in. Virtual network must also belong to the account.
    - example: `"a5624d4e-044a-4ff0-b3e1-e2465353d4b4"`
  - `weight` (`account-load-balancer-pools-update-pool.origins.weight`; number, optional) — The weight of this origin relative to other origins in the pool. Based on the configured weight the total traffic is distributed among origins within the pool. - `origin_steering.policy="least_outstanding_requests"`: Use weight to scale the origin's outstanding requests. - `origin_steering.policy="least_connections"`: Use weight to scale the origin's open connections.
    - maximum: `1` · minimum: `0` · default: `1` · example: `0.6`
- `check_regions` (`account-load-balancer-pools-update-pool.check_regions`; array of string, optional, nullable) — A list of regions from which to run health checks. Null means every Cloudflare data center.
  - one of `"WNAM"`, `"ENAM"`, `"WEU"`, `"EEU"`, `"NSAM"`, `"SSAM"`, `"OC"`, `"ME"`, `"NAF"`, `"SAF"`, `"SAS"`, `"SEAS"`, `"NEAS"`, `"CHINA"`, `"ALL_REGIONS"` · example: `["WEU","ENAM"]`
- `description` (`account-load-balancer-pools-update-pool.description`; string, optional) — A human-readable description of the pool.
  - default: `""` · example: `"Primary data center - Provider XYZ"`
- `enabled` (`account-load-balancer-pools-update-pool.enabled`; boolean, optional) — Whether to enable (the default) or disable this pool. Disabled pools will not receive traffic and are excluded from health checks. Disabling a pool will cause any load balancers using it to failover to the next pool (if any).
  - default: `true` · example: `false`
- `health_sources` (`account-load-balancer-pools-update-pool.health_sources`; array of string, optional, nullable) — A list of health sources, ordered from highest to lowest priority, used to evaluate individual origin health and overall pool health. The load balancer uses the first source that has data and falls back to the next. Currently accepted values are null or the exact array ["regional", "global"]; any other combination is rejected. Null (the default) behaves like ["local", "global"]. ["regional", "global"] makes each region steer on its own health, falling back to the global decision when a region has no fresh data. Setting regional requires at least one region in check_regions.
  - one of `"local"`, `"regional"`, `"global"` · example: `["regional","global"]`
- `latitude` (`account-load-balancer-pools-update-pool.latitude`; number, optional) — The latitude of the data center containing the origins used in this pool in decimal degrees. If this is set, longitude must also be set.
- `load_shedding` (`account-load-balancer-pools-update-pool.load_shedding`; object, optional, nullable) — Configures load shedding policies and percentages for the pool. When mode is omitted, default_percent and session_percent set a fixed percentage of traffic to shed, and target_load and scaling_factor cannot be set. When mode is dynamic, traffic is shed based on load reported by the pool's origins, using target_load and scaling_factor. In that case default_percent and session_percent must be 0 or omitted, session_policy cannot be set, and default_policy must be random or omitted.
  - `default_percent` (`account-load-balancer-pools-update-pool.load_shedding.default_percent`; number, optional) — The percent of traffic to shed from the pool, according to the default policy. Applies to new sessions and traffic without session affinity. Must be 0 or omitted when mode is dynamic.
    - maximum: `100` · minimum: `0`
  - `default_policy` (`account-load-balancer-pools-update-pool.load_shedding.default_policy`; string, optional) — The default policy to use when load shedding. A random policy randomly sheds a given percent of requests. A hash policy computes a hash over the CF-Connecting-IP address and sheds all requests originating from a percent of IPs. When mode is dynamic, only random is supported.
    - one of `"random"`, `"hash"` · default: `"random"`
  - `mode` (`account-load-balancer-pools-update-pool.load_shedding.mode`; string, optional) — How the amount of traffic to shed is determined. Omit to shed a fixed percentage of traffic set by default_percent and session_percent. Set to dynamic to shed traffic automatically when the load reported by the pool's origins exceeds target_load. Dynamic load shedding only applies to new sessions and traffic without session affinity. Dynamic load shedding is currently in beta.
    - one of `"dynamic"`
  - `scaling_factor` (`account-load-balancer-pools-update-pool.load_shedding.scaling_factor`; number, optional) — Controls how aggressively traffic is shed once the pool load exceeds target_load. Higher values shed more traffic for the same amount of excess load. Must be greater than 0. Required when mode is dynamic, and cannot be set otherwise.
    - minimum: `0`
  - `session_percent` (`account-load-balancer-pools-update-pool.load_shedding.session_percent`; number, optional) — The percent of existing sessions to shed from the pool, according to the session policy. Must be 0 or omitted when mode is dynamic.
    - maximum: `100` · minimum: `0`
  - `session_policy` (`account-load-balancer-pools-update-pool.load_shedding.session_policy`; string, optional) — Only the hash policy is supported for existing sessions (to avoid exponential decay). If omitted, hash is used when session_percent is greater than 0. Cannot be set when mode is dynamic.
    - one of `"hash"`
  - `target_load` (`account-load-balancer-pools-update-pool.load_shedding.target_load`; number, optional) — The load threshold for the pool. Only used in dynamic mode, and cannot be set otherwise. Defaults to 0 if omitted, which sheds traffic as soon as the pool load is above 0, so set it explicitly. Origins report their load as a non-negative number in the CF-Origin-Load-Factor header of their responses to HTTP and HTTPS health monitor requests. Cloudflare smooths these values over time into a pool load and starts shedding traffic when the pool load exceeds target_load. Use the same units your origins report in the header.
    - minimum: `0`
- `longitude` (`account-load-balancer-pools-update-pool.longitude`; number, optional) — The longitude of the data center containing the origins used in this pool in decimal degrees. If this is set, latitude must also be set.
- `minimum_origins` (`account-load-balancer-pools-update-pool.minimum_origins`; integer, optional) — The minimum number of origins that must be healthy for this pool to serve traffic. If the number of healthy origins falls below this number, the pool will be marked unhealthy and will failover to the next available pool.
  - default: `1`
- `monitor` (`account-load-balancer-pools-update-pool.monitor`; string, optional) — The ID of the Monitor to use for checking the health of origins within this pool.
- `monitor_group` (`account-load-balancer-pools-update-pool.monitor_group`; string, optional) — The ID of the Monitor Group to use for checking the health of origins within this pool.
- `networks` (`account-load-balancer-pools-update-pool.networks`; array of string, optional) — List of networks where Load Balancer or Pool is enabled.
  - example: `["cloudflare","jdcloud"]`
- `notification_email` (`account-load-balancer-pools-update-pool.notification_email`; string, optional) — This field is now deprecated. It has been moved to Cloudflare's Centralized Notification service https://developers.cloudflare.com/fundamentals/notifications/. The email address to send health status notifications to. This can be an individual mailbox or a mailing list. Multiple emails can be supplied as a comma delimited list.
  - default: `""` · example: `"someone@example.com,sometwo@example.com"`
- `notification_filter` (`account-load-balancer-pools-update-pool.notification_filter`; object, optional, nullable) — Filter pool and origin health notifications by resource type or health status. Use null to reset.
  - example: `{"origin":{"disable":true},"pool":{"healthy":false}}`
  - `origin` (`account-load-balancer-pools-update-pool.notification_filter.origin`; object, optional, nullable) — Filter options for a particular resource type (pool or origin). Use null to reset.
    - `disable` (`account-load-balancer-pools-update-pool.notification_filter.origin.disable`; boolean, optional, nullable) — If set true, disable notifications for this type of resource (pool or origin).
      - default: `false`
    - `healthy` (`account-load-balancer-pools-update-pool.notification_filter.origin.healthy`; boolean, optional, nullable) — If present, send notifications only for this health status (e.g. false for only DOWN events). Use null to reset (all events).
  - `pool` (`account-load-balancer-pools-update-pool.notification_filter.pool`; object, optional, nullable) — Filter options for a particular resource type (pool or origin). Use null to reset.
    - `disable` (`account-load-balancer-pools-update-pool.notification_filter.pool.disable`; boolean, optional, nullable) — If set true, disable notifications for this type of resource (pool or origin).
      - default: `false`
    - `healthy` (`account-load-balancer-pools-update-pool.notification_filter.pool.healthy`; boolean, optional, nullable) — If present, send notifications only for this health status (e.g. false for only DOWN events). Use null to reset (all events).
- `origin_steering` (`account-load-balancer-pools-update-pool.origin_steering`; object, optional, nullable) — Configures origin steering for the pool. Controls how origins are selected for new sessions and traffic without session affinity.
  - `policy` (`account-load-balancer-pools-update-pool.origin_steering.policy`; string, optional) — The type of origin steering policy to use. - `"random"`: Select an origin randomly. - `"hash"`: Select an origin by computing a hash over the CF-Connecting-IP address. - `"least_outstanding_requests"`: Select an origin by taking into consideration origin weights, as well as each origin's number of outstanding requests. Origins with more pending requests are weighted proportionately less relative to others. - `"least_connections"`: Select an origin by taking into consideration origin weights, as well as each origin's number of open connections. Origins with more open connections are weighted proportionately less relative to others. Supported for HTTP/1 and HTTP/2 connections.
    - one of `"random"`, `"hash"`, `"least_outstanding_requests"`, `"least_connections"` · default: `"random"`

## Example request

```json
{
  "check_regions": [
    "WEU",
    "ENAM"
  ],
  "description": "Primary data center - Provider XYZ",
  "enabled": false,
  "health_sources": [
    "regional",
    "global"
  ],
  "latitude": 0,
  "load_shedding": {
    "default_percent": 100,
    "default_policy": "random",
    "mode": "dynamic",
    "scaling_factor": 0,
    "session_percent": 100,
    "session_policy": "hash",
    "target_load": 0
  },
  "longitude": 0,
  "minimum_origins": 1,
  "monitor": "string",
  "monitor_group": "string",
  "name": "primary-dc-1",
  "networks": [
    "cloudflare",
    "jdcloud"
  ],
  "notification_email": "someone@example.com,sometwo@example.com",
  "notification_filter": {
    "origin": {
      "disable": true
    },
    "pool": {
      "healthy": false
    }
  },
  "origin_steering": {
    "policy": "random"
  },
  "origins": [
    {
      "address": "0.0.0.0",
      "enabled": true,
      "flatten_cname": true,
      "header": {
        "Host": [
          "example.com"
        ]
      },
      "name": "app-server-1",
      "port": 0,
      "virtual_network_id": "a5624d4e-044a-4ff0-b3e1-e2465353d4b4",
      "weight": 0.6
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf load-balancers pools update <pool-id> \
    --name <name> \
    --origins <origins>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/load_balancers/pools/$POOL_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"primary-dc-1","origins":[{}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const pool = await client.loadBalancers.pools.update('17b5962d775c646f3f9725cbc7a53df4', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'primary-dc-1',
  origins: [{}],
});

console.log(pool.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
pool = client.load_balancers.pools.update(
    pool_id="17b5962d775c646f3f9725cbc7a53df4",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="primary-dc-1",
    origins=[{}],
)
print(pool.id)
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
  pool, err := client.LoadBalancers.Pools.Update(
    context.TODO(),
    "17b5962d775c646f3f9725cbc7a53df4",
    load_balancers.PoolUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Name: cloudflare.F("primary-dc-1"),
      Origins: cloudflare.F([]load_balancers.OriginParam{load_balancers.OriginParam{

      }}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", pool.ID)
}

```

### Terraform

```terraform
resource "cloudflare_load_balancer_pool" "example_load_balancer_pool" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "primary-dc-1"
  origins = [{
    address = "0.0.0.0"
    enabled = true
    flatten_cname = true
    header = {
      host = ["example.com"]
    }
    name = "app-server-1"
    port = 0
    virtual_network_id = "a5624d4e-044a-4ff0-b3e1-e2465353d4b4"
    weight = 0.6
  }]
  check_regions = ["WEU", "ENAM"]
  description = "Primary data center - Provider XYZ"
  enabled = false
  health_sources = ["regional", "global"]
  latitude = 0
  load_shedding = {
    default_percent = 0
    default_policy = "random"
    session_percent = 0
    session_policy = "hash"
  }
  longitude = 0
  minimum_origins = 0
  monitor = "monitor"
  monitor_group = "monitor_group"
  networks = ["cloudflare", "jdcloud"]
  notification_email = "someone@example.com,sometwo@example.com"
  notification_filter = {
    origin = {
      disable = true
      healthy = true
    }
    pool = {
      disable = true
      healthy = false
    }
  }
  origin_steering = {
    policy = "random"
  }
}

# Import an existing cloudflare_load_balancer_pool:
# terraform import cloudflare_load_balancer_pool.example '<account_id>/<pool_id>'
```

## Responses

### 200

Update Pool response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "check_regions": [
      "WEU",
      "ENAM"
    ],
    "created_on": "2014-01-01T05:20:00.12345Z",
    "description": "Primary data center - Provider XYZ",
    "disabled_at": "2019-08-24T14:15:22Z",
    "enabled": false,
    "health_sources": [
      "regional",
      "global"
    ],
    "id": "17b5962d775c646f3f9725cbc7a53df4",
    "latitude": 0,
    "load_shedding": {
      "default_percent": 100,
      "default_policy": "random",
      "mode": "dynamic",
      "scaling_factor": 0,
      "session_percent": 100,
      "session_policy": "hash",
      "target_load": 0
    },
    "longitude": 0,
    "minimum_origins": 1,
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "monitor": "string",
    "monitor_group": "string",
    "name": "primary-dc-1",
    "networks": [
      "cloudflare",
      "jdcloud"
    ],
    "notification_email": "someone@example.com,sometwo@example.com",
    "notification_filter": {
      "origin": {
        "disable": true
      },
      "pool": {
        "healthy": false
      }
    },
    "origin_steering": {
      "policy": "random"
    },
    "origins": [
      {
        "address": "0.0.0.0",
        "disabled_at": "2019-08-24T14:15:22Z",
        "enabled": true,
        "flatten_cname": true,
        "header": {
          "Host": [
            "example.com"
          ]
        },
        "name": "app-server-1",
        "port": 0,
        "virtual_network_id": "a5624d4e-044a-4ff0-b3e1-e2465353d4b4",
        "weight": 0.6
      }
    ]
  }
}
```

- `errors` (`account-load-balancer-pools-update-pool.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-pools-update-pool.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-pools-update-pool.response.200.errors.message`; string, required)
- `messages` (`account-load-balancer-pools-update-pool.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-pools-update-pool.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-pools-update-pool.response.200.messages.message`; string, required)
- `success` (`account-load-balancer-pools-update-pool.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-load-balancer-pools-update-pool.response.200.result`; object, required)
  - `check_regions` (`account-load-balancer-pools-update-pool.response.200.result.check_regions`; array of string, optional, nullable) — A list of regions from which to run health checks. Null means every Cloudflare data center.
    - one of `"WNAM"`, `"ENAM"`, `"WEU"`, `"EEU"`, `"NSAM"`, `"SSAM"`, `"OC"`, `"ME"`, `"NAF"`, `"SAF"`, `"SAS"`, `"SEAS"`, `"NEAS"`, `"CHINA"`, `"ALL_REGIONS"` · example: `["WEU","ENAM"]`
  - `created_on` (`account-load-balancer-pools-update-pool.response.200.result.created_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`account-load-balancer-pools-update-pool.response.200.result.description`; string, optional) — A human-readable description of the pool.
    - default: `""` · example: `"Primary data center - Provider XYZ"`
  - `disabled_at` (`account-load-balancer-pools-update-pool.response.200.result.disabled_at`; string, optional) — This field shows up only if the pool is disabled. This field is set with the time the pool was disabled at.
    - format: `date-time`
  - `enabled` (`account-load-balancer-pools-update-pool.response.200.result.enabled`; boolean, optional) — Whether to enable (the default) or disable this pool. Disabled pools will not receive traffic and are excluded from health checks. Disabling a pool will cause any load balancers using it to failover to the next pool (if any).
    - default: `true` · example: `false`
  - `health_sources` (`account-load-balancer-pools-update-pool.response.200.result.health_sources`; array of string, optional, nullable) — A list of health sources, ordered from highest to lowest priority, used to evaluate individual origin health and overall pool health. The load balancer uses the first source that has data and falls back to the next. Currently accepted values are null or the exact array ["regional", "global"]; any other combination is rejected. Null (the default) behaves like ["local", "global"]. ["regional", "global"] makes each region steer on its own health, falling back to the global decision when a region has no fresh data. Setting regional requires at least one region in check_regions.
    - one of `"local"`, `"regional"`, `"global"` · example: `["regional","global"]`
  - `id` (`account-load-balancer-pools-update-pool.response.200.result.id`; string, optional)
    - example: `"17b5962d775c646f3f9725cbc7a53df4"`
  - `latitude` (`account-load-balancer-pools-update-pool.response.200.result.latitude`; number, optional) — The latitude of the data center containing the origins used in this pool in decimal degrees. If this is set, longitude must also be set.
  - `load_shedding` (`account-load-balancer-pools-update-pool.response.200.result.load_shedding`; object, optional, nullable) — Configures load shedding policies and percentages for the pool. When mode is omitted, default_percent and session_percent set a fixed percentage of traffic to shed, and target_load and scaling_factor cannot be set. When mode is dynamic, traffic is shed based on load reported by the pool's origins, using target_load and scaling_factor. In that case default_percent and session_percent must be 0 or omitted, session_policy cannot be set, and default_policy must be random or omitted.
    - `default_percent` (`account-load-balancer-pools-update-pool.response.200.result.load_shedding.default_percent`; number, optional) — The percent of traffic to shed from the pool, according to the default policy. Applies to new sessions and traffic without session affinity. Must be 0 or omitted when mode is dynamic.
      - maximum: `100` · minimum: `0`
    - `default_policy` (`account-load-balancer-pools-update-pool.response.200.result.load_shedding.default_policy`; string, optional) — The default policy to use when load shedding. A random policy randomly sheds a given percent of requests. A hash policy computes a hash over the CF-Connecting-IP address and sheds all requests originating from a percent of IPs. When mode is dynamic, only random is supported.
      - one of `"random"`, `"hash"` · default: `"random"`
    - `mode` (`account-load-balancer-pools-update-pool.response.200.result.load_shedding.mode`; string, optional) — How the amount of traffic to shed is determined. Omit to shed a fixed percentage of traffic set by default_percent and session_percent. Set to dynamic to shed traffic automatically when the load reported by the pool's origins exceeds target_load. Dynamic load shedding only applies to new sessions and traffic without session affinity. Dynamic load shedding is currently in beta.
      - one of `"dynamic"`
    - `scaling_factor` (`account-load-balancer-pools-update-pool.response.200.result.load_shedding.scaling_factor`; number, optional) — Controls how aggressively traffic is shed once the pool load exceeds target_load. Higher values shed more traffic for the same amount of excess load. Must be greater than 0. Required when mode is dynamic, and cannot be set otherwise.
      - minimum: `0`
    - `session_percent` (`account-load-balancer-pools-update-pool.response.200.result.load_shedding.session_percent`; number, optional) — The percent of existing sessions to shed from the pool, according to the session policy. Must be 0 or omitted when mode is dynamic.
      - maximum: `100` · minimum: `0`
    - `session_policy` (`account-load-balancer-pools-update-pool.response.200.result.load_shedding.session_policy`; string, optional) — Only the hash policy is supported for existing sessions (to avoid exponential decay). If omitted, hash is used when session_percent is greater than 0. Cannot be set when mode is dynamic.
      - one of `"hash"`
    - `target_load` (`account-load-balancer-pools-update-pool.response.200.result.load_shedding.target_load`; number, optional) — The load threshold for the pool. Only used in dynamic mode, and cannot be set otherwise. Defaults to 0 if omitted, which sheds traffic as soon as the pool load is above 0, so set it explicitly. Origins report their load as a non-negative number in the CF-Origin-Load-Factor header of their responses to HTTP and HTTPS health monitor requests. Cloudflare smooths these values over time into a pool load and starts shedding traffic when the pool load exceeds target_load. Use the same units your origins report in the header.
      - minimum: `0`
  - `longitude` (`account-load-balancer-pools-update-pool.response.200.result.longitude`; number, optional) — The longitude of the data center containing the origins used in this pool in decimal degrees. If this is set, latitude must also be set.
  - `minimum_origins` (`account-load-balancer-pools-update-pool.response.200.result.minimum_origins`; integer, optional) — The minimum number of origins that must be healthy for this pool to serve traffic. If the number of healthy origins falls below this number, the pool will be marked unhealthy and will failover to the next available pool.
    - default: `1`
  - `modified_on` (`account-load-balancer-pools-update-pool.response.200.result.modified_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `monitor` (`account-load-balancer-pools-update-pool.response.200.result.monitor`; string, optional) — The ID of the Monitor to use for checking the health of origins within this pool.
  - `monitor_group` (`account-load-balancer-pools-update-pool.response.200.result.monitor_group`; string, optional) — The ID of the Monitor Group to use for checking the health of origins within this pool.
  - `name` (`account-load-balancer-pools-update-pool.response.200.result.name`; string, optional) — A short name (tag) for the pool. Only alphanumeric characters, hyphens, and underscores are allowed.
    - example: `"primary-dc-1"`
  - `networks` (`account-load-balancer-pools-update-pool.response.200.result.networks`; array of string, optional) — List of networks where Load Balancer or Pool is enabled.
    - example: `["cloudflare","jdcloud"]`
  - `notification_email` (`account-load-balancer-pools-update-pool.response.200.result.notification_email`; string, optional) — This field is now deprecated. It has been moved to Cloudflare's Centralized Notification service https://developers.cloudflare.com/fundamentals/notifications/. The email address to send health status notifications to. This can be an individual mailbox or a mailing list. Multiple emails can be supplied as a comma delimited list.
    - default: `""` · example: `"someone@example.com,sometwo@example.com"`
  - `notification_filter` (`account-load-balancer-pools-update-pool.response.200.result.notification_filter`; object, optional, nullable) — Filter pool and origin health notifications by resource type or health status. Use null to reset.
    - example: `{"origin":{"disable":true},"pool":{"healthy":false}}`
    - `origin` (`account-load-balancer-pools-update-pool.response.200.result.notification_filter.origin`; object, optional, nullable) — Filter options for a particular resource type (pool or origin). Use null to reset.
      - `disable` (`account-load-balancer-pools-update-pool.response.200.result.notification_filter.origin.disable`; boolean, optional, nullable) — If set true, disable notifications for this type of resource (pool or origin).
        - default: `false`
      - `healthy` (`account-load-balancer-pools-update-pool.response.200.result.notification_filter.origin.healthy`; boolean, optional, nullable) — If present, send notifications only for this health status (e.g. false for only DOWN events). Use null to reset (all events).
    - `pool` (`account-load-balancer-pools-update-pool.response.200.result.notification_filter.pool`; object, optional, nullable) — Filter options for a particular resource type (pool or origin). Use null to reset.
      - `disable` (`account-load-balancer-pools-update-pool.response.200.result.notification_filter.pool.disable`; boolean, optional, nullable) — If set true, disable notifications for this type of resource (pool or origin).
        - default: `false`
      - `healthy` (`account-load-balancer-pools-update-pool.response.200.result.notification_filter.pool.healthy`; boolean, optional, nullable) — If present, send notifications only for this health status (e.g. false for only DOWN events). Use null to reset (all events).
  - `origin_steering` (`account-load-balancer-pools-update-pool.response.200.result.origin_steering`; object, optional, nullable) — Configures origin steering for the pool. Controls how origins are selected for new sessions and traffic without session affinity.
    - `policy` (`account-load-balancer-pools-update-pool.response.200.result.origin_steering.policy`; string, optional) — The type of origin steering policy to use. - `"random"`: Select an origin randomly. - `"hash"`: Select an origin by computing a hash over the CF-Connecting-IP address. - `"least_outstanding_requests"`: Select an origin by taking into consideration origin weights, as well as each origin's number of outstanding requests. Origins with more pending requests are weighted proportionately less relative to others. - `"least_connections"`: Select an origin by taking into consideration origin weights, as well as each origin's number of open connections. Origins with more open connections are weighted proportionately less relative to others. Supported for HTTP/1 and HTTP/2 connections.
      - one of `"random"`, `"hash"`, `"least_outstanding_requests"`, `"least_connections"` · default: `"random"`
  - `origins` (`account-load-balancer-pools-update-pool.response.200.result.origins`; array of object, optional) — The list of origins within this pool. Traffic directed at this pool is balanced across all currently healthy origins, provided the pool itself is healthy.
    - `address` (`account-load-balancer-pools-update-pool.response.200.result.origins.address`; string, optional) — The IP address (IPv4 or IPv6) of the origin, or its publicly addressable hostname. Hostnames entered here should resolve directly to the origin, and not be a hostname proxied by Cloudflare. To set an internal/reserved address, virtual_network_id must also be set.
      - example: `"0.0.0.0"`
    - `disabled_at` (`account-load-balancer-pools-update-pool.response.200.result.origins.disabled_at`; string, optional) — This field shows up only if the origin is disabled. This field is set with the time the origin was disabled.
      - format: `date-time`
    - `enabled` (`account-load-balancer-pools-update-pool.response.200.result.origins.enabled`; boolean, optional) — Whether to enable (the default) this origin within the pool. Disabled origins will not receive traffic and are excluded from health checks. The origin will only be disabled for the current pool.
      - default: `true` · example: `true`
    - `flatten_cname` (`account-load-balancer-pools-update-pool.response.200.result.origins.flatten_cname`; boolean, optional) — Whether to flatten CNAME records for this origin, resolving them to A/AAAA records before returning to the client. When true (the default), the director resolves CNAME addresses to their underlying A/AAAA records. When false, the origin address is returned as a raw CNAME record without resolution. This setting mirrors the DNS API record flatten_cname setting.
      - default: `true`
    - `header` (`account-load-balancer-pools-update-pool.response.200.result.origins.header`; object, optional) — The request header is used to pass additional information with an HTTP request. Currently supported header is 'Host'.
      - `Host` (`account-load-balancer-pools-update-pool.response.200.result.origins.header.Host`; array of string, optional) — The 'Host' header allows to override the hostname set in the HTTP request. Current support is 1 'Host' header override per origin.
    - `name` (`account-load-balancer-pools-update-pool.response.200.result.origins.name`; string, optional) — A human-identifiable name for the origin.
      - example: `"app-server-1"`
    - `port` (`account-load-balancer-pools-update-pool.response.200.result.origins.port`; integer, optional) — The port for upstream connections. A value of 0 means the default port for the protocol will be used.
      - default: `0`
    - `virtual_network_id` (`account-load-balancer-pools-update-pool.response.200.result.origins.virtual_network_id`; string, optional) — The virtual network subnet ID the origin belongs in. Virtual network must also belong to the account.
      - example: `"a5624d4e-044a-4ff0-b3e1-e2465353d4b4"`
    - `weight` (`account-load-balancer-pools-update-pool.response.200.result.origins.weight`; number, optional) — The weight of this origin relative to other origins in the pool. Based on the configured weight the total traffic is distributed among origins within the pool. - `origin_steering.policy="least_outstanding_requests"`: Use weight to scale the origin's outstanding requests. - `origin_steering.policy="least_connections"`: Use weight to scale the origin's open connections.
      - maximum: `1` · minimum: `0` · default: `1` · example: `0.6`

### 4XX

Update Pool response failure.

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

- `errors` (`account-load-balancer-pools-update-pool.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancer-pools-update-pool.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancer-pools-update-pool.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancer-pools-update-pool.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/pools/methods/update/index.md
