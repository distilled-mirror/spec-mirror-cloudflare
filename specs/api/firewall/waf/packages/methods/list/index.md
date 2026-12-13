---
title: "List WAF packages"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List WAF packages

> **Deprecated.**

Path: API Reference › Firewall › WAF › Packages

`GET /zones/{zone_id}/firewall/waf/packages`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/waf/packages`

Fetches WAF packages for a zone.

**Note:** Applies only to the [previous version of WAF managed rules](https://developers.cloudflare.com/support/firewall/managed-rules-web-application-firewall-waf/understanding-waf-managed-rules-web-application-firewall/).

Accepted token permissions (at least one required): `Firewall Services Write`, `Firewall Services Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`waf-packages-list-waf-packages.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`waf-packages-list-waf-packages.query.page`; number, optional) — The page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`waf-packages-list-waf-packages.query.per_page`; number, optional) — The number of packages per page.
  - maximum: `100` · minimum: `5` · default: `50`
- `order` (`waf-packages-list-waf-packages.query.order`; string, optional) — The field used to sort returned packages.
  - one of `"name"` · example: `"name"`
- `direction` (`waf-packages-list-waf-packages.query.direction`; string, optional) — The direction used to sort returned packages.
  - one of `"asc"`, `"desc"` · example: `"desc"`
- `match` (`waf-packages-list-waf-packages.query.match`; string, optional) — When set to `all`, all the search requirements must match. When set to `any`, only one of the search requirements has to match.
  - one of `"any"`, `"all"` · default: `"all"`
- `name` (`waf-packages-list-waf-packages.query.name`; string, optional) — The name of the WAF package.
  - example: `"USER"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/waf/packages \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const packageListResponse of client.firewall.waf.packages.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(packageListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.firewall.waf.packages.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page)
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
  page, err := client.Firewall.WAF.Packages.List(context.TODO(), firewall.WAFPackageListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List WAF packages response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {}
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

Any of the following:

- `firewall_api-response-collection`
  - `errors` (`firewall_api-response-collection.errors`; array of object, required)
    - example: `[]`
    - `code` (`firewall_api-response-collection.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`firewall_api-response-collection.errors.message`; string, required)
  - `messages` (`firewall_api-response-collection.messages`; array of object, required)
    - example: `[]`
    - `code` (`firewall_api-response-collection.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`firewall_api-response-collection.messages.message`; string, required)
  - `result` (`firewall_api-response-collection.result`; array of object, required, nullable)
  - `success` (`firewall_api-response-collection.success`; boolean, required) — Defines whether the API call was successful.
    - one of `true` · example: `true`
  - `result_info` (`firewall_api-response-collection.result_info`; object, optional)
    - `count` (`firewall_api-response-collection.result_info.count`; number, optional) — Defines the total number of results for the requested service.
      - example: `1`
    - `page` (`firewall_api-response-collection.result_info.page`; number, optional) — Defines the current page within paginated list of results.
      - example: `1`
    - `per_page` (`firewall_api-response-collection.result_info.per_page`; number, optional) — Defines the number of results per page of results.
      - example: `20`
    - `total_count` (`firewall_api-response-collection.result_info.total_count`; number, optional) — Defines the total results available without any search parameters.
      - example: `2000`
- `object`
  - `result` (`waf-packages-list-waf-packages.response.200.2.result`; array of firewall\_package, optional)
    - one of the following: `firewall_package_definition`, `firewall_anomaly_package`

### 4XX

List WAF packages response failure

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

- `errors` (`waf-packages-list-waf-packages.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waf-packages-list-waf-packages.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waf-packages-list-waf-packages.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waf-packages-list-waf-packages.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/waf/packages/methods/list/index.md
