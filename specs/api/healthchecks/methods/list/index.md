---
title: "List Health Checks"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Health Checks

Path: API Reference › Healthchecks

`GET /zones/{zone_id}/healthchecks`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/healthchecks`

List configured health checks.

Accepted token permissions (at least one required): `Health Checks Write`, `Health Checks Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`health-checks-list-health-checks.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`health-checks-list-health-checks.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`health-checks-list-health-checks.query.per_page`; number, optional) — Maximum number of results per page. Must be a multiple of 5.
  - maximum: `1000` · minimum: `5` · default: `25`

## Code samples

### cf CLI

```cf
cf healthchecks list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/healthchecks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const healthcheck of client.healthchecks.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(healthcheck.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.healthchecks.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/healthchecks"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Healthchecks.List(context.TODO(), healthchecks.HealthcheckListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_healthchecks" "example_healthchecks" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List Health Checks response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "address": "www.example.com",
      "check_regions": [
        "WEU",
        "ENAM"
      ],
      "consecutive_fails": 1,
      "consecutive_successes": 1,
      "created_on": "2014-01-01T05:20:00.12345Z",
      "description": "Health check for www.example.com",
      "failure_reason": "",
      "http_config": {
        "allow_insecure": false,
        "expected_body": "success",
        "expected_codes": [
          "2xx",
          "302"
        ],
        "follow_redirects": false,
        "header": {
          "Host": [
            "example.com"
          ],
          "X-App-ID": [
            "abc123"
          ]
        },
        "method": "GET",
        "path": "/health",
        "port": 80
      },
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "interval": 60,
      "modified_on": "2014-01-01T05:20:00.12345Z",
      "name": "server-1",
      "retries": 2,
      "status": "healthy",
      "suspended": false,
      "tcp_config": {
        "method": "connection_established",
        "port": 80
      },
      "timeout": 5,
      "type": "HTTPS"
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`health-checks-list-health-checks.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`health-checks-list-health-checks.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`health-checks-list-health-checks.response.200.errors.message`; string, required)
- `messages` (`health-checks-list-health-checks.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`health-checks-list-health-checks.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`health-checks-list-health-checks.response.200.messages.message`; string, required)
- `result` (`health-checks-list-health-checks.response.200.result`; array of object, required)
  - `address` (`health-checks-list-health-checks.response.200.result.address`; string, optional) — The hostname or IP address of the origin server to run health checks on.
    - example: `"www.example.com"`
  - `check_regions` (`health-checks-list-health-checks.response.200.result.check_regions`; array of string, optional, nullable) — A list of regions from which to run health checks. Null means Cloudflare will pick a default region.
    - one of `"WNAM"`, `"ENAM"`, `"WEU"`, `"EEU"`, `"NSAM"`, `"SSAM"`, `"OC"`, `"ME"`, `"NAF"`, `"SAF"`, `"IN"`, `"SEAS"`, `"NEAS"`, `"ALL_REGIONS"` · example: `["WEU","ENAM"]`
  - `consecutive_fails` (`health-checks-list-health-checks.response.200.result.consecutive_fails`; integer, optional) — The number of consecutive fails required from a health check before changing the health to unhealthy.
    - default: `1`
  - `consecutive_successes` (`health-checks-list-health-checks.response.200.result.consecutive_successes`; integer, optional) — The number of consecutive successes required from a health check before changing the health to healthy.
    - default: `1`
  - `created_on` (`health-checks-list-health-checks.response.200.result.created_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`health-checks-list-health-checks.response.200.result.description`; string, optional) — A human-readable description of the health check.
    - example: `"Health check for www.example.com"`
  - `failure_reason` (`health-checks-list-health-checks.response.200.result.failure_reason`; string, optional) — The current failure reason if status is unhealthy.
    - example: `""`
  - `http_config` (`health-checks-list-health-checks.response.200.result.http_config`; object, optional, nullable) — Parameters specific to an HTTP or HTTPS health check.
    - `allow_insecure` (`health-checks-list-health-checks.response.200.result.http_config.allow_insecure`; boolean, optional) — Do not validate the certificate when the health check uses HTTPS.
      - default: `false`
    - `expected_body` (`health-checks-list-health-checks.response.200.result.http_config.expected_body`; string, optional) — A case-insensitive sub-string to look for in the response body. If this string is not found, the origin will be marked as unhealthy.
      - default: `""` · example: `"success"`
    - `expected_codes` (`health-checks-list-health-checks.response.200.result.http_config.expected_codes`; array of string, optional, nullable) — The expected HTTP response codes (e.g. "200") or code ranges (e.g. "2xx" for all codes starting with 2) of the health check.
      - default: `["200"]` · example: `["2xx","302"]`
    - `follow_redirects` (`health-checks-list-health-checks.response.200.result.http_config.follow_redirects`; boolean, optional) — Follow redirects if the origin returns a 3xx status code.
      - default: `false`
    - `header` (`health-checks-list-health-checks.response.200.result.http_config.header`; map of array\<string\>, optional, nullable) — The HTTP request headers to send in the health check. It is recommended you set a Host header by default. The User-Agent header cannot be overridden.
      - example: `{"Host":["example.com"],"X-App-ID":["abc123"]}`
    - `method` (`health-checks-list-health-checks.response.200.result.http_config.method`; string, optional) — The HTTP method to use for the health check.
      - one of `"GET"`, `"HEAD"` · default: `"GET"`
    - `path` (`health-checks-list-health-checks.response.200.result.http_config.path`; string, optional) — The endpoint path to health check against.
      - default: `"/"` · example: `"/health"`
    - `port` (`health-checks-list-health-checks.response.200.result.http_config.port`; integer, optional) — Port number to connect to for the health check. Defaults to 80 if type is HTTP or 443 if type is HTTPS.
      - default: `80`
  - `id` (`health-checks-list-health-checks.response.200.result.id`; string, optional) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `interval` (`health-checks-list-health-checks.response.200.result.interval`; integer, optional) — The interval between each health check. Shorter intervals may give quicker notifications if the origin status changes, but will increase load on the origin as we check from multiple locations.
    - default: `60`
  - `modified_on` (`health-checks-list-health-checks.response.200.result.modified_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`health-checks-list-health-checks.response.200.result.name`; string, optional) — A short name to identify the health check. Only alphanumeric characters, hyphens and underscores are allowed.
    - example: `"server-1"`
  - `retries` (`health-checks-list-health-checks.response.200.result.retries`; integer, optional) — The number of retries to attempt in case of a timeout before marking the origin as unhealthy. Retries are attempted immediately.
    - default: `2`
  - `status` (`health-checks-list-health-checks.response.200.result.status`; string, optional) — The current status of the origin server according to the health check.
    - one of `"unknown"`, `"healthy"`, `"unhealthy"`, `"suspended"` · example: `"healthy"`
  - `suspended` (`health-checks-list-health-checks.response.200.result.suspended`; boolean, optional) — If suspended, no health checks are sent to the origin.
    - default: `false`
  - `tcp_config` (`health-checks-list-health-checks.response.200.result.tcp_config`; object, optional, nullable) — Parameters specific to TCP health check.
    - `method` (`health-checks-list-health-checks.response.200.result.tcp_config.method`; string, optional) — The TCP connection method to use for the health check.
      - one of `"connection_established"` · default: `"connection_established"`
    - `port` (`health-checks-list-health-checks.response.200.result.tcp_config.port`; integer, optional) — Port number to connect to for the health check. Defaults to 80.
      - default: `80`
  - `timeout` (`health-checks-list-health-checks.response.200.result.timeout`; integer, optional) — The timeout (in seconds) before marking the health check as failed.
    - default: `5`
  - `type` (`health-checks-list-health-checks.response.200.result.type`; string, optional) — The protocol to use for the health check. Currently supported protocols are 'HTTP', 'HTTPS' and 'TCP'.
    - default: `"HTTP"` · example: `"HTTPS"`
- `success` (`health-checks-list-health-checks.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`health-checks-list-health-checks.response.200.result_info`; object, optional)
  - `count` (`health-checks-list-health-checks.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`health-checks-list-health-checks.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`health-checks-list-health-checks.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`health-checks-list-health-checks.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

### 4XX

List Health Checks response failure.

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

- `errors` (`health-checks-list-health-checks.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`health-checks-list-health-checks.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`health-checks-list-health-checks.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`health-checks-list-health-checks.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/healthchecks/methods/list/index.md
