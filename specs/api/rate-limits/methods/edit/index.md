---
title: "Update a rate limit"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a rate limit

> **Deprecated.**

Path: API Reference › Rate Limits

`PUT /zones/{zone_id}/rate_limits/{rate_limit_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/rate_limits/{rate_limit_id}`

**Deprecated**: This endpoint returns 410 Gone. Please use the Rulesets API instead.

Accepted token permissions (at least one required): `Firewall Services Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `rate_limit_id` (`rate-limits-for-a-zone-update-a-rate-limit.path.rate_limit_id`; string, required) — Defines the unique identifier of the rate limit.
  - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b59"`
- `zone_id` (`rate-limits-for-a-zone-update-a-rate-limit.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `action` (`rate-limits-for-a-zone-update-a-rate-limit.action`; firewall\_action, required) — The action to perform when the threshold of matched traffic within the configured period is exceeded.
  - any of the following:
    - `object`
      - `mode` (`rate-limits-for-a-zone-update-a-rate-limit.action.1.mode`; string, optional) — The action to perform.
        - one of `"simulate"`, `"ban"`, `"challenge"`, `"js_challenge"`, `"managed_challenge"` · example: `"challenge"`
      - `response` (`rate-limits-for-a-zone-update-a-rate-limit.action.1.response`; firewall\_custom\_response, optional) — A custom content type and reponse to return when the threshold is exceeded. The custom response configured in this object will override the custom error for the zone. This object is optional. Notes: If you omit this object, Cloudflare will use the default HTML error page. If "mode" is "challenge", "managed_challenge", or "js_challenge", Cloudflare will use the zone challenge pages and you should not provide the "response" object.
        - any of the following:
          - `object`
            - `body` (`rate-limits-for-a-zone-update-a-rate-limit.action.1.response.1.body`; string, optional) — The response body to return. The value must conform to the configured content type.
              - maxLength: `10240` · example: `"<error>This request has been rate-limited.</error>"`
            - `content_type` (`rate-limits-for-a-zone-update-a-rate-limit.action.1.response.1.content_type`; string, optional) — The content type of the body. Must be one of the following: `text/plain`, `text/xml`, or `application/json`.
              - maxLength: `50` · example: `"text/xml"`
      - `timeout` (`rate-limits-for-a-zone-update-a-rate-limit.action.1.timeout`; number, optional) — The time in seconds during which Cloudflare will perform the mitigation action. Must be an integer value greater than or equal to the period. Notes: If "mode" is "challenge", "managed_challenge", or "js_challenge", Cloudflare will use the zone's Challenge Passage time and you should not provide this value.
        - maximum: `86400` · minimum: `1` · example: `86400`
- `match` (`rate-limits-for-a-zone-update-a-rate-limit.match`; firewall\_match, required) — Determines which traffic the rate limit counts towards the threshold.
  - one of the following:
    - `object`
      - `headers` (`rate-limits-for-a-zone-update-a-rate-limit.match.1.headers`; array of object, optional)
        - `name` (`rate-limits-for-a-zone-update-a-rate-limit.match.1.headers.name`; string, optional) — The name of the response header to match.
          - example: `"Cf-Cache-Status"`
        - `op` (`rate-limits-for-a-zone-update-a-rate-limit.match.1.headers.op`; string, optional) — The operator used when matching: `eq` means "equal" and `ne` means "not equal".
          - one of `"eq"`, `"ne"` · example: `"ne"`
        - `value` (`rate-limits-for-a-zone-update-a-rate-limit.match.1.headers.value`; string, optional) — The value of the response header, which must match exactly.
          - example: `"HIT"`
      - `request` (`rate-limits-for-a-zone-update-a-rate-limit.match.1.request`; object, optional)
        - `methods` (`rate-limits-for-a-zone-update-a-rate-limit.match.1.request.methods`; array of string, optional) — The HTTP methods to match. You can specify a subset (for example, `['POST','PUT']`) or all methods (`['_ALL_']`). This field is optional when creating a rate limit.
          - one of `"GET"`, `"POST"`, `"PUT"`, `"DELETE"`, `"PATCH"`, `"HEAD"`, `"_ALL_"` · example: `["GET","POST"]`
        - `schemes` (`rate-limits-for-a-zone-update-a-rate-limit.match.1.request.schemes`; array of string, optional) — The HTTP schemes to match. You can specify one scheme (`['HTTPS']`), both schemes (`['HTTP','HTTPS']`), or all schemes (`['_ALL_']`). This field is optional.
          - example: `["HTTP","HTTPS"]`
        - `url` (`rate-limits-for-a-zone-update-a-rate-limit.match.1.request.url`; string, optional) — The URL pattern to match, composed of a host and a path such as `example.org/path*`. Normalization is applied before the pattern is matched. `*` wildcards are expanded to match applicable traffic. Query strings are not matched. Set the value to `*` to match all traffic to your zone.
          - maxLength: `1024` · example: `"*.example.org/path*"`
      - `response` (`rate-limits-for-a-zone-update-a-rate-limit.match.1.response`; object, optional)
        - `origin_traffic` (`rate-limits-for-a-zone-update-a-rate-limit.match.1.response.origin_traffic`; boolean, optional) — When true, only the uncached traffic served from your origin servers will count towards rate limiting. In this case, any cached traffic served by Cloudflare will not count towards rate limiting. This field is optional. Notes: This field is deprecated. Instead, use response headers and set "origin_traffic" to "false" to avoid legacy behaviour interacting with the "response_headers" property.
- `period` (`rate-limits-for-a-zone-update-a-rate-limit.period`; number, required) — The time in seconds (an integer value) to count matching traffic. If the count exceeds the configured threshold within this period, Cloudflare will perform the configured action.
  - maximum: `86400` · minimum: `10` · example: `900`
- `threshold` (`rate-limits-for-a-zone-update-a-rate-limit.threshold`; number, required) — The threshold that will trigger the configured mitigation action. Configure this value along with the `period` property to establish a threshold per period.
  - minimum: `1` · example: `60`

## Example request

```json
{
  "action": {
    "mode": "challenge",
    "response": {
      "body": "<error>This request has been rate-limited.</error>",
      "content_type": "text/xml"
    },
    "timeout": 86400
  },
  "match": {
    "headers": [
      {
        "name": "Cf-Cache-Status",
        "op": "ne",
        "value": "HIT"
      }
    ],
    "request": {
      "methods": [
        "GET",
        "POST"
      ],
      "schemes": [
        "HTTP",
        "HTTPS"
      ],
      "url": "*.example.org/path*"
    },
    "response": {
      "origin_traffic": true
    }
  },
  "period": 900,
  "threshold": 60
}
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/rate_limits/$RATE_LIMIT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action":{},"match":{},"period":900,"threshold":60}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.rateLimits.edit('372e67954025e0ba6aaa6d586b9e0b59', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  action: {},
  match: {},
  period: 900,
  threshold: 60,
});
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.rate_limits.edit(
    rate_limit_id="372e67954025e0ba6aaa6d586b9e0b59",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    action={},
    match={},
    period=900,
    threshold=60,
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/rate_limits"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.RateLimits.Edit(
    context.TODO(),
    "372e67954025e0ba6aaa6d586b9e0b59",
    rate_limits.RateLimitEditParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Action: cloudflare.F(rate_limits.RateLimitEditParamsAction{

      }),
      Match: cloudflare.F(rate_limits.RateLimitEditParamsMatch{

      }),
      Period: cloudflare.F(900.000000),
      Threshold: cloudflare.F(60.000000),
    },
  )
  if err != nil {
    panic(err.Error())
  }
}

```

### Terraform

```terraform
resource "cloudflare_rate_limit" "example_rate_limit" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  action = {
    mode = "challenge"
    response = {
      body = "<error>This request has been rate-limited.</error>"
      content_type = "text/xml"
    }
    timeout = 86400
  }
  match = {
    headers = [{
      name = "Cf-Cache-Status"
      op = "ne"
      value = "HIT"
    }]
    request = {
      methods = ["GET", "POST"]
      schemes = ["HTTP", "HTTPS"]
      url = "*.example.org/path*"
    }
    response = {
      origin_traffic = true
    }
  }
  period = 900
  threshold = 60
}

# Import an existing cloudflare_rate_limit:
# terraform import cloudflare_rate_limit.example '<zone_id>/<rate_limit_id>'
```

## Responses

### 410

This API has been deprecated.

#### Example

```json
{
  "message": "This API has been deprecated. Please use the Rulesets API instead."
}
```

- `message` (`rate-limits-for-a-zone-update-a-rate-limit.response.410.message`; string, required)
  - one of `"This API has been deprecated. Please use the Rulesets API instead."` · example: `"This API has been deprecated. Please use the Rulesets API instead."`


Source: https://docs.cf-api-docs.workers.dev/api/rate-limits/methods/edit/index.md
