---
title: "Delete a Web Analytics site"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a Web Analytics site

Path: API Reference › RUM › Site Info

`DELETE /accounts/{account_id}/rum/site_info/{site_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rum/site_info/{site_id}`

Deletes an existing Web Analytics site.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`web-analytics-delete-site.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `site_id` (`web-analytics-delete-site.path.site_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf rum site-info delete <site-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rum/site_info/$SITE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const siteInfo = await client.rum.siteInfo.delete('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(siteInfo.site_tag);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
site_info = client.rum.site_info.delete(
    site_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(site_info.site_tag)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/rum"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  siteInfo, err := client.RUM.SiteInfo.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    rum.SiteInfoDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", siteInfo.SiteTag)
}

```

### Terraform

```terraform
resource "cloudflare_web_analytics_site" "example_web_analytics_site" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  auto_install = true
  host = "example.com"
  zone_tag = "023e105f4ecef8ad9ca31a8372d0c353"
}

# Import an existing cloudflare_web_analytics_site:
# terraform import cloudflare_web_analytics_site.example '<account_id>/<site_id>'
```

## Responses

### 200

Deleted Web Analytics site identifier.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "site_tag": "023e105f4ecef8ad9ca31a8372d0c353"
  }
}
```

- `errors` (`web-analytics-delete-site.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-delete-site.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-delete-site.response.200.errors.message`; string, required)
- `messages` (`web-analytics-delete-site.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-delete-site.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-delete-site.response.200.messages.message`; string, required)
- `success` (`web-analytics-delete-site.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`web-analytics-delete-site.response.200.result`; object, optional)
  - `site_tag` (`web-analytics-delete-site.response.200.result.site_tag`; string, optional) — The Web Analytics site identifier.
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Failure response.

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

- `errors` (`web-analytics-delete-site.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web-analytics-delete-site.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web-analytics-delete-site.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web-analytics-delete-site.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rum/site-info/methods/delete/index.md
