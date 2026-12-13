---
title: "List custom pages"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List custom pages

Path: API Reference › Zero Trust › Access › Custom Pages

`GET /accounts/{account_id}/access/custom_pages`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/custom_pages`

List custom pages

Accepted token permissions (at least one required): `Access: Custom Pages Write`, `Access: Custom Pages Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-custom-pages-list-custom-pages.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`access-custom-pages-list-custom-pages.query.page`; integer, optional) — Page number of results.
  - default: `1`
- `per_page` (`access-custom-pages-list-custom-pages.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `1000` · minimum: `1` · default: `50`

## Code samples

### cf CLI

```cf
cf zero-trust access custom-pages list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/custom_pages \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const customPageWithoutHTML of client.zeroTrust.access.customPages.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(customPageWithoutHTML.uid);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.custom_pages.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.uid)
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
  page, err := client.ZeroTrust.Access.CustomPages.List(context.TODO(), zero_trust.AccessCustomPageListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_access_custom_pages" "example_zero_trust_access_custom_pages" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List custom pages response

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
      "app_count": 0,
      "contract_version": 0,
      "created_at": "2014-01-01T05:20:00.12345Z",
      "name": "string",
      "type": "identity_denied",
      "uid": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "updated_at": "2014-01-01T05:20:00.12345Z",
      "warnings": [
        {
          "message": "string",
          "ref": "string",
          "tier": "string"
        }
      ]
    }
  ]
}
```

- `errors` (`access-custom-pages-list-custom-pages.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-custom-pages-list-custom-pages.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-custom-pages-list-custom-pages.response.200.errors.message`; string, required)
  - `documentation_url` (`access-custom-pages-list-custom-pages.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-custom-pages-list-custom-pages.response.200.errors.source`; object, optional)
    - `pointer` (`access-custom-pages-list-custom-pages.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-custom-pages-list-custom-pages.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-custom-pages-list-custom-pages.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-custom-pages-list-custom-pages.response.200.messages.message`; string, required)
  - `documentation_url` (`access-custom-pages-list-custom-pages.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-custom-pages-list-custom-pages.response.200.messages.source`; object, optional)
    - `pointer` (`access-custom-pages-list-custom-pages.response.200.messages.source.pointer`; string, optional)
- `success` (`access-custom-pages-list-custom-pages.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`access-custom-pages-list-custom-pages.response.200.result_info`; object, optional)
  - `count` (`access-custom-pages-list-custom-pages.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`access-custom-pages-list-custom-pages.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`access-custom-pages-list-custom-pages.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`access-custom-pages-list-custom-pages.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`access-custom-pages-list-custom-pages.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`access-custom-pages-list-custom-pages.response.200.result`; array of object, optional)
  - `name` (`access-custom-pages-list-custom-pages.response.200.result.name`; string, required) — Custom page name.
  - `type` (`access-custom-pages-list-custom-pages.response.200.result.type`; string, required) — Custom page type.
    - one of `"identity_denied"`, `"forbidden"`, `"login"`, `"interstitial"`
  - `app_count` (`access-custom-pages-list-custom-pages.response.200.result.app_count`; integer, optional) — Number of apps the custom page is assigned to.
  - `contract_version` (`access-custom-pages-list-custom-pages.response.200.result.contract_version`; integer, optional) — Contract version of the page's Liquid template. Present (>= 1) marks a sanitized template; absent or 0 marks a legacy page served verbatim.
  - `created_at` (`access-custom-pages-list-custom-pages.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `uid` (`access-custom-pages-list-custom-pages.response.200.result.uid`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `updated_at` (`access-custom-pages-list-custom-pages.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `warnings` (`access-custom-pages-list-custom-pages.response.200.result.warnings`; array of object, optional) — Advisory validation findings returned when creating or updating a template. Omitted when empty.
    - `message` (`access-custom-pages-list-custom-pages.response.200.result.warnings.message`; string, required) — Human-readable description of the finding.
    - `tier` (`access-custom-pages-list-custom-pages.response.200.result.warnings.tier`; string, required) — The validation tier that produced the finding (e.g. html, liquid).
    - `ref` (`access-custom-pages-list-custom-pages.response.200.result.warnings.ref`; string, optional) — Optional pointer to the part of the template the finding refers to.

### 4XX

List custom pages response failure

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

- `errors` (`access-custom-pages-list-custom-pages.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-custom-pages-list-custom-pages.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-custom-pages-list-custom-pages.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-custom-pages-list-custom-pages.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/custom-pages/methods/list/index.md
