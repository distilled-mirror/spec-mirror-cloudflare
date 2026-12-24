---
title: "Get Fallback Origin for Custom Hostnames"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Fallback Origin for Custom Hostnames

Path: API Reference › Custom Hostnames › Fallback Origin

`GET /zones/{zone_id}/custom_hostnames/fallback_origin`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/custom_hostnames/fallback_origin`

Retrieves the current fallback origin configuration for custom hostnames on a zone. The fallback origin handles traffic when specific custom hostname origins are unavailable.

Accepted token permissions (at least one required): `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf custom-hostnames fallback-origin get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/custom_hostnames/fallback_origin \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const fallbackOrigin = await client.customHostnames.fallbackOrigin.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(fallbackOrigin.created_at);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
fallback_origin = client.custom_hostnames.fallback_origin.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(fallback_origin.created_at)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/custom_hostnames"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  fallbackOrigin, err := client.CustomHostnames.FallbackOrigin.Get(context.TODO(), custom_hostnames.FallbackOriginGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", fallbackOrigin.CreatedAt)
}

```

### Terraform

```terraform
resource "cloudflare_custom_hostname_fallback_origin" "example_custom_hostname_fallback_origin" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  origin = "fallback.example.com"
}

# Import an existing cloudflare_custom_hostname_fallback_origin:
# terraform import cloudflare_custom_hostname_fallback_origin.example '<zone_id>'

data "cloudflare_custom_hostname_fallback_origin" "example_custom_hostname_fallback_origin" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get Fallback Origin for Custom Hostnames response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2019-10-28T18:11:23.37411Z",
    "errors": [
      "DNS records are not setup correctly. Origin should be a proxied A/AAAA/CNAME dns record"
    ],
    "origin": "fallback.example.com",
    "status": "pending_deployment",
    "updated_at": "2020-03-16T18:11:23.531995Z"
  }
}
```

- `errors` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.errors.source`; object, optional)
    - `pointer` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.messages.source`; object, optional)
    - `pointer` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.result`; object, optional)
  - `created_at` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.result.created_at`; string, optional) — This is the time the fallback origin was created.
    - format: `date-time` · example: `"2019-10-28T18:11:23.37411Z"`
  - `errors` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.result.errors`; array of string, optional) — These are errors that were encountered while trying to activate a fallback origin.
    - example: `["DNS records are not setup correctly. Origin should be a proxied A/AAAA/CNAME dns record"]`
  - `origin` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.result.origin`; string, optional) — Your origin hostname that requests to your custom hostnames will be sent to.
    - maxLength: `255` · example: `"fallback.example.com"`
  - `status` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.result.status`; string, optional) — Status of the fallback origin's activation.
    - one of `"initializing"`, `"pending_deployment"`, `"pending_deletion"`, `"active"`, `"deployment_timed_out"`, `"deletion_timed_out"` · example: `"pending_deployment"`
  - `updated_at` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.200.result.updated_at`; string, optional) — This is the time the fallback origin was updated.
    - format: `date-time` · example: `"2020-03-16T18:11:23.531995Z"`

### 4XX

Get Fallback Origin for Custom Hostnames response failure.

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

- `errors` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-hostname-fallback-origin-for-a-zone-get-fallback-origin-for-custom-hostnames.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/custom-hostnames/fallback-origin/methods/get/index.md
