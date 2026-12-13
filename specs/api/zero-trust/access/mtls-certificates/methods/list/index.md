---
title: "List mTLS certificates"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List mTLS certificates

Path: API Reference › Zero Trust › Access › Mtls Certificates

`GET /{account_or_zone}/{account_or_zone_id}/access/certificates`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/certificates`

Lists all mTLS root certificates.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-mtls-authentication-list-mtls-certificates.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`access-mtls-authentication-list-mtls-certificates.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`access-mtls-authentication-list-mtls-certificates.query.page`; integer, optional) — Page number of results.
  - default: `1`
- `per_page` (`access-mtls-authentication-list-mtls-certificates.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `1000` · minimum: `1` · default: `50`

## Code samples

### cf CLI

```cf
cf zero-trust access mtls-certificates list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/certificates \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const certificate of client.zeroTrust.access.certificates.list({
  account_id: 'account_id',
})) {
  console.log(certificate.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.certificates.list(
    account_id="account_id",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Access.Certificates.List(context.TODO(), zero_trust.AccessCertificateListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_access_mtls_certificates" "example_zero_trust_access_mtls_certificates" {
  account_id = "account_id"
  zone_id = "zone_id"
}
```

## Responses

### 200

List mTLS certificates response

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
      "associated_hostnames": [
        "admin.example.com"
      ],
      "created_at": "2014-01-01T05:20:00.12345Z",
      "expires_on": "2014-01-01T05:20:00.12345Z",
      "fingerprint": "MD5 Fingerprint=1E:80:0F:7A:FD:31:55:96:DE:D5:CB:E2:F0:91:F6:91",
      "id": "string",
      "name": "Allow devs",
      "updated_at": "2014-01-01T05:20:00.12345Z"
    }
  ]
}
```

- `errors` (`access-mtls-authentication-list-mtls-certificates.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-mtls-authentication-list-mtls-certificates.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-mtls-authentication-list-mtls-certificates.response.200.errors.message`; string, required)
  - `documentation_url` (`access-mtls-authentication-list-mtls-certificates.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-mtls-authentication-list-mtls-certificates.response.200.errors.source`; object, optional)
    - `pointer` (`access-mtls-authentication-list-mtls-certificates.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-mtls-authentication-list-mtls-certificates.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-mtls-authentication-list-mtls-certificates.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-mtls-authentication-list-mtls-certificates.response.200.messages.message`; string, required)
  - `documentation_url` (`access-mtls-authentication-list-mtls-certificates.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-mtls-authentication-list-mtls-certificates.response.200.messages.source`; object, optional)
    - `pointer` (`access-mtls-authentication-list-mtls-certificates.response.200.messages.source.pointer`; string, optional)
- `success` (`access-mtls-authentication-list-mtls-certificates.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`access-mtls-authentication-list-mtls-certificates.response.200.result_info`; object, optional)
  - `count` (`access-mtls-authentication-list-mtls-certificates.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`access-mtls-authentication-list-mtls-certificates.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`access-mtls-authentication-list-mtls-certificates.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`access-mtls-authentication-list-mtls-certificates.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`access-mtls-authentication-list-mtls-certificates.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`access-mtls-authentication-list-mtls-certificates.response.200.result`; array of object, optional)
  - `associated_hostnames` (`access-mtls-authentication-list-mtls-certificates.response.200.result.associated_hostnames`; array of string, optional) — The hostnames of the applications that will use this certificate.
  - `created_at` (`access-mtls-authentication-list-mtls-certificates.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `expires_on` (`access-mtls-authentication-list-mtls-certificates.response.200.result.expires_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `fingerprint` (`access-mtls-authentication-list-mtls-certificates.response.200.result.fingerprint`; string, optional) — The MD5 fingerprint of the certificate.
    - example: `"MD5 Fingerprint=1E:80:0F:7A:FD:31:55:96:DE:D5:CB:E2:F0:91:F6:91"`
  - `id` (`access-mtls-authentication-list-mtls-certificates.response.200.result.id`; string, optional) — The ID of the application that will use this certificate.
  - `name` (`access-mtls-authentication-list-mtls-certificates.response.200.result.name`; string, optional) — The name of the certificate.
    - example: `"Allow devs"`
  - `updated_at` (`access-mtls-authentication-list-mtls-certificates.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

List mTLS certificates response failure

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

- `errors` (`access-mtls-authentication-list-mtls-certificates.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-mtls-authentication-list-mtls-certificates.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-mtls-authentication-list-mtls-certificates.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-mtls-authentication-list-mtls-certificates.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/mtls-certificates/methods/list/index.md
