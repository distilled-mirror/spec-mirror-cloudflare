---
title: "Get client-side security settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get client-side security settings

Path: API Reference › Client Side Security › Settings

`GET /zones/{zone_id}/page_shield`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/page_shield`

Returns the client-side security product enablement status and reporting behaviors.

Accepted token permissions (at least one required): `Page Shield`, `Domain Page Shield Read`, `Domain Page Shield`, `Page Shield Read`, `Zone Settings Write`, `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`page-shield-get-settings.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf client-side-security settings get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/page_shield \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const pageShield = await client.pageShield.get({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(pageShield.enabled);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page_shield = client.page_shield.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(page_shield.enabled)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/page_shield"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  pageShield, err := client.PageShield.Get(context.TODO(), page_shield.PageShieldGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", pageShield.Enabled)
}

```

## Responses

### 200

Get Client-Side Security settings response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "enabled": true,
    "updated_at": "2022-10-12T17:56:52.083582+01:00",
    "use_cloudflare_reporting_endpoint": true,
    "use_connection_url_path": true
  }
}
```

- `success` (`page-shield-get-settings.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `errors` (`page-shield-get-settings.response.200.errors`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-get-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-get-settings.response.200.errors.message`; string, required)
- `messages` (`page-shield-get-settings.response.200.messages`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-get-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-get-settings.response.200.messages.message`; string, required)
- `result` (`page-shield-get-settings.response.200.result`; object, optional)
  - `enabled` (`page-shield-get-settings.response.200.result.enabled`; boolean, required) — When true, indicates that Client-Side Security is enabled.
    - example: `true`
  - `updated_at` (`page-shield-get-settings.response.200.result.updated_at`; string, required) — The timestamp of when Client-Side Security was last updated.
    - example: `"2022-10-12T17:56:52.083582+01:00"`
  - `use_cloudflare_reporting_endpoint` (`page-shield-get-settings.response.200.result.use_cloudflare_reporting_endpoint`; boolean, required) — When true, CSP reports will be sent to https://csp-reporting.cloudflare.com/cdn-cgi/script_monitor/report
    - example: `true`
  - `use_connection_url_path` (`page-shield-get-settings.response.200.result.use_connection_url_path`; boolean, required) — When true, the paths associated with connections URLs will also be analyzed.
    - example: `true`

### 4XX

Get Client-Side Security settings response failure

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

- `errors` (`page-shield-get-settings.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`page-shield-get-settings.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `messages` (`page-shield-get-settings.response.4XX.messages`; array of object, optional)
  - example: `[]`
- `result` (`page-shield-get-settings.response.4XX.result`; object, optional, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/client-side-security/settings/methods/get/index.md
