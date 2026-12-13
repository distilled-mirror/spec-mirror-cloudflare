---
title: "Preview Monitor"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Preview Monitor

Path: API Reference › Load Balancers › Monitors › Previews

`POST /accounts/{account_id}/load_balancers/monitors/{monitor_id}/preview`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/load_balancers/monitors/{monitor_id}/preview`

Preview pools using the specified monitor with provided monitor details. The returned preview_id can be used in the preview endpoint to retrieve the results.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `monitor_id` (`account-load-balancer-monitors-preview-monitor.path.monitor_id`; string, required)
  - example: `"f1aba936b94213e5b8dca0c0dbf1f9cc"`
- `account_id` (`account-load-balancer-monitors-preview-monitor.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `allow_insecure` (`account-load-balancer-monitors-preview-monitor.allow_insecure`; boolean, optional) — Do not validate the certificate when monitor use HTTPS. This parameter is currently only valid for HTTP and HTTPS monitors.
  - default: `false` · example: `true`
- `consecutive_down` (`account-load-balancer-monitors-preview-monitor.consecutive_down`; integer, optional) — To be marked unhealthy the monitored origin must fail this healthcheck N consecutive times.
- `consecutive_up` (`account-load-balancer-monitors-preview-monitor.consecutive_up`; integer, optional) — To be marked healthy the monitored origin must pass this healthcheck N consecutive times.
- `description` (`account-load-balancer-monitors-preview-monitor.description`; string, optional) — Object description.
  - default: `""` · example: `"Login page monitor"`
- `expected_body` (`account-load-balancer-monitors-preview-monitor.expected_body`; string, optional) — A case-insensitive sub-string to look for in the response body. If this string is not found, the origin will be marked as unhealthy. This parameter is only valid for HTTP and HTTPS monitors.
  - default: `""` · example: `"alive"`
- `expected_codes` (`account-load-balancer-monitors-preview-monitor.expected_codes`; string, optional) — The expected HTTP response code or code range of the health check. This parameter is only valid for HTTP and HTTPS monitors.
  - default: `""` · example: `"2xx"`
- `follow_redirects` (`account-load-balancer-monitors-preview-monitor.follow_redirects`; boolean, optional) — Follow redirects if returned by the origin. This parameter is only valid for HTTP and HTTPS monitors.
  - default: `false` · example: `true`
- `header` (`account-load-balancer-monitors-preview-monitor.header`; map of array\<string\>, optional) — The HTTP request headers to send in the health check. It is recommended you set a Host header by default. The User-Agent header cannot be overridden. This parameter is only valid for HTTP and HTTPS monitors.
  - example: `{"Host":["example.com"],"X-App-ID":["abc123"]}`
- `interval` (`account-load-balancer-monitors-preview-monitor.interval`; integer, optional) — The interval between each health check. Shorter intervals may improve failover time, but will increase load on the origins as we check from multiple locations.
  - default: `60`
- `method` (`account-load-balancer-monitors-preview-monitor.method`; string, optional) — The method to use for the health check. This defaults to 'GET' for HTTP/HTTPS based checks and 'connection_established' for TCP based health checks.
  - example: `"GET"`
- `path` (`account-load-balancer-monitors-preview-monitor.path`; string, optional) — The endpoint path you want to conduct a health check against. This parameter is only valid for HTTP and HTTPS monitors.
  - example: `"/health"`
- `port` (`account-load-balancer-monitors-preview-monitor.port`; integer, optional, nullable) — The port number to connect to for the health check. Required for TCP, UDP, and SMTP checks. HTTP and HTTPS checks should only define the port when using a non-standard port (HTTP: default 80, HTTPS: default 443).
- `probe_zone` (`account-load-balancer-monitors-preview-monitor.probe_zone`; string, optional) — Assign this monitor to emulate the specified zone while probing. This parameter is only valid for HTTP and HTTPS monitors.
  - default: `""` · example: `"example.com"`
