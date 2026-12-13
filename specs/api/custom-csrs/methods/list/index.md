---
title: "List Custom CSRs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Custom CSRs

Path: API Reference › Custom CSRs

`GET /{account_or_zone}/{account_or_zone_id}/custom_csrs`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/custom_csrs`

List all custom Certificate Signing Requests (CSRs) for an account or zone.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`custom-csrs-for-an-account-list-custom-csrs.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`custom-csrs-for-an-account-list-custom-csrs.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`custom-csrs-for-an-account-list-custom-csrs.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`custom-csrs-for-an-account-list-custom-csrs.query.per_page`; number, optional) — Number of custom CSRs per page.
  - maximum: `50` · minimum: `5` · default: `50`
- `order` (`custom-csrs-for-an-account-list-custom-csrs.query.order`; string, optional) — The field to sort the returned custom CSRs by.
  - one of `"name"`, `"account_tag"`, `"created_at"` · default: `"created_at"`
- `direction` (`custom-csrs-for-an-account-list-custom-csrs.query.direction`; string, optional) — The direction to sort by.
  - one of `"asc"`, `"desc"` · default: `"asc"`

## Code samples

### cf CLI

```cf
cf custom-csrs list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/custom_csrs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const customCsrListResponse of client.customCsrs.list({ account_id: 'account_id' })) {
  console.log(customCsrListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.custom_csrs.list(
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
  "github.com/cloudflare/cloudflare-go/custom_csrs"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.CustomCsrs.List(context.TODO(), custom_csrs.CustomCsrListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_custom_csr" "example_custom_csr" {
  custom_csr_id = "7b163417-1d2b-4c84-a38a-2fb7a0cd7752"
  account_id = "account_id"
  zone_id = "zone_id"
}

data "cloudflare_custom_csrs" "example_custom_csrs" {
  account_id = "account_id"
  zone_id = "zone_id"
}
```

## Responses

### 200

List Custom CSRs response.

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
      "account_tag": "23e087bd19bc1d40ae95b6f297263ceb",
      "common_name": "example.com",
      "country": "US",
      "created_at": "2024-01-15T10:30:00Z",
      "csr": "-----BEGIN CERTIFICATE REQUEST-----\nMIICYzCCAUsCAQAwHj...",
      "description": "CSR for example.com wildcard",
      "id": "7b163417-1d2b-4c84-a38a-2fb7a0cd7752",
      "key_type": "rsa2048",
      "locality": "San Francisco",
      "name": "My Custom CSR",
      "organization": "Cloudflare, Inc.",
      "organizational_unit": "Engineering",
      "sans": [
        "example.com",
        "www.example.com"
      ],
      "state": "California"
    }
  ]
}
```

- `errors` (`custom-csrs-for-an-account-list-custom-csrs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-csrs-for-an-account-list-custom-csrs.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-csrs-for-an-account-list-custom-csrs.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-csrs-for-an-account-list-custom-csrs.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-csrs-for-an-account-list-custom-csrs.response.200.errors.source`; object, optional)
    - `pointer` (`custom-csrs-for-an-account-list-custom-csrs.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-csrs-for-an-account-list-custom-csrs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-csrs-for-an-account-list-custom-csrs.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-csrs-for-an-account-list-custom-csrs.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-csrs-for-an-account-list-custom-csrs.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-csrs-for-an-account-list-custom-csrs.response.200.messages.source`; object, optional)
    - `pointer` (`custom-csrs-for-an-account-list-custom-csrs.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-csrs-for-an-account-list-custom-csrs.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result_info`; object, optional)
  - `count` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result`; array of object, optional)
  - `created_at` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result.created_at`; string, required) — When the CSR was created.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `id` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result.id`; string, required) — Custom CSR identifier tag.
    - maxLength: `36` · example: `"7b163417-1d2b-4c84-a38a-2fb7a0cd7752"`
  - `key_type` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result.key_type`; string, required) — The key algorithm used to generate the CSR.
    - one of `"rsa2048"`, `"p256v1"` · example: `"rsa2048"`
  - `account_tag` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result.account_tag`; string, optional) — Account identifier associated with this CSR.
    - example: `"23e087bd19bc1d40ae95b6f297263ceb"`
  - `common_name` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result.common_name`; string, optional) — The common name (domain) for the CSR.
    - maxLength: `64` · example: `"example.com"`
  - `country` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result.country`; string, optional) — Two-letter ISO 3166-1 alpha-2 country code.
    - example: `"US"`
  - `csr` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result.csr`; string, optional) — The PEM-encoded Certificate Signing Request.
    - example: `"-----BEGIN CERTIFICATE REQUEST-----\nMIICYzCCAUsCAQAwHj..."`
  - `description` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result.description`; string, optional) — Optional description for the CSR.
    - example: `"CSR for example.com wildcard"`
  - `locality` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result.locality`; string, optional) — City or locality name.
    - example: `"San Francisco"`
  - `name` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result.name`; string, optional) — Human-readable name for the CSR.
    - example: `"My Custom CSR"`
  - `organization` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result.organization`; string, optional) — Organization name.
    - example: `"Cloudflare, Inc."`
  - `organizational_unit` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result.organizational_unit`; string, optional) — Organizational unit name.
    - example: `"Engineering"`
  - `sans` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result.sans`; array of string, optional) — Subject Alternative Names included in the CSR.
    - example: `["example.com","www.example.com"]`
  - `state` (`custom-csrs-for-an-account-list-custom-csrs.response.200.result.state`; string, optional) — State or province name.
    - example: `"California"`

### 4XX

List Custom CSRs response failure.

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

- `errors` (`custom-csrs-for-an-account-list-custom-csrs.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-csrs-for-an-account-list-custom-csrs.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`custom-csrs-for-an-account-list-custom-csrs.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`custom-csrs-for-an-account-list-custom-csrs.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`custom-csrs-for-an-account-list-custom-csrs.response.4XX.result_info`; object, optional)
  - `count` (`custom-csrs-for-an-account-list-custom-csrs.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`custom-csrs-for-an-account-list-custom-csrs.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`custom-csrs-for-an-account-list-custom-csrs.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`custom-csrs-for-an-account-list-custom-csrs.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`custom-csrs-for-an-account-list-custom-csrs.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/custom-csrs/methods/list/index.md
