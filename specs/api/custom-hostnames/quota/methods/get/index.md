---
title: "Get Custom Hostname Quota"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Custom Hostname Quota

Path: API Reference › Custom Hostnames › Quota

`GET /zones/{zone_id}/custom_hostnames/quota`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/custom_hostnames/quota`

Returns custom hostname quota usage for a zone. The allocated quota is a soft limit; creating custom hostnames after usage exceeds this limit can still succeed until the hard cap is reached. Use the exceeded and hard_cap fields to track when usage is above the soft limit and when new custom hostname creation will be rejected.

Accepted token permissions (at least one required): `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`custom-hostname-for-a-zone-get-custom-hostname-quota.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf custom-hostnames quota get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/custom_hostnames/quota \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const quota = await client.customHostnames.quota.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(quota.allocated);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
quota = client.custom_hostnames.quota.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(quota.allocated)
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
  quota, err := client.CustomHostnames.Quota.Get(context.TODO(), custom_hostnames.QuotaGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", quota.Allocated)
}

```

## Responses

### 200

Get Custom Hostname Quota response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "allocated": 100,
    "exceeded": false,
    "hard_cap": 200,
    "used": 50
  }
}
```

- `errors` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.200.errors.source`; object, optional)
    - `pointer` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.200.messages`; array of string, required) — Informational messages returned by the custom hostname API.
  - example: `[]`
- `success` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.200.result`; object, optional)
  - `allocated` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.200.result.allocated`; integer, required) — The allocated custom hostname quota.
    - format: `int64` · example: `100`
  - `exceeded` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.200.result.exceeded`; boolean, required) — Whether the current usage has exceeded the allocated quota.
    - example: `false`
  - `hard_cap` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.200.result.hard_cap`; integer, required) — The maximum number of custom hostnames allowed before create requests are rejected.
    - format: `int64` · example: `200`
  - `used` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.200.result.used`; integer, required) — The number of custom hostnames currently in use.
    - format: `int64` · example: `50`

### 4XX

Get Custom Hostname Quota response failure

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

- `errors` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.4XX.messages`; array of string, required) — Informational messages returned by the custom hostname API.
  - example: `[]`
- `result` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-hostname-for-a-zone-get-custom-hostname-quota.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/custom-hostnames/quota/methods/get/index.md
