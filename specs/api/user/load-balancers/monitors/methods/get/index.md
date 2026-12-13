---
title: "Monitor Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Monitor Details

Path: API Reference › User › Load Balancers › Monitors

`GET /user/load_balancers/monitors/{monitor_id}`

URL: `https://api.cloudflare.com/client/v4/user/load_balancers/monitors/{monitor_id}`

Fetch a single configured monitor for a user.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `monitor_id` (`load-balancer-monitors-monitor-details.path.monitor_id`; string, required)
  - example: `"f1aba936b94213e5b8dca0c0dbf1f9cc"`

## Code samples

### cf CLI

```cf
cf user load-balancers monitors get <monitor-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/load_balancers/monitors/$MONITOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Monitor Details response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
}
```

- `errors` (`load-balancer-monitors-monitor-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-monitors-monitor-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-monitors-monitor-details.response.200.errors.message`; string, required)
- `messages` (`load-balancer-monitors-monitor-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-monitors-monitor-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-monitors-monitor-details.response.200.messages.message`; string, required)
- `success` (`load-balancer-monitors-monitor-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`load-balancer-monitors-monitor-details.response.200.result`; object, required)
  - `allow_insecure` (`load-balancer-monitors-monitor-details.response.200.result.allow_insecure`; boolean, optional) — Do not validate the certificate when monitor use HTTPS. This parameter is currently only valid for HTTP and HTTPS monitors.
    - default: `false` · example: `true`
  - `consecutive_down` (`load-balancer-monitors-monitor-details.response.200.result.consecutive_down`; integer, optional) — To be marked unhealthy the monitored origin must fail this healthcheck N consecutive times.
  - `consecutive_up` (`load-balancer-monitors-monitor-details.response.200.result.consecutive_up`; integer, optional) — To be marked healthy the monitored origin must pass this healthcheck N consecutive times.
  - `description` (`load-balancer-monitors-monitor-details.response.200.result.description`; string, optional) — Object description.
    - default: `""` · example: `"Login page monitor"`
  - `expected_body` (`load-balancer-monitors-monitor-details.response.200.result.expected_body`; string, optional) — A case-insensitive sub-string to look for in the response body. If this string is not found, the origin will be marked as unhealthy. This parameter is only valid for HTTP and HTTPS monitors.
    - default: `""` · example: `"alive"`
  - `expected_codes` (`load-balancer-monitors-monitor-details.response.200.result.expected_codes`; string, optional) — The expected HTTP response code or code range of the health check. This parameter is only valid for HTTP and HTTPS monitors.
    - default: `""` · example: `"2xx"`
  - `follow_redirects` (`load-balancer-monitors-monitor-details.response.200.result.follow_redirects`; boolean, optional) — Follow redirects if returned by the origin. This parameter is only valid for HTTP and HTTPS monitors.
    - default: `false` · example: `true`
  - `header` (`load-balancer-monitors-monitor-details.response.200.result.header`; map of array\<string\>, optional) — The HTTP request headers to send in the health check. It is recommended you set a Host header by default. The User-Agent header cannot be overridden. This parameter is only valid for HTTP and HTTPS monitors.
    - example: `{"Host":["example.com"],"X-App-ID":["abc123"]}`
  - `interval` (`load-balancer-monitors-monitor-details.response.200.result.interval`; integer, optional) — The interval between each health check. Shorter intervals may improve failover time, but will increase load on the origins as we check from multiple locations.
    - default: `60`
  - `method` (`load-balancer-monitors-monitor-details.response.200.result.method`; string, optional) — The method to use for the health check. This defaults to 'GET' for HTTP/HTTPS based checks and 'connection_established' for TCP based health checks.
    - example: `"GET"`
  - `path` (`load-balancer-monitors-monitor-details.response.200.result.path`; string, optional) — The endpoint path you want to conduct a health check against. This parameter is only valid for HTTP and HTTPS monitors.
    - example: `"/health"`
  - `port` (`load-balancer-monitors-monitor-details.response.200.result.port`; integer, optional, nullable) — The port number to connect to for the health check. Required for TCP, UDP, and SMTP checks. HTTP and HTTPS checks should only define the port when using a non-standard port (HTTP: default 80, HTTPS: default 443).
  - `probe_zone` (`load-balancer-monitors-monitor-details.response.200.result.probe_zone`; string, optional) — Assign this monitor to emulate the specified zone while probing. This parameter is only valid for HTTP and HTTPS monitors.
    - default: `""` · example: `"example.com"`
  - `retries` (`load-balancer-monitors-monitor-details.response.200.result.retries`; integer, optional) — The number of retries to attempt in case of a timeout before marking the origin as unhealthy. Retries are attempted immediately.
    - default: `2`
  - `timeout` (`load-balancer-monitors-monitor-details.response.200.result.timeout`; integer, optional) — The timeout (in seconds) before marking the health check as failed.
    - default: `5`
  - `type` (`load-balancer-monitors-monitor-details.response.200.result.type`; string, optional) — The protocol to use for the health check. Currently supported protocols are 'HTTP','HTTPS', 'TCP', 'ICMP-PING', 'UDP-ICMP', and 'SMTP'.
    - one of `"http"`, `"https"`, `"tcp"`, `"udp_icmp"`, `"icmp_ping"`, `"smtp"` · default: `"http"` · example: `"https"`
  - `created_on` (`load-balancer-monitors-monitor-details.response.200.result.created_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`load-balancer-monitors-monitor-details.response.200.result.id`; string, optional)
    - example: `"f1aba936b94213e5b8dca0c0dbf1f9cc"`
  - `modified_on` (`load-balancer-monitors-monitor-details.response.200.result.modified_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Monitor Details response failure.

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

- `errors` (`load-balancer-monitors-monitor-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`load-balancer-monitors-monitor-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`load-balancer-monitors-monitor-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`load-balancer-monitors-monitor-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/load-balancers/monitors/methods/get/index.md
