---
title: "Pool Health Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Pool Health Details

Path: API Reference › Load Balancers › Pools › Health

`GET /accounts/{account_id}/load_balancers/pools/{pool_id}/health`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/load_balancers/pools/{pool_id}/health`

Fetch the latest pool health status for a single pool.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `pool_id` (`account-load-balancer-pools-pool-health-details.path.pool_id`; string, required)
  - example: `"17b5962d775c646f3f9725cbc7a53df4"`
- `account_id` (`account-load-balancer-pools-pool-health-details.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf load-balancers pools health get <pool-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/load_balancers/pools/$POOL_ID/health \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const health = await client.loadBalancers.pools.health.get('17b5962d775c646f3f9725cbc7a53df4', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(health.pool_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
health = client.load_balancers.pools.health.get(
    pool_id="17b5962d775c646f3f9725cbc7a53df4",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(health.pool_id)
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
  health, err := client.LoadBalancers.Pools.Health.Get(
    context.TODO(),
    "17b5962d775c646f3f9725cbc7a53df4",
    load_balancers.PoolHealthGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", health.PoolID)
}

```

## Responses

### 200

Pool Health Details response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "pool_id": "17b5962d775c646f3f9725cbc7a53df4",
    "pop_health": {
      "Amsterdam, NL": {
        "healthy": true,
        "origins": [
          {
            "2001:DB8::5": {
              "failure_reason": "No failures",
              "healthy": true,
              "response_code": 401,
              "rtt": "12.1ms"
            }
          }
        ]
      }
    }
  }
}
```

- `errors` (`account-load-balancer-pools-pool-health-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-pools-pool-health-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-pools-pool-health-details.response.200.errors.message`; string, required)
- `messages` (`account-load-balancer-pools-pool-health-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-pools-pool-health-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-pools-pool-health-details.response.200.messages.message`; string, required)
- `success` (`account-load-balancer-pools-pool-health-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-load-balancer-pools-pool-health-details.response.200.result`; object, required) — A list of regions from which to run health checks. Null means every Cloudflare data center.
  - example: `{"pool_id":"17b5962d775c646f3f9725cbc7a53df4","pop_health":{"Amsterdam, NL":{"healthy":true,"origins":[{"2001:DB8::5":{"failure_reason":"No failures","healthy":true,"response_code":401,"rtt":"12.1ms"}}]}}}`
  - `pool_id` (`account-load-balancer-pools-pool-health-details.response.200.result.pool_id`; string, optional) — Pool ID.
    - example: `"17b5962d775c646f3f9725cbc7a53df4"`
  - `pop_health` (`account-load-balancer-pools-pool-health-details.response.200.result.pop_health`; object, optional) — List of regions and associated health status.
    - `healthy` (`account-load-balancer-pools-pool-health-details.response.200.result.pop_health.healthy`; boolean, optional) — Whether health check in region is healthy.
      - example: `true`
    - `origins` (`account-load-balancer-pools-pool-health-details.response.200.result.pop_health.origins`; array of object, optional)
      - `ip` (`account-load-balancer-pools-pool-health-details.response.200.result.pop_health.origins.ip`; object, optional)
        - `failure_reason` (`account-load-balancer-pools-pool-health-details.response.200.result.pop_health.origins.ip.failure_reason`; string, optional) — Failure reason.
          - example: `"No failure reasons"`
        - `healthy` (`account-load-balancer-pools-pool-health-details.response.200.result.pop_health.origins.ip.healthy`; boolean, optional) — Origin health status.
          - example: `true`
        - `response_code` (`account-load-balancer-pools-pool-health-details.response.200.result.pop_health.origins.ip.response_code`; number, optional) — Response code from origin health check.
          - example: `200`
        - `rtt` (`account-load-balancer-pools-pool-health-details.response.200.result.pop_health.origins.ip.rtt`; string, optional) — Origin RTT (Round Trip Time) response.
          - example: `"201.5ms"`

### 4XX

Pool Health Details response failure.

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

- `errors` (`account-load-balancer-pools-pool-health-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancer-pools-pool-health-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancer-pools-pool-health-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancer-pools-pool-health-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/pools/health/methods/get/index.md
