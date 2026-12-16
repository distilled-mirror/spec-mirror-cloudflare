---
title: "List Monitors"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Monitors

Path: API Reference › Load Balancers › Monitors

`GET /accounts/{account_id}/load_balancers/monitors`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/load_balancers/monitors`

List configured monitors for an account.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-load-balancer-monitors-list-monitors.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`account-load-balancer-monitors-list-monitors.query.page`; integer, optional) — Page number, starting at 1. Defaults to 1 when pagination is requested. Ignored when a nonzero offset is provided. Omit all pagination parameters to return all records.
  - minimum: `1`
- `per_page` (`account-load-balancer-monitors-list-monitors.query.per_page`; integer, optional) — Maximum number of records per page. Must be 1 or a multiple of 5, up to 1000. Defaults to 25 when pagination is requested and neither per_page nor limit is provided. Takes precedence over limit. Omit all pagination parameters to return all records.
  - maximum: `1000` · minimum: `1`
- `limit` (`account-load-balancer-monitors-list-monitors.query.limit`; integer, optional) — Alias for per_page. Must be 1 or a multiple of 5, up to 1000. Defaults to 25 when pagination is requested and neither per_page nor limit is provided. Ignored when per_page is provided. Omit all pagination parameters to return all records.
  - maximum: `1000` · minimum: `1`
- `offset` (`account-load-balancer-monitors-list-monitors.query.offset`; integer, optional) — Number of records to skip. Must be zero or a multiple of the effective page size (per_page or limit). Defaults to zero when pagination is requested. A nonzero value takes precedence over page. Omit all pagination parameters to return all records.
  - minimum: `0`

## Code samples

### cf CLI

```cf
cf load-balancers monitors list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/load_balancers/monitors \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const monitor of client.loadBalancers.monitors.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(monitor.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.load_balancers.monitors.list(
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
  page, err := client.LoadBalancers.Monitors.List(context.TODO(), load_balancers.MonitorListParams{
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
data "cloudflare_load_balancer_monitors" "example_load_balancer_monitors" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List Monitors response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 20,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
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
      "type": "https",
      "created_on": "2014-01-01T05:20:00.12345Z",
      "id": "f1aba936b94213e5b8dca0c0dbf1f9cc",
      "modified_on": "2014-01-01T05:20:00.12345Z"
    }
  ]
}
```

- `errors` (`account-load-balancer-monitors-list-monitors.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-monitors-list-monitors.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-monitors-list-monitors.response.200.errors.message`; string, required)
- `messages` (`account-load-balancer-monitors-list-monitors.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-load-balancer-monitors-list-monitors.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-load-balancer-monitors-list-monitors.response.200.messages.message`; string, required)
- `success` (`account-load-balancer-monitors-list-monitors.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`account-load-balancer-monitors-list-monitors.response.200.result_info`; object, required)
  - `count` (`account-load-balancer-monitors-list-monitors.response.200.result_info.count`; number, optional) — Total number of results on the current page.
    - example: `20`
  - `page` (`account-load-balancer-monitors-list-monitors.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`account-load-balancer-monitors-list-monitors.response.200.result_info.per_page`; number, optional) — Number of results per page.
    - example: `20`
  - `total_count` (`account-load-balancer-monitors-list-monitors.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`account-load-balancer-monitors-list-monitors.response.200.result_info.total_pages`; number, optional) — Total number of pages available.
    - example: `100`
