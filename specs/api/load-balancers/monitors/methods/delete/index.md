---
title: "Delete Monitor"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Monitor

Path: API Reference › Load Balancers › Monitors

`DELETE /accounts/{account_id}/load_balancers/monitors/{monitor_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/load_balancers/monitors/{monitor_id}`

Delete a configured monitor.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `monitor_id` (`account-load-balancer-monitors-delete-monitor.path.monitor_id`; string, required)
  - example: `"f1aba936b94213e5b8dca0c0dbf1f9cc"`
- `account_id` (`account-load-balancer-monitors-delete-monitor.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf load-balancers monitors delete <monitor-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/load_balancers/monitors/$MONITOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const monitor = await client.loadBalancers.monitors.delete('f1aba936b94213e5b8dca0c0dbf1f9cc', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(monitor.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
monitor = client.load_balancers.monitors.delete(
    monitor_id="f1aba936b94213e5b8dca0c0dbf1f9cc",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(monitor.id)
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
  monitor, err := client.LoadBalancers.Monitors.Delete(
    context.TODO(),
    "f1aba936b94213e5b8dca0c0dbf1f9cc",
    load_balancers.MonitorDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", monitor.ID)
}

```

### Terraform

```terraform
resource "cloudflare_load_balancer_monitor" "example_load_balancer_monitor" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  allow_insecure = true
  consecutive_down = 0
  consecutive_up = 0
  description = "Login page monitor"
  expected_body = "alive"
  expected_codes = "2xx"
  follow_redirects = true
  header = {
    Host = ["example.com"]
    X-App-ID = ["abc123"]
  }
  interval = 0
  method = "GET"
  path = "/health"
  port = 0
  probe_zone = "example.com"
  retries = 0
  timeout = 0
  type = "https"
}

# Import an existing cloudflare_load_balancer_monitor:
# terraform import cloudflare_load_balancer_monitor.example '<account_id>/<monitor_id>'
```

## Responses

### 200

Delete Monitor response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f1aba936b94213e5b8dca0c0dbf1f9cc"
  }
}
```

- `errors` (`account-load-balancer-monitors-delete-monitor.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-monitors-delete-monitor.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-monitors-delete-monitor.response.200.errors.message`; string, required)
- `messages` (`account-load-balancer-monitors-delete-monitor.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-monitors-delete-monitor.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-monitors-delete-monitor.response.200.messages.message`; string, required)
- `success` (`account-load-balancer-monitors-delete-monitor.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-load-balancer-monitors-delete-monitor.response.200.result`; object, required)
  - `id` (`account-load-balancer-monitors-delete-monitor.response.200.result.id`; string, optional)
    - example: `"f1aba936b94213e5b8dca0c0dbf1f9cc"`

### 4XX

Delete Monitor response failure.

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

- `errors` (`account-load-balancer-monitors-delete-monitor.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancer-monitors-delete-monitor.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancer-monitors-delete-monitor.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancer-monitors-delete-monitor.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/monitors/methods/delete/index.md
