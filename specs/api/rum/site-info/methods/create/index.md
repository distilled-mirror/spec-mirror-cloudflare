---
title: "Create a Web Analytics site"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a Web Analytics site

Path: API Reference › RUM › Site Info

`POST /accounts/{account_id}/rum/site_info`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rum/site_info`

Creates a new Web Analytics site.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`web-analytics-create-site.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `auto_install` (`web-analytics-create-site.auto_install`; boolean, optional) — If enabled, the JavaScript snippet is automatically injected for orange-clouded sites.
  - example: `true`
- `host` (`web-analytics-create-site.host`; string, optional) — The hostname to use for gray-clouded sites.
  - example: `"example.com"`
- `zone_tag` (`web-analytics-create-site.zone_tag`; string, optional) — The zone identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Example request

```json
{
  "auto_install": true,
  "host": "example.com",
  "zone_tag": "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Code samples

### cf CLI

```cf
cf rum site-info create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rum/site_info \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"auto_install":true,"host":"example.com","zone_tag":"023e105f4ecef8ad9ca31a8372d0c353"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const site = await client.rum.siteInfo.create({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(site.auto_install);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
site = client.rum.site_info.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(site.auto_install)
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
  site, err := client.RUM.SiteInfo.New(context.TODO(), rum.SiteInfoNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", site.AutoInstall)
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

Created Web Analytics site.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "auto_install": true,
    "created": "2014-01-01T05:20:00.12345Z",
    "rules": [
      {
        "created": "2014-01-01T05:20:00.12345Z",
        "host": "example.com",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "inclusive": true,
        "is_paused": false,
        "paths": [
          "*"
        ],
        "priority": 1000
      }
    ],
    "ruleset": {
      "enabled": true,
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "zone_name": "example.com",
      "zone_tag": "023e105f4ecef8ad9ca31a8372d0c353"
    },
    "site_tag": "023e105f4ecef8ad9ca31a8372d0c353",
    "site_token": "023e105f4ecef8ad9ca31a8372d0c353",
    "snippet": "<!-- Cloudflare Web Analytics --><script type='module' src='https://static.cloudflareinsights.com/beacon.min.js' data-cf-beacon='{\"token\": \"bc40a2d1b5834453aba85c1b9a3054da\"}'></script><!-- End Cloudflare Web Analytics -->"
  }
}
```

- `errors` (`web-analytics-create-site.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-create-site.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-create-site.response.200.errors.message`; string, required)
- `messages` (`web-analytics-create-site.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-create-site.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-create-site.response.200.messages.message`; string, required)
- `success` (`web-analytics-create-site.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`web-analytics-create-site.response.200.result`; object, optional)
  - `auto_install` (`web-analytics-create-site.response.200.result.auto_install`; boolean, optional) — If enabled, the JavaScript snippet is automatically injected for orange-clouded sites.
    - example: `true`
  - `created` (`web-analytics-create-site.response.200.result.created`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `rules` (`web-analytics-create-site.response.200.result.rules`; array of object, optional) — A list of rules.
    - `created` (`web-analytics-create-site.response.200.result.rules.created`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `host` (`web-analytics-create-site.response.200.result.rules.host`; string, optional) — The hostname the rule will be applied to.
      - example: `"example.com"`
    - `id` (`web-analytics-create-site.response.200.result.rules.id`; string, optional) — The Web Analytics rule identifier.
      - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `inclusive` (`web-analytics-create-site.response.200.result.rules.inclusive`; boolean, optional) — Whether the rule includes or excludes traffic from being measured.
      - example: `true`
    - `is_paused` (`web-analytics-create-site.response.200.result.rules.is_paused`; boolean, optional) — Whether the rule is paused or not.
      - example: `false`
    - `paths` (`web-analytics-create-site.response.200.result.rules.paths`; array of string, optional) — The paths the rule will be applied to.
      - example: `["*"]`
    - `priority` (`web-analytics-create-site.response.200.result.rules.priority`; number, optional)
      - example: `1000`
  - `ruleset` (`web-analytics-create-site.response.200.result.ruleset`; object, optional)
    - `enabled` (`web-analytics-create-site.response.200.result.ruleset.enabled`; boolean, optional) — Whether the ruleset is enabled.
      - example: `true`
    - `id` (`web-analytics-create-site.response.200.result.ruleset.id`; string, optional) — The Web Analytics ruleset identifier.
      - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `zone_name` (`web-analytics-create-site.response.200.result.ruleset.zone_name`; string, optional)
      - example: `"example.com"`
    - `zone_tag` (`web-analytics-create-site.response.200.result.ruleset.zone_tag`; string, optional) — The zone identifier.
      - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `site_tag` (`web-analytics-create-site.response.200.result.site_tag`; string, optional) — The Web Analytics site identifier.
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `site_token` (`web-analytics-create-site.response.200.result.site_token`; string, optional) — The Web Analytics site token.
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `snippet` (`web-analytics-create-site.response.200.result.snippet`; string, optional) — Encoded JavaScript snippet.
    - example: `"<!-- Cloudflare Web Analytics --><script type='module' src='https://static.cloudflareinsights.com/beacon.min.js' data-cf-beacon='{\"token\": \"bc40a2d1b5834453aba85c1b9a3054da\"}'></script><!-- End Cloudflare Web Analytics -->"`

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

- `errors` (`web-analytics-create-site.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web-analytics-create-site.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web-analytics-create-site.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web-analytics-create-site.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rum/site-info/methods/create/index.md
