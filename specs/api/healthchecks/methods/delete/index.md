---
title: "Delete Health Check"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Health Check

Path: API Reference › Healthchecks

`DELETE /zones/{zone_id}/healthchecks/{healthcheck_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/healthchecks/{healthcheck_id}`

Delete a health check.

Accepted token permissions (at least one required): `Health Checks Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `healthcheck_id` (`health-checks-delete-health-check.path.healthcheck_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `zone_id` (`health-checks-delete-health-check.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf healthchecks delete <healthcheck-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/healthchecks/$HEALTHCHECK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const healthcheck = await client.healthchecks.delete('023e105f4ecef8ad9ca31a8372d0c353', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(healthcheck.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
healthcheck = client.healthchecks.delete(
    healthcheck_id="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(healthcheck.id)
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
  healthcheck, err := client.Healthchecks.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    healthchecks.HealthcheckDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", healthcheck.ID)
}

```

### Terraform

```terraform
resource "cloudflare_healthcheck" "example_healthcheck" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  address = "www.example.com"
  name = "server-1"
  check_regions = ["WEU", "ENAM"]
  consecutive_fails = 0
  consecutive_successes = 0
  description = "Health check for www.example.com"
  http_config = {
    allow_insecure = true
    expected_body = "success"
    expected_codes = ["2xx", "302"]
    follow_redirects = true
    header = {
      Host = ["example.com"]
      X-App-ID = ["abc123"]
    }
    method = "GET"
    path = "/health"
    port = 0
  }
  interval = 0
  retries = 0
  suspended = true
  tcp_config = {
    method = "connection_established"
    port = 0
  }
  timeout = 0
  type = "HTTPS"
}

# Import an existing cloudflare_healthcheck:
# terraform import cloudflare_healthcheck.example '<zone_id>/<healthcheck_id>'
```

## Responses

### 200

Delete Health Check response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  },
  "success": true
}
```

- `errors` (`health-checks-delete-health-check.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`health-checks-delete-health-check.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`health-checks-delete-health-check.response.200.errors.message`; string, required)
- `messages` (`health-checks-delete-health-check.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`health-checks-delete-health-check.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`health-checks-delete-health-check.response.200.messages.message`; string, required)
- `result` (`health-checks-delete-health-check.response.200.result`; object, required)
  - `id` (`health-checks-delete-health-check.response.200.result.id`; string, optional) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `success` (`health-checks-delete-health-check.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete Health Check response failure.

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

- `errors` (`health-checks-delete-health-check.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`health-checks-delete-health-check.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`health-checks-delete-health-check.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`health-checks-delete-health-check.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/healthchecks/methods/delete/index.md
