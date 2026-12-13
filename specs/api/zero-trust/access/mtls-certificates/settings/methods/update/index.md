---
title: "Update an mTLS certificate's hostname settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an mTLS certificate's hostname settings

Path: API Reference › Zero Trust › Access › Mtls Certificates › Settings

`PUT /{account_or_zone}/{account_or_zone_id}/access/certificates/settings`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/certificates/settings`

Updates an mTLS certificate's hostname settings.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-mtls-authentication-update-an-mtls-certificate-settings.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`access-mtls-authentication-update-an-mtls-certificate-settings.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `settings` (`access-mtls-authentication-update-an-mtls-certificate-settings.settings`; array of object, required)
  - `china_network` (`access-mtls-authentication-update-an-mtls-certificate-settings.settings.china_network`; boolean, required) — Request client certificates for this hostname in China. Can only be set to true if this zone is china network enabled.
    - example: `false`
  - `client_certificate_forwarding` (`access-mtls-authentication-update-an-mtls-certificate-settings.settings.client_certificate_forwarding`; boolean, required) — Client Certificate Forwarding is a feature that takes the client cert provided by the eyeball to the edge, and forwards it to the origin as a HTTP header to allow logging on the origin.
    - example: `true`
  - `hostname` (`access-mtls-authentication-update-an-mtls-certificate-settings.settings.hostname`; string, required) — The hostname that these settings apply to.
    - example: `"admin.example.com"`

## Example request

```json
{
  "settings": [
    {
      "china_network": false,
      "client_certificate_forwarding": true,
      "hostname": "admin.example.com"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust access mtls-certificates settings update \
    --settings <settings>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/certificates/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"settings":[{"china_network":false,"client_certificate_forwarding":true,"hostname":"admin.example.com"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const certificateSettings of client.zeroTrust.access.certificates.settings.update({
  settings: [
    {
      china_network: false,
      client_certificate_forwarding: true,
      hostname: 'admin.example.com',
    },
  ],
  account_id: 'account_id',
})) {
  console.log(certificateSettings.china_network);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.certificates.settings.update(
    settings=[{
        "china_network": False,
        "client_certificate_forwarding": True,
        "hostname": "admin.example.com",
    }],
    account_id="account_id",
)
page = page.result[0]
print(page.china_network)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Access.Certificates.Settings.Update(context.TODO(), zero_trust.AccessCertificateSettingUpdateParams{
    Settings: cloudflare.F([]zero_trust.CertificateSettingsParam{zero_trust.CertificateSettingsParam{
      ChinaNetwork: cloudflare.F(false),
      ClientCertificateForwarding: cloudflare.F(true),
      Hostname: cloudflare.F("admin.example.com"),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_mtls_hostname_settings" "example_zero_trust_access_mtls_hostname_settings" {
  settings = [{
    china_network = false
    client_certificate_forwarding = true
    hostname = "admin.example.com"
  }]
  zone_id = "zone_id"
}

# Import an existing cloudflare_zero_trust_access_mtls_hostname_settings:
# terraform import cloudflare_zero_trust_access_mtls_hostname_settings.example '<{accounts|zones}/{account_id|zone_id}>'
```

## Responses

### 202

Update an mTLS certificates hostname settings response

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
      "china_network": false,
      "client_certificate_forwarding": true,
      "hostname": "admin.example.com"
    }
  ]
}
```

- `errors` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.errors.message`; string, required)
  - `documentation_url` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.errors.documentation_url`; string, optional)
  - `source` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.errors.source`; object, optional)
    - `pointer` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.errors.source.pointer`; string, optional)
- `messages` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.messages.message`; string, required)
  - `documentation_url` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.messages.documentation_url`; string, optional)
  - `source` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.messages.source`; object, optional)
    - `pointer` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.messages.source.pointer`; string, optional)
- `success` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.result_info`; object, optional)
  - `count` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.result`; array of object, optional)
  - `china_network` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.result.china_network`; boolean, required) — Request client certificates for this hostname in China. Can only be set to true if this zone is china network enabled.
    - example: `false`
  - `client_certificate_forwarding` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.result.client_certificate_forwarding`; boolean, required) — Client Certificate Forwarding is a feature that takes the client cert provided by the eyeball to the edge, and forwards it to the origin as a HTTP header to allow logging on the origin.
    - example: `true`
  - `hostname` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.202.result.hostname`; string, required) — The hostname that these settings apply to.
    - example: `"admin.example.com"`

### 4XX

Update an mTLS certificates hostname settings failure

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

- `errors` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-mtls-authentication-update-an-mtls-certificate-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/mtls-certificates/settings/methods/update/index.md
