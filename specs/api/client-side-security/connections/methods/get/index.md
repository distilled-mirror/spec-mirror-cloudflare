---
title: "Get a detected connection"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a detected connection

Path: API Reference › Client Side Security › Connections

`GET /zones/{zone_id}/page_shield/connections/{connection_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/page_shield/connections/{connection_id}`

Returns a webpage connection detected on the zone by connection ID.

Accepted token permissions (at least one required): `Page Shield`, `Domain Page Shield Read`, `Domain Page Shield`, `Page Shield Read`, `Zone Settings Write`, `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`page-shield-get-connection.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `connection_id` (`page-shield-get-connection.path.connection_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf client-side-security connections get <connection-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/page_shield/connections/$CONNECTION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const connection = await client.pageShield.connections.get('023e105f4ecef8ad9ca31a8372d0c353', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(connection.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
connection = client.page_shield.connections.get(
    connection_id="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(connection.id)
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
  connection, err := client.PageShield.Connections.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    page_shield.ConnectionGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", connection.ID)
}

```

### Terraform

```terraform
data "cloudflare_page_shield_connections" "example_page_shield_connections" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  connection_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get a Client-Side Security connection response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "added_at": "2021-08-18T10:51:10.09615Z",
    "domain_reported_malicious": false,
    "first_page_url": "blog.cloudflare.com/page",
    "first_seen_at": "2021-08-18T10:51:08Z",
    "host": "blog.cloudflare.com",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "last_seen_at": "2021-09-02T09:57:54Z",
    "malicious_domain_categories": [
      "Malware"
    ],
    "malicious_url_categories": [
      "Malware"
    ],
    "page_urls": [
      "blog.cloudflare.com/page1",
      "blog.cloudflare.com/page2"
    ],
    "url": "https://cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/4.6.0/js/bootstrap.min.js",
    "url_contains_cdn_cgi_path": false,
    "url_reported_malicious": false
  }
}
```

- `success` (`page-shield-get-connection.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`page-shield-get-connection.response.200.result`; object, required)
  - `added_at` (`page-shield-get-connection.response.200.result.added_at`; string, required)
    - format: `date-time` · example: `"2021-08-18T10:51:10.09615Z"`
  - `first_seen_at` (`page-shield-get-connection.response.200.result.first_seen_at`; string, required)
    - format: `date-time` · example: `"2021-08-18T10:51:08Z"`
  - `host` (`page-shield-get-connection.response.200.result.host`; string, required)
    - example: `"blog.cloudflare.com"`
  - `id` (`page-shield-get-connection.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `last_seen_at` (`page-shield-get-connection.response.200.result.last_seen_at`; string, required)
    - format: `date-time` · example: `"2021-09-02T09:57:54Z"`
  - `url` (`page-shield-get-connection.response.200.result.url`; string, required)
    - example: `"https://cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/4.6.0/js/bootstrap.min.js"`
  - `url_contains_cdn_cgi_path` (`page-shield-get-connection.response.200.result.url_contains_cdn_cgi_path`; boolean, required)
    - example: `false`
  - `domain_reported_malicious` (`page-shield-get-connection.response.200.result.domain_reported_malicious`; boolean, optional)
    - example: `false`
  - `first_page_url` (`page-shield-get-connection.response.200.result.first_page_url`; string, optional)
    - example: `"blog.cloudflare.com/page"`
  - `malicious_domain_categories` (`page-shield-get-connection.response.200.result.malicious_domain_categories`; array of string, optional)
    - example: `["Malware"]`
  - `malicious_url_categories` (`page-shield-get-connection.response.200.result.malicious_url_categories`; array of string, optional)
    - example: `["Malware"]`
  - `page_urls` (`page-shield-get-connection.response.200.result.page_urls`; array of string, optional)
    - example: `["blog.cloudflare.com/page1","blog.cloudflare.com/page2"]`
  - `url_reported_malicious` (`page-shield-get-connection.response.200.result.url_reported_malicious`; boolean, optional)
    - example: `false`
- `errors` (`page-shield-get-connection.response.200.errors`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-get-connection.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-get-connection.response.200.errors.message`; string, required)
- `messages` (`page-shield-get-connection.response.200.messages`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-get-connection.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-get-connection.response.200.messages.message`; string, required)

### 4XX

Get a Client-Side Security connection response failure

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

- `errors` (`page-shield-get-connection.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`page-shield-get-connection.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `messages` (`page-shield-get-connection.response.4XX.messages`; array of object, optional)
  - example: `[]`
- `result` (`page-shield-get-connection.response.4XX.result`; object, optional, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/client-side-security/connections/methods/get/index.md
