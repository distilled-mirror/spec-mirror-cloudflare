---
title: "Delete Pool"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Pool

Path: API Reference › Load Balancers › Pools

`DELETE /accounts/{account_id}/load_balancers/pools/{pool_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/load_balancers/pools/{pool_id}`

Delete a configured pool.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `pool_id` (`account-load-balancer-pools-delete-pool.path.pool_id`; string, required)
  - example: `"17b5962d775c646f3f9725cbc7a53df4"`
- `account_id` (`account-load-balancer-pools-delete-pool.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf load-balancers pools delete <pool-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/load_balancers/pools/$POOL_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const pool = await client.loadBalancers.pools.delete('17b5962d775c646f3f9725cbc7a53df4', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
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
pool = client.load_balancers.pools.delete(
    pool_id="17b5962d775c646f3f9725cbc7a53df4",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  pool, err := client.LoadBalancers.Pools.Delete(
    context.TODO(),
    "17b5962d775c646f3f9725cbc7a53df4",
    load_balancers.PoolDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

Delete Pool response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "17b5962d775c646f3f9725cbc7a53df4"
  }
}
```

- `errors` (`account-load-balancer-pools-delete-pool.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-pools-delete-pool.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-pools-delete-pool.response.200.errors.message`; string, required)
- `messages` (`account-load-balancer-pools-delete-pool.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-pools-delete-pool.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-pools-delete-pool.response.200.messages.message`; string, required)
- `success` (`account-load-balancer-pools-delete-pool.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-load-balancer-pools-delete-pool.response.200.result`; object, required)
  - `id` (`account-load-balancer-pools-delete-pool.response.200.result.id`; string, optional)
    - example: `"17b5962d775c646f3f9725cbc7a53df4"`

### 4XX

Delete Pool response failure.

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

- `errors` (`account-load-balancer-pools-delete-pool.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancer-pools-delete-pool.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancer-pools-delete-pool.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancer-pools-delete-pool.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/pools/methods/delete/index.md
