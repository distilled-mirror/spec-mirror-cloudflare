---
title: "List Keyless SSL Configurations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Keyless SSL Configurations

Path: API Reference › SSL › Keyless Certificates

`GET /zones/{zone_id}/keyless_certificates`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/keyless_certificates`

List all Keyless SSL configurations for a given zone.

Accepted token permissions (at least one required): `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.query.page`; integer, optional) — Page number of Keyless SSL configurations, starting at 1.
  - minimum: `1` · default: `1`
- `per_page` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.query.per_page`; integer, optional) — Number of Keyless SSL configurations per page.
  - maximum: `1000` · minimum: `1` · default: `20`

## Code samples

### cf CLI

```cf
cf ssl keyless-certificates list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/keyless_certificates \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const keylessCertificate of client.keylessCertificates.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(keylessCertificate.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.keyless_certificates.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/keyless_certificates"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.KeylessCertificates.List(context.TODO(), keyless_certificates.KeylessCertificateListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_keyless_certificates" "example_keyless_certificates" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List Keyless SSL Configurations response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "created_on": "2014-01-01T05:20:00Z",
      "enabled": false,
      "host": "example.com",
      "id": "4d2844d2ce78891c34d0b6c0535a291e",
      "modified_on": "2014-01-01T05:20:00Z",
      "name": "example.com Keyless SSL",
      "permissions": [
        "#ssl:read",
        "#ssl:edit"
      ],
      "port": 24008,
      "status": "active",
      "tunnel": {
        "private_ip": "10.0.0.1",
        "vnet_id": "7365377a-85a4-4390-9480-531ef7dc7a3c"
      }
    }
  ]
}
```

- `errors` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.errors.message`; string, required)
  - `documentation_url` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.errors.documentation_url`; string, optional)
  - `source` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.errors.source`; object, optional)
    - `pointer` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.errors.source.pointer`; string, optional)
- `messages` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.messages.message`; string, required)
  - `documentation_url` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.messages.documentation_url`; string, optional)
  - `source` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.messages.source`; object, optional)
    - `pointer` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.messages.source.pointer`; string, optional)
- `success` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result_info`; object, optional)
  - `count` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result`; array of object, optional)
  - `created_on` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result.created_on`; string, required) — When the Keyless SSL was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
  - `enabled` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result.enabled`; boolean, required) — Whether or not the Keyless SSL is on or off.
    - example: `false`
  - `host` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result.host`; string, required) — The keyless SSL name.
    - format: `hostname` · maxLength: `253` · example: `"example.com"`
  - `id` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result.id`; string, required) — Keyless certificate identifier tag.
    - maxLength: `32` · example: `"4d2844d2ce78891c34d0b6c0535a291e"`
  - `modified_on` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result.modified_on`; string, required) — When the Keyless SSL was last modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
  - `name` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result.name`; string, required) — The keyless SSL name.
    - maxLength: `180` · example: `"example.com Keyless SSL"`
  - `permissions` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result.permissions`; array of string, required) — Available permissions for the Keyless SSL for the current user requesting the item.
    - example: `["#ssl:read","#ssl:edit"]`
  - `port` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result.port`; number, required) — The keyless SSL port used to communicate between Cloudflare and the client's Keyless SSL server.
    - maxLength: `65535` · default: `24008` · example: `24008`
  - `status` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result.status`; string, required) — Status of the Keyless SSL.
    - one of `"active"`, `"deleted"` · example: `"active"`
  - `tunnel` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result.tunnel`; object, optional) — Configuration for using Keyless SSL through a Cloudflare Tunnel.
    - `private_ip` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result.tunnel.private_ip`; string, required) — Private IP of the Key Server Host.
      - example: `"10.0.0.1"`
    - `vnet_id` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.200.result.tunnel.vnet_id`; string, required) — Cloudflare Tunnel Virtual Network ID.
      - example: `"7365377a-85a4-4390-9480-531ef7dc7a3c"`

### 4XX

List Keyless SSL Configurations response failure.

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": null
}
```

- `errors` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.4XX.result_info`; object, optional)
  - `count` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`keyless-ssl-for-a-zone-list-keyless-ssl-configurations.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/keyless-certificates/methods/list/index.md
