---
title: "Get a custom page"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a custom page

Path: API Reference › Zero Trust › Access › Custom Pages

`GET /accounts/{account_id}/access/custom_pages/{custom_page_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/custom_pages/{custom_page_id}`

Fetches a custom page and also returns its HTML.

Accepted token permissions (at least one required): `Access: Custom Pages Write`, `Access: Custom Pages Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `custom_page_id` (`access-custom-pages-get-a-custom-page.path.custom_page_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`access-custom-pages-get-a-custom-page.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access custom-pages get <custom-page-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/custom_pages/$CUSTOM_PAGE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customPage = await client.zeroTrust.access.customPages.get(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(customPage.uid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_page = client.zero_trust.access.custom_pages.get(
    custom_page_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(custom_page.uid)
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
  customPage, err := client.ZeroTrust.Access.CustomPages.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessCustomPageGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customPage.UID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_custom_page" "example_zero_trust_access_custom_page" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  custom_html = "<html><body><h1>Access Denied</h1></body></html>"
  name = "name"
  type = "identity_denied"
  contract_version = 0
}

# Import an existing cloudflare_zero_trust_access_custom_page:
# terraform import cloudflare_zero_trust_access_custom_page.example '<account_id>/<custom_page_id>'

data "cloudflare_zero_trust_access_custom_page" "example_zero_trust_access_custom_page" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  custom_page_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
}
```

## Responses

### 200

Get a custom page response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "app_count": 0,
    "contract_version": 0,
    "created_at": "2014-01-01T05:20:00.12345Z",
    "custom_html": "<html><body><h1>Access Denied</h1></body></html>",
    "name": "string",
    "type": "identity_denied",
    "uid": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`access-custom-pages-get-a-custom-page.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-custom-pages-get-a-custom-page.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-custom-pages-get-a-custom-page.response.200.errors.message`; string, required)
  - `documentation_url` (`access-custom-pages-get-a-custom-page.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-custom-pages-get-a-custom-page.response.200.errors.source`; object, optional)
    - `pointer` (`access-custom-pages-get-a-custom-page.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-custom-pages-get-a-custom-page.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-custom-pages-get-a-custom-page.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-custom-pages-get-a-custom-page.response.200.messages.message`; string, required)
  - `documentation_url` (`access-custom-pages-get-a-custom-page.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-custom-pages-get-a-custom-page.response.200.messages.source`; object, optional)
    - `pointer` (`access-custom-pages-get-a-custom-page.response.200.messages.source.pointer`; string, optional)
- `success` (`access-custom-pages-get-a-custom-page.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-custom-pages-get-a-custom-page.response.200.result`; object, optional)
  - `custom_html` (`access-custom-pages-get-a-custom-page.response.200.result.custom_html`; string, required) — Custom page HTML.
    - example: `"<html><body><h1>Access Denied</h1></body></html>"`
  - `name` (`access-custom-pages-get-a-custom-page.response.200.result.name`; string, required) — Custom page name.
  - `type` (`access-custom-pages-get-a-custom-page.response.200.result.type`; string, required) — Custom page type.
    - one of `"identity_denied"`, `"forbidden"`, `"login"`, `"interstitial"`
  - `app_count` (`access-custom-pages-get-a-custom-page.response.200.result.app_count`; integer, optional) — Number of apps the custom page is assigned to.
  - `contract_version` (`access-custom-pages-get-a-custom-page.response.200.result.contract_version`; integer, optional) — Contract version of the page's Liquid template. Present (>= 1) marks a sanitized template; absent or 0 marks a legacy page served verbatim.
  - `created_at` (`access-custom-pages-get-a-custom-page.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `uid` (`access-custom-pages-get-a-custom-page.response.200.result.uid`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `updated_at` (`access-custom-pages-get-a-custom-page.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Get a custom page response failure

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

- `errors` (`access-custom-pages-get-a-custom-page.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-custom-pages-get-a-custom-page.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-custom-pages-get-a-custom-page.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-custom-pages-get-a-custom-page.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/custom-pages/methods/get/index.md
