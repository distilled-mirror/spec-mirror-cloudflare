---
title: "Delete account or zone Load Balancer"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete account or zone Load Balancer

Path: API Reference › Load Balancers › Account

`DELETE /{account_or_zone}/{account_or_zone_id}/load_balancers/{load_balancer_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/load_balancers/{load_balancer_id}`

Delete a configured account or zone-scoped load balancer.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`account-load-balancers-delete-account-load-balancer.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`account-load-balancers-delete-account-load-balancer.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `load_balancer_id` (`account-load-balancers-delete-account-load-balancer.path.load_balancer_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf load-balancers account delete <load-balancer-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/load_balancers/$LOAD_BALANCER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const loadBalancer = await client.loadBalancers.delete('699d98642c564d2e855e9661899b7252', {
  account_id: 'account_id',
});

console.log(loadBalancer.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
load_balancer = client.load_balancers.delete(
    load_balancer_id="699d98642c564d2e855e9661899b7252",
    account_id="account_id",
)
print(load_balancer.id)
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
  loadBalancer, err := client.LoadBalancers.Delete(
    context.TODO(),
    "699d98642c564d2e855e9661899b7252",
    load_balancers.LoadBalancerDeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", loadBalancer.ID)
}

```

### Terraform

```terraform
resource "cloudflare_load_balancer" "example_load_balancer" {
  default_pools = ["17b5962d775c646f3f9725cbc7a53df4", "9290f38c5d07c2e2f4df57b1f61d4196", "00920f38ce07c2e2f4df50b1f61d4194"]
  fallback_pool = "fallback_pool"
  name = "www.example.com"
  zone_id = "zone_id"
  adaptive_routing = {
    failover_across_pools = true
  }
  country_pools = {
    GB = ["abd90f38ced07c2e2f4df50b1f61d4194"]
    US = ["de90f38ced07c2e2f4df50b1f61d4194", "00920f38ce07c2e2f4df50b1f61d4194"]
  }
  description = "Load Balancer for www.example.com"
  enabled = true
  location_strategy = {
    mode = "resolver_ip"
    prefer_ecs = "always"
  }
  networks = ["cloudflare", "jdcloud"]
  pool_sets = [{
    disabled = true
    fixed_response = {
      content_type = "application/json"
      location = "www.example.com"
      message_body = "Testing Hello"
      status_code = 0
    }
    match = {
      default = true
      topology = {
        countries = ["string"]
        pops = ["string"]
        regions = ["WNAM"]
      }
    }
    name = "wnam-primary"
    overrides = {
      fallback_pool = "9290f38c5d07c2e2f4df57b1f61d4196"
      pool_default_weight = 0.2
      pool_weights = {
        "9290f38c5d07c2e2f4df57b1f61d4196" = 0.5
        de90f38ced07c2e2f4df50b1f61d4194 = 0.3
      }
      pools = ["17b5962d775c646f3f9725cbc7a53df4"]
      steering_policy = "random"
    }
  }]
  pop_pools = {
    LAX = ["de90f38ced07c2e2f4df50b1f61d4194", "9290f38c5d07c2e2f4df57b1f61d4196"]
    LHR = ["abd90f38ced07c2e2f4df50b1f61d4194", "f9138c5d07c2e2f4df57b1f61d4196"]
    SJC = ["00920f38ce07c2e2f4df50b1f61d4194"]
  }
  proxied = true
  random_steering = {
    default_weight = 0.2
    pool_weights = {
      "9290f38c5d07c2e2f4df57b1f61d4196" = 0.5
      de90f38ced07c2e2f4df50b1f61d4194 = 0.3
    }
  }
  region_pools = {
    ENAM = ["00920f38ce07c2e2f4df50b1f61d4194"]
    WNAM = ["de90f38ced07c2e2f4df50b1f61d4194", "9290f38c5d07c2e2f4df57b1f61d4196"]
  }
  rules = [{
    condition = "http.request.uri.path contains \"/testing\""
    disabled = true
    fixed_response = {
      content_type = "application/json"
      location = "www.example.com"
      message_body = "Testing Hello"
      status_code = 0
    }
    name = "route the path /testing to testing datacenter."
    overrides = {
      adaptive_routing = {
        failover_across_pools = true
      }
      country_pools = {
        GB = ["abd90f38ced07c2e2f4df50b1f61d4194"]
        US = ["de90f38ced07c2e2f4df50b1f61d4194", "00920f38ce07c2e2f4df50b1f61d4194"]
      }
      default_pools = ["17b5962d775c646f3f9725cbc7a53df4", "9290f38c5d07c2e2f4df57b1f61d4196", "00920f38ce07c2e2f4df50b1f61d4194"]
      fallback_pool = "fallback_pool"
      location_strategy = {
        mode = "resolver_ip"
        prefer_ecs = "always"
      }
      pool_default_weight = 0.2
      pool_weights = {
        "9290f38c5d07c2e2f4df57b1f61d4196" = 0.5
        de90f38ced07c2e2f4df50b1f61d4194 = 0.3
      }
      pools = ["17b5962d775c646f3f9725cbc7a53df4"]
      pop_pools = {
        LAX = ["de90f38ced07c2e2f4df50b1f61d4194", "9290f38c5d07c2e2f4df57b1f61d4196"]
        LHR = ["abd90f38ced07c2e2f4df50b1f61d4194", "f9138c5d07c2e2f4df57b1f61d4196"]
        SJC = ["00920f38ce07c2e2f4df50b1f61d4194"]
      }
      random_steering = {
        default_weight = 0.2
        pool_weights = {
          "9290f38c5d07c2e2f4df57b1f61d4196" = 0.5
          de90f38ced07c2e2f4df50b1f61d4194 = 0.3
        }
      }
      region_pools = {
        ENAM = ["00920f38ce07c2e2f4df50b1f61d4194"]
        WNAM = ["de90f38ced07c2e2f4df50b1f61d4194", "9290f38c5d07c2e2f4df57b1f61d4196"]
      }
      session_affinity = "cookie"
      session_affinity_attributes = {
        drain_duration = 100
        headers = ["x"]
        require_all_headers = true
        samesite = "Auto"
        secure = "Auto"
        zero_downtime_failover = "sticky"
      }
      session_affinity_ttl = 1800
      steering_policy = "dynamic_latency"
      ttl = 30
    }
    priority = 0
    terminates = true
  }]
  session_affinity = "cookie"
  session_affinity_attributes = {
    drain_duration = 100
    headers = ["x"]
    require_all_headers = true
    samesite = "Auto"
    secure = "Auto"
    zero_downtime_failover = "sticky"
  }
  session_affinity_ttl = 1800
  steering_policy = "dynamic_latency"
  ttl = 30
}

# Import an existing cloudflare_load_balancer:
# terraform import cloudflare_load_balancer.example '<zone_id>/<load_balancer_id>'
```

## Responses

### 200

Delete account or zone Load Balancer response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "699d98642c564d2e855e9661899b7252"
  }
}
```

- `errors` (`account-load-balancers-delete-account-load-balancer.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancers-delete-account-load-balancer.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancers-delete-account-load-balancer.response.200.errors.message`; string, required)
- `messages` (`account-load-balancers-delete-account-load-balancer.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancers-delete-account-load-balancer.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancers-delete-account-load-balancer.response.200.messages.message`; string, required)
- `success` (`account-load-balancers-delete-account-load-balancer.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-load-balancers-delete-account-load-balancer.response.200.result`; object, required)
  - `id` (`account-load-balancers-delete-account-load-balancer.response.200.result.id`; string, optional)
    - example: `"699d98642c564d2e855e9661899b7252"`

### 4XX

Delete account or zone Load Balancer response failure.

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

- `errors` (`account-load-balancers-delete-account-load-balancer.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancers-delete-account-load-balancer.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancers-delete-account-load-balancer.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancers-delete-account-load-balancer.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/account/methods/delete/index.md