- `result` (`account-load-balancer-monitors-list-monitors.response.200.result`; array of unknown, required)
  - `allow_insecure` (`account-load-balancer-monitors-list-monitors.response.200.result.allow_insecure`; boolean, optional) — Do not validate the certificate when monitor use HTTPS. This parameter is currently only valid for HTTP and HTTPS monitors.
    - default: `false` · example: `true`
  - `consecutive_down` (`account-load-balancer-monitors-list-monitors.response.200.result.consecutive_down`; integer, optional) — To be marked unhealthy the monitored origin must fail this healthcheck N consecutive times.
  - `consecutive_up` (`account-load-balancer-monitors-list-monitors.response.200.result.consecutive_up`; integer, optional) — To be marked healthy the monitored origin must pass this healthcheck N consecutive times.
  - `description` (`account-load-balancer-monitors-list-monitors.response.200.result.description`; string, optional) — Object description.
    - default: `""` · example: `"Login page monitor"`
  - `expected_body` (`account-load-balancer-monitors-list-monitors.response.200.result.expected_body`; string, optional) — A case-insensitive sub-string to look for in the response body. If this string is not found, the origin will be marked as unhealthy. This parameter is only valid for HTTP and HTTPS monitors.
    - default: `""` · example: `"alive"`
  - `expected_codes` (`account-load-balancer-monitors-list-monitors.response.200.result.expected_codes`; string, optional) — The expected HTTP response code or code range of the health check. This parameter is only valid for HTTP and HTTPS monitors.
    - default: `""` · example: `"2xx"`
  - `follow_redirects` (`account-load-balancer-monitors-list-monitors.response.200.result.follow_redirects`; boolean, optional) — Follow redirects if returned by the origin. This parameter is only valid for HTTP and HTTPS monitors.
    - default: `false` · example: `true`
  - `header` (`account-load-balancer-monitors-list-monitors.response.200.result.header`; map of array\<string\>, optional) — The HTTP request headers to send in the health check. It is recommended you set a Host header by default. The User-Agent header cannot be overridden. This parameter is only valid for HTTP and HTTPS monitors.
    - example: `{"Host":["example.com"],"X-App-ID":["abc123"]}`
  - `interval` (`account-load-balancer-monitors-list-monitors.response.200.result.interval`; integer, optional) — The interval between each health check. Shorter intervals may improve failover time, but will increase load on the origins as we check from multiple locations.
    - default: `60`
  - `method` (`account-load-balancer-monitors-list-monitors.response.200.result.method`; string, optional) — The method to use for the health check. This defaults to 'GET' for HTTP/HTTPS based checks and 'connection_established' for TCP based health checks.
    - example: `"GET"`
  - `path` (`account-load-balancer-monitors-list-monitors.response.200.result.path`; string, optional) — The endpoint path you want to conduct a health check against. This parameter is only valid for HTTP and HTTPS monitors.
    - example: `"/health"`
  - `port` (`account-load-balancer-monitors-list-monitors.response.200.result.port`; integer, optional, nullable) — The port number to connect to for the health check. Required for TCP, UDP, and SMTP checks. HTTP and HTTPS checks should only define the port when using a non-standard port (HTTP: default 80, HTTPS: default 443).
  - `probe_zone` (`account-load-balancer-monitors-list-monitors.response.200.result.probe_zone`; string, optional) — Assign this monitor to emulate the specified zone while probing. This parameter is only valid for HTTP and HTTPS monitors.
    - default: `""` · example: `"example.com"`
  - `retries` (`account-load-balancer-monitors-list-monitors.response.200.result.retries`; integer, optional) — The number of retries to attempt in case of a timeout before marking the origin as unhealthy. Retries are attempted immediately.
    - default: `2`
  - `timeout` (`account-load-balancer-monitors-list-monitors.response.200.result.timeout`; integer, optional) — The timeout (in seconds) before marking the health check as failed.
    - default: `5`
  - `type` (`account-load-balancer-monitors-list-monitors.response.200.result.type`; string, optional) — The protocol to use for the health check. Currently supported protocols are 'HTTP','HTTPS', 'TCP', 'ICMP-PING', 'UDP-ICMP', and 'SMTP'.
    - one of `"http"`, `"https"`, `"tcp"`, `"udp_icmp"`, `"icmp_ping"`, `"smtp"` · default: `"http"` · example: `"https"`
  - `created_on` (`account-load-balancer-monitors-list-monitors.response.200.result.created_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`account-load-balancer-monitors-list-monitors.response.200.result.id`; string, optional)
    - example: `"f1aba936b94213e5b8dca0c0dbf1f9cc"`
  - `modified_on` (`account-load-balancer-monitors-list-monitors.response.200.result.modified_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

List Monitors response failure.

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

- `errors` (`account-load-balancer-monitors-list-monitors.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-load-balancer-monitors-list-monitors.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-load-balancer-monitors-list-monitors.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-load-balancer-monitors-list-monitors.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/monitors/methods/list/index.md