- `retries` (`account-load-balancer-monitors-preview-monitor.retries`; integer, optional) — The number of retries to attempt in case of a timeout before marking the origin as unhealthy. Retries are attempted immediately.
  - default: `2`
- `timeout` (`account-load-balancer-monitors-preview-monitor.timeout`; integer, optional) — The timeout (in seconds) before marking the health check as failed.
  - default: `5`
- `type` (`account-load-balancer-monitors-preview-monitor.type`; string, optional) — The protocol to use for the health check. Currently supported protocols are 'HTTP','HTTPS', 'TCP', 'ICMP-PING', 'UDP-ICMP', and 'SMTP'.
  - one of `"http"`, `"https"`, `"tcp"`, `"udp_icmp"`, `"icmp_ping"`, `"smtp"` · default: `"http"` · example: `"https"`

## Example request

```json
{
  "allow_insecure": true,
  "consecutive_down": 0,
  "consecutive_up": 0,
  "description": "Login page monitor",
  "expected_body": "alive",
  "expected_codes": "2xx",
  "follow_redirects": true,
  "header": {
    "Host": [
      "example.com"
    ],
    "X-App-ID": [
      "abc123"
    ]
  },
  "interval": 60,
  "method": "GET",
  "path": "/health",
  "port": 0,
  "probe_zone": "example.com",
  "retries": 2,
  "timeout": 5,
  "type": "https"
}
```

## Code samples

### cf CLI

```cf
cf load-balancers monitors previews create <monitor-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/load_balancers/monitors/$MONITOR_ID/preview \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"allow_insecure":true,"description":"Login page monitor","expected_body":"alive","expected_codes":"2xx","follow_redirects":true,"header":{"Host":["example.com"],"X-App-ID":["abc123"]},"method":"GET","path":"/health","probe_zone":"example.com","type":"https"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const preview = await client.loadBalancers.monitors.previews.create(
  'f1aba936b94213e5b8dca0c0dbf1f9cc',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(preview.preview_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
preview = client.load_balancers.monitors.previews.create(
    monitor_id="f1aba936b94213e5b8dca0c0dbf1f9cc",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(preview.preview_id)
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
  preview, err := client.LoadBalancers.Monitors.Previews.New(
    context.TODO(),
    "f1aba936b94213e5b8dca0c0dbf1f9cc",
    load_balancers.MonitorPreviewNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", preview.PreviewID)
}

```

## Responses

### 200

Preview Monitor response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "pools": {
      "abwlnp5jbqn45ecgxd03erbgtxtqai0d": "WNAM Datacenter",
      "ve8h9lrcip5n5bbga9yqmdws28ay5d0l": "EEU Datacenter"
    },
    "preview_id": "f1aba936b94213e5b8dca0c0dbf1f9cc"
  }
}
```

- `errors` (`account-load-balancer-monitors-preview-monitor.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-monitors-preview-monitor.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-monitors-preview-monitor.response.200.errors.message`; string, required)
- `messages` (`account-load-balancer-monitors-preview-monitor.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-monitors-preview-monitor.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-monitors-preview-monitor.response.200.messages.message`; string, required)
- `success` (`account-load-balancer-monitors-preview-monitor.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-load-balancer-monitors-preview-monitor.response.200.result`; object, required)
  - `pools` (`account-load-balancer-monitors-preview-monitor.response.200.result.pools`; map of string, optional) — Monitored pool IDs mapped to their respective names.
    - example: `{"abwlnp5jbqn45ecgxd03erbgtxtqai0d":"WNAM Datacenter","ve8h9lrcip5n5bbga9yqmdws28ay5d0l":"EEU Datacenter"}`
  - `preview_id` (`account-load-balancer-monitors-preview-monitor.response.200.result.preview_id`; string, optional)
    - example: `"f1aba936b94213e5b8dca0c0dbf1f9cc"`

### 4XX

Preview Monitor response failure.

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

- `errors` (`account-load-balancer-monitors-preview-monitor.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancer-monitors-preview-monitor.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancer-monitors-preview-monitor.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancer-monitors-preview-monitor.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/monitors/previews/methods/create/index.md
