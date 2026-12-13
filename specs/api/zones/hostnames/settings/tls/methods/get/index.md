---
title: "List TLS setting for hostnames"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List TLS setting for hostnames

Path: API Reference › Zones › Hostnames › Settings › TLS

`GET /zones/{zone_id}/hostnames/settings/{setting_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/hostnames/settings/{setting_id}`

List the requested TLS setting for the hostnames under this zone.

Accepted token permissions (at least one required): `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`per-hostname-tls-settings-list.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `setting_id` (`per-hostname-tls-settings-list.path.setting_id`; string, required) — The TLS Setting name. The value type depends on the setting: - `ciphers`: value is an array of cipher suite strings (e.g., `["ECDHE-RSA-AES128-GCM-SHA256", "AES128-GCM-SHA256"]`). - `min_tls_version`: value is a TLS version string (`"1.0"`, `"1.1"`, `"1.2"`, or `"1.3"`). - `http2`: value is `"on"` or `"off"`.
  - one of `"ciphers"`, `"min_tls_version"`, `"http2"`

## Query parameters

- `page` (`per-hostname-tls-settings-list.query.page`; integer, optional) — Page number, starting at 1. Defaults to 1. Ignored when offset is provided.
  - minimum: `1`
- `per_page` (`per-hostname-tls-settings-list.query.per_page`; integer, optional) — Number of results per page. Defaults to 50 when neither per_page nor limit is provided. Ignored when limit is provided. Values above 1000 are capped at 1000.
  - maximum: `1000` · minimum: `0`
- `limit` (`per-hostname-tls-settings-list.query.limit`; integer, optional) — Alias for per_page. Defaults to 50 when neither per_page nor limit is provided. Takes precedence over per_page. Values above 1000 are capped at 1000.
  - maximum: `1000` · minimum: `0`
- `offset` (`per-hostname-tls-settings-list.query.offset`; integer, optional) — Number of results to skip. Defaults to 0. Takes precedence over page, including when offset is 0.
  - minimum: `0`

## Code samples

### cf CLI

```cf
cf zones hostnames settings tls get <setting-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/hostnames/settings/$SETTING_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const tlsListResponse of client.hostnames.settings.tls.list('ciphers', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(tlsListResponse.created_at);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.hostnames.settings.tls.list(
    setting_id="ciphers",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.created_at)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/hostnames"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Hostnames.Settings.TLS.List(
    context.TODO(),
    hostnames.SettingTLSListParamsSettingIDCiphers,
    hostnames.SettingTLSListParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_hostname_tls_settings" "example_hostname_tls_settings" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  setting_id = "ciphers"
}
```

## Responses

### 200

List per-hostname TLS settings response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 50,
    "total_count": 1,
    "total_pages": 1
  },
  "result": [
    {
      "created_at": "2023-07-10T20:01:50.219171Z",
      "hostname": "app.example.com",
      "status": "pending_deployment",
      "updated_at": "2023-07-10T20:01:50.219171Z",
      "value": [
        "ECDHE-RSA-AES128-GCM-SHA256",
        "AES128-GCM-SHA256"
      ]
    }
  ]
}
```

- `errors` (`per-hostname-tls-settings-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`per-hostname-tls-settings-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`per-hostname-tls-settings-list.response.200.errors.message`; string, required)
  - `documentation_url` (`per-hostname-tls-settings-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`per-hostname-tls-settings-list.response.200.errors.source`; object, optional)
    - `pointer` (`per-hostname-tls-settings-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`per-hostname-tls-settings-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`per-hostname-tls-settings-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`per-hostname-tls-settings-list.response.200.messages.message`; string, required)
  - `documentation_url` (`per-hostname-tls-settings-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`per-hostname-tls-settings-list.response.200.messages.source`; object, optional)
    - `pointer` (`per-hostname-tls-settings-list.response.200.messages.source.pointer`; string, optional)
