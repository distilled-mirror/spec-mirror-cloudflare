---
title: "Get a detected cookie"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a detected cookie

Path: API Reference › Client Side Security › Cookies

`GET /zones/{zone_id}/page_shield/cookies/{cookie_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/page_shield/cookies/{cookie_id}`

Returns a cookie detected on the zone by cookie ID.

Accepted token permissions (at least one required): `Page Shield`, `Domain Page Shield Read`, `Domain Page Shield`, `Page Shield Read`, `Zone Settings Write`, `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`page-shield-get-cookie.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `cookie_id` (`page-shield-get-cookie.path.cookie_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf client-side-security cookies get <cookie-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/page_shield/cookies/$COOKIE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const cookie = await client.pageShield.cookies.get('023e105f4ecef8ad9ca31a8372d0c353', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(cookie.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
cookie = client.page_shield.cookies.get(
    cookie_id="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(cookie.id)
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
  cookie, err := client.PageShield.Cookies.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    page_shield.CookieGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", cookie.ID)
}

```

### Terraform

```terraform
data "cloudflare_page_shield_cookies" "example_page_shield_cookies" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  cookie_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get a Client-Side Security cookie response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "domain_attribute": "cloudflare.com",
    "expires_attribute": "2021-10-02T09:57:54Z",
    "first_seen_at": "2021-08-18T10:51:08Z",
    "host": "blog.cloudflare.com",
    "http_only_attribute": true,
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "last_seen_at": "2021-09-02T09:57:54Z",
    "max_age_attribute": 3600,
    "name": "session_id",
    "page_urls": [
      "blog.cloudflare.com/page1",
      "blog.cloudflare.com/page2"
    ],
    "path_attribute": "/",
    "same_site_attribute": "strict",
    "secure_attribute": true,
    "type": "first_party"
  }
}
```

- `success` (`page-shield-get-cookie.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`page-shield-get-cookie.response.200.result`; object, required)
  - `first_seen_at` (`page-shield-get-cookie.response.200.result.first_seen_at`; string, required)
    - format: `date-time` · example: `"2021-08-18T10:51:08Z"`
  - `host` (`page-shield-get-cookie.response.200.result.host`; string, required)
    - example: `"blog.cloudflare.com"`
  - `id` (`page-shield-get-cookie.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `last_seen_at` (`page-shield-get-cookie.response.200.result.last_seen_at`; string, required)
    - format: `date-time` · example: `"2021-09-02T09:57:54Z"`
  - `name` (`page-shield-get-cookie.response.200.result.name`; string, required)
    - example: `"session_id"`
  - `type` (`page-shield-get-cookie.response.200.result.type`; string, required)
    - one of `"first_party"`, `"unknown"` · example: `"first_party"`
  - `domain_attribute` (`page-shield-get-cookie.response.200.result.domain_attribute`; string, optional)
    - example: `"cloudflare.com"`
  - `expires_attribute` (`page-shield-get-cookie.response.200.result.expires_attribute`; string, optional)
    - format: `date-time` · example: `"2021-10-02T09:57:54Z"`
  - `http_only_attribute` (`page-shield-get-cookie.response.200.result.http_only_attribute`; boolean, optional)
    - example: `true`
  - `max_age_attribute` (`page-shield-get-cookie.response.200.result.max_age_attribute`; integer, optional)
    - example: `3600`
  - `page_urls` (`page-shield-get-cookie.response.200.result.page_urls`; array of string, optional)
    - example: `["blog.cloudflare.com/page1","blog.cloudflare.com/page2"]`
  - `path_attribute` (`page-shield-get-cookie.response.200.result.path_attribute`; string, optional)
    - example: `"/"`
  - `same_site_attribute` (`page-shield-get-cookie.response.200.result.same_site_attribute`; string, optional)
    - one of `"lax"`, `"strict"`, `"none"` · example: `"strict"`
  - `secure_attribute` (`page-shield-get-cookie.response.200.result.secure_attribute`; boolean, optional)
    - example: `true`
- `errors` (`page-shield-get-cookie.response.200.errors`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-get-cookie.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-get-cookie.response.200.errors.message`; string, required)
- `messages` (`page-shield-get-cookie.response.200.messages`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-get-cookie.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-get-cookie.response.200.messages.message`; string, required)

### 4XX

Get a Client-Side Security cookie response failure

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

- `errors` (`page-shield-get-cookie.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`page-shield-get-cookie.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `messages` (`page-shield-get-cookie.response.4XX.messages`; array of object, optional)
  - example: `[]`
- `result` (`page-shield-get-cookie.response.4XX.result`; object, optional, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/client-side-security/cookies/methods/get/index.md
