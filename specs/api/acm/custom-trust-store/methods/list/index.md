---
title: "List Custom Origin Trust Store Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Custom Origin Trust Store Details

Path: API Reference › ACM › Custom Trust Store

`GET /zones/{zone_id}/acm/custom_trust_store`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/acm/custom_trust_store`

Get Custom Origin Trust Store for a Zone.

Accepted token permissions (at least one required): `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`custom-origin-trust-store-list-details.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`custom-origin-trust-store-list-details.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`custom-origin-trust-store-list-details.query.per_page`; number, optional) — Number of records per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `limit` (`custom-origin-trust-store-list-details.query.limit`; integer, optional) — Limit to the number of records returned.
  - example: `10`
- `offset` (`custom-origin-trust-store-list-details.query.offset`; integer, optional) — Offset the results.
  - example: `10`

## Code samples

### cf CLI

```cf
cf acm custom-trust-store list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/acm/custom_trust_store \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const customTrustStore of client.acm.customTrustStore.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(customTrustStore.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.acm.custom_trust_store.list(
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
  "github.com/cloudflare/cloudflare-go/acm"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ACM.CustomTrustStore.List(context.TODO(), acm.CustomTrustStoreListParams{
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
data "cloudflare_custom_origin_trust_store" "example_custom_origin_trust_store" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  custom_origin_trust_store_id = "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"
}

data "cloudflare_custom_origin_trust_stores" "example_custom_origin_trust_stores" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  limit = 10
  offset = 10
}
```

## Responses

### 200

Custom Origin Trust Store Details response.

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
      "certificate": "-----BEGIN CERTIFICATE-----\nMIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...\n-----END CERTIFICATE-----\n",
      "expires_on": "2122-10-29T16:59:47Z",
      "id": "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60",
      "issuer": "GlobalSign",
      "signature": "SHA256WithRSA",
      "status": "active",
      "updated_at": "2014-01-01T05:20:00Z",
      "uploaded_on": "2014-01-01T05:20:00Z"
    }
  ]
}
```

- `errors` (`custom-origin-trust-store-list-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-origin-trust-store-list-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-origin-trust-store-list-details.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-origin-trust-store-list-details.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-origin-trust-store-list-details.response.200.errors.source`; object, optional)
    - `pointer` (`custom-origin-trust-store-list-details.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-origin-trust-store-list-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-origin-trust-store-list-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-origin-trust-store-list-details.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-origin-trust-store-list-details.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-origin-trust-store-list-details.response.200.messages.source`; object, optional)
    - `pointer` (`custom-origin-trust-store-list-details.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-origin-trust-store-list-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`custom-origin-trust-store-list-details.response.200.result_info`; object, optional)
  - `count` (`custom-origin-trust-store-list-details.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`custom-origin-trust-store-list-details.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`custom-origin-trust-store-list-details.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`custom-origin-trust-store-list-details.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`custom-origin-trust-store-list-details.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`custom-origin-trust-store-list-details.response.200.result`; array of object, optional)
  - `certificate` (`custom-origin-trust-store-list-details.response.200.result.certificate`; string, required) — The root CA certificate in PEM format. Only root CA certificates are accepted; intermediate and leaf certificates are not supported.
    - example: `"-----BEGIN CERTIFICATE-----\nMIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...\n-----END CERTIFICATE-----\n"`
  - `expires_on` (`custom-origin-trust-store-list-details.response.200.result.expires_on`; string, required) — When the certificate expires.
    - format: `date-time` · example: `"2122-10-29T16:59:47Z"`
  - `id` (`custom-origin-trust-store-list-details.response.200.result.id`; string, required) — Certificate identifier tag.
    - maxLength: `36` · example: `"2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"`
  - `issuer` (`custom-origin-trust-store-list-details.response.200.result.issuer`; string, required) — The certificate authority that issued the certificate.
    - example: `"GlobalSign"`
  - `signature` (`custom-origin-trust-store-list-details.response.200.result.signature`; string, required) — The type of hash used for the certificate.
    - example: `"SHA256WithRSA"`
  - `status` (`custom-origin-trust-store-list-details.response.200.result.status`; string, required) — Status of the zone's custom SSL.
    - one of `"initializing"`, `"pending_deployment"`, `"active"`, `"pending_deletion"`, `"deleted"`, `"expired"` · example: `"active"`
  - `uploaded_on` (`custom-origin-trust-store-list-details.response.200.result.uploaded_on`; string, required) — When the certificate was uploaded to Cloudflare.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
  - `updated_at` (`custom-origin-trust-store-list-details.response.200.result.updated_at`; string, optional) — When the certificate was last modified. Only returned when uploading a certificate.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`

### 4XX

Custom Origin Trust Store response failure.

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

- `errors` (`custom-origin-trust-store-list-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-origin-trust-store-list-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`custom-origin-trust-store-list-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`custom-origin-trust-store-list-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`custom-origin-trust-store-list-details.response.4XX.result_info`; object, optional)
  - `count` (`custom-origin-trust-store-list-details.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`custom-origin-trust-store-list-details.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`custom-origin-trust-store-list-details.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`custom-origin-trust-store-list-details.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`custom-origin-trust-store-list-details.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/acm/custom-trust-store/methods/list/index.md
