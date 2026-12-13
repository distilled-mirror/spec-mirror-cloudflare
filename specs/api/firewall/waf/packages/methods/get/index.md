---
title: "Get a WAF package"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a WAF package

> **Deprecated.**

Path: API Reference › Firewall › WAF › Packages

`GET /zones/{zone_id}/firewall/waf/packages/{package_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/waf/packages/{package_id}`

Fetches the details of a WAF package.

**Note:** Applies only to the [previous version of WAF managed rules](https://developers.cloudflare.com/support/firewall/managed-rules-web-application-firewall-waf/understanding-waf-managed-rules-web-application-firewall/).

Accepted token permissions (at least one required): `Firewall Services Write`, `Firewall Services Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `package_id` (`waf-packages-get-a-waf-package.path.package_id`; string, required) — Defines a package identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `zone_id` (`waf-packages-get-a-waf-package.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/waf/packages/$PACKAGE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const _package = await client.firewall.waf.packages.get('023e105f4ecef8ad9ca31a8372d0c353', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(_package);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
package = client.firewall.waf.packages.get(
    package_id="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(package)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/firewall"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  package_, err := client.Firewall.WAF.Packages.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    firewall.WAFPackageGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", package_)
}

```

## Responses

### 200

Get a WAF package response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`waf-packages-get-a-waf-package.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waf-packages-get-a-waf-package.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-packages-get-a-waf-package.response.200.errors.message`; string, required)
- `messages` (`waf-packages-get-a-waf-package.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waf-packages-get-a-waf-package.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-packages-get-a-waf-package.response.200.messages.message`; string, required)
- `result` (`waf-packages-get-a-waf-package.response.200.result`; object, required)
- `success` (`waf-packages-get-a-waf-package.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get a WAF package response failure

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

- `errors` (`waf-packages-get-a-waf-package.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waf-packages-get-a-waf-package.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waf-packages-get-a-waf-package.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waf-packages-get-a-waf-package.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/waf/packages/methods/get/index.md