- `success` (`per-hostname-tls-settings-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`per-hostname-tls-settings-list.response.200.result_info`; object, optional)
  - `count` (`per-hostname-tls-settings-list.response.200.result_info.count`; number, optional)
    - example: `1`
  - `page` (`per-hostname-tls-settings-list.response.200.result_info.page`; number, optional)
    - example: `1`
  - `per_page` (`per-hostname-tls-settings-list.response.200.result_info.per_page`; number, optional)
    - example: `50`
  - `total_count` (`per-hostname-tls-settings-list.response.200.result_info.total_count`; number, optional)
    - example: `1`
  - `total_pages` (`per-hostname-tls-settings-list.response.200.result_info.total_pages`; number, optional) — Total pages available of results.
    - example: `1`
- `result` (`per-hostname-tls-settings-list.response.200.result`; array of object, optional)
  - `created_at` (`per-hostname-tls-settings-list.response.200.result.created_at`; string, optional) — This is the time the tls setting was originally created for this hostname.
    - format: `date-time` · example: `"2023-07-10T20:01:50.219171Z"`
  - `hostname` (`per-hostname-tls-settings-list.response.200.result.hostname`; string, optional) — The hostname for which the tls settings are set.
    - example: `"app.example.com"`
  - `status` (`per-hostname-tls-settings-list.response.200.result.status`; string, optional) — Deployment status for the given tls setting.
    - example: `"pending_deployment"`
  - `updated_at` (`per-hostname-tls-settings-list.response.200.result.updated_at`; string, optional) — This is the time the tls setting was updated.
    - format: `date-time` · example: `"2023-07-10T20:01:50.219171Z"`
  - `value` (`per-hostname-tls-settings-list.response.200.result.value`; tls-certificates-and-hostnames\_value, optional) — The TLS setting value. The type depends on the `setting_id` used in the request path: - `ciphers`: an array of allowed cipher suite strings in BoringSSL format (e.g., `["ECDHE-RSA-AES128-GCM-SHA256", "AES128-GCM-SHA256"]`). - `min_tls_version`: a string indicating the minimum TLS version — one of `"1.0"`, `"1.1"`, `"1.2"`, or `"1.3"` (e.g., `"1.2"`). - `http2`: a string indicating whether HTTP/2 is enabled — `"on"` or `"off"` (e.g., `"on"`).
    - one of the following:
      - `array<string>` — Used when `setting_id` is `ciphers`. An array of allowed cipher suite strings.
      - `string`: one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"` — Used when `setting_id` is `min_tls_version`. The minimum TLS version.
      - `string`: one of `"on"`, `"off"` — Used when `setting_id` is `http2`. Whether HTTP/2 is enabled.

### 4XX

List per-hostname TLS settings response failure.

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
    "per_page": 50,
    "total_count": 1,
    "total_pages": 1
  },
  "result": null
}
```

- `errors` (`per-hostname-tls-settings-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`per-hostname-tls-settings-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`per-hostname-tls-settings-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`per-hostname-tls-settings-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`per-hostname-tls-settings-list.response.4XX.result_info`; object, optional)
  - `count` (`per-hostname-tls-settings-list.response.4XX.result_info.count`; number, optional)
    - example: `1`
  - `page` (`per-hostname-tls-settings-list.response.4XX.result_info.page`; number, optional)
    - example: `1`
  - `per_page` (`per-hostname-tls-settings-list.response.4XX.result_info.per_page`; number, optional)
    - example: `50`
  - `total_count` (`per-hostname-tls-settings-list.response.4XX.result_info.total_count`; number, optional)
    - example: `1`
  - `total_pages` (`per-hostname-tls-settings-list.response.4XX.result_info.total_pages`; number, optional) — Total pages available of results.
    - example: `1`


Source: https://docs.cf-api-docs.workers.dev/api/zones/hostnames/settings/tls/methods/get/index.md
