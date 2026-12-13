---
title: "Update a custom page"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a custom page

Path: API Reference › Zero Trust › Access › Custom Pages

`PUT /accounts/{account_id}/access/custom_pages/{custom_page_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/custom_pages/{custom_page_id}`

Update a custom page

Accepted token permissions (at least one required): `Access: Custom Pages Write`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `custom_page_id` (`access-custom-pages-update-a-custom-page.path.custom_page_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`access-custom-pages-update-a-custom-page.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `custom_html` (`access-custom-pages-update-a-custom-page.custom_html`; string, required) — Custom page HTML.
  - example: `"<html><body><h1>Access Denied</h1></body></html>"`
- `name` (`access-custom-pages-update-a-custom-page.name`; string, required) — Custom page name.
- `type` (`access-custom-pages-update-a-custom-page.type`; string, required) — Custom page type.
  - one of `"identity_denied"`, `"forbidden"`, `"login"`, `"interstitial"`
- `app_count` (`access-custom-pages-update-a-custom-page.app_count`; integer, optional) — Number of apps the custom page is assigned to.
- `contract_version` (`access-custom-pages-update-a-custom-page.contract_version`; integer, optional) — Contract version of the page's Liquid template. Present (>= 1) marks a sanitized template; absent or 0 marks a legacy page served verbatim.
- `created_at` (`access-custom-pages-update-a-custom-page.created_at`; string, optional)
  - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `uid` (`access-custom-pages-update-a-custom-page.uid`; string, optional) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `updated_at` (`access-custom-pages-update-a-custom-page.updated_at`; string, optional)
  - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

## Example request

```json
{
  "app_count": 0,
  "contract_version": 0,
  "created_at": "2014-01-01T05:20:00.12345Z",
  "custom_html": "<html><body><h1>Access Denied</h1></body></html>",
  "name": "string",
  "type": "identity_denied",
  "uid": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
  "updated_at": "2014-01-01T05:20:00.12345Z"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust access custom-pages update <custom-page-id> \
    --custom-html <custom-html> \
    --name <name> \
    --type <type>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/custom_pages/$CUSTOM_PAGE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"custom_html":"<html><body><h1>Access Denied</h1></body></html>","name":"<name>","type":"identity_denied"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customPageWithoutHTML = await client.zeroTrust.access.customPages.update(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    custom_html: '<html><body><h1>Access Denied</h1></body></html>',
    name: 'name',
    type: 'identity_denied',
  },
);

console.log(customPageWithoutHTML.uid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_page_without_html = client.zero_trust.access.custom_pages.update(
    custom_page_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    custom_html="<html><body><h1>Access Denied</h1></body></html>",
    name="name",
    type="identity_denied",
)
print(custom_page_without_html.uid)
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
  customPageWithoutHTML, err := client.ZeroTrust.Access.CustomPages.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessCustomPageUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      CustomPage: zero_trust.CustomPageParam{
        CustomHTML: cloudflare.F("<html><body><h1>Access Denied</h1></body></html>"),
        Name: cloudflare.F("name"),
        Type: cloudflare.F(zero_trust.CustomPageTypeIdentityDenied),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customPageWithoutHTML.UID)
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
```

## Responses

### 200

Update a custom page response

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
}
```

- `errors` (`access-custom-pages-update-a-custom-page.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-custom-pages-update-a-custom-page.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-custom-pages-update-a-custom-page.response.200.errors.message`; string, required)
  - `documentation_url` (`access-custom-pages-update-a-custom-page.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-custom-pages-update-a-custom-page.response.200.errors.source`; object, optional)
    - `pointer` (`access-custom-pages-update-a-custom-page.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-custom-pages-update-a-custom-page.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-custom-pages-update-a-custom-page.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-custom-pages-update-a-custom-page.response.200.messages.message`; string, required)
  - `documentation_url` (`access-custom-pages-update-a-custom-page.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-custom-pages-update-a-custom-page.response.200.messages.source`; object, optional)
    - `pointer` (`access-custom-pages-update-a-custom-page.response.200.messages.source.pointer`; string, optional)
- `success` (`access-custom-pages-update-a-custom-page.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-custom-pages-update-a-custom-page.response.200.result`; object, optional)
  - `name` (`access-custom-pages-update-a-custom-page.response.200.result.name`; string, required) — Custom page name.
  - `type` (`access-custom-pages-update-a-custom-page.response.200.result.type`; string, required) — Custom page type.
    - one of `"identity_denied"`, `"forbidden"`, `"login"`, `"interstitial"`
  - `app_count` (`access-custom-pages-update-a-custom-page.response.200.result.app_count`; integer, optional) — Number of apps the custom page is assigned to.
  - `contract_version` (`access-custom-pages-update-a-custom-page.response.200.result.contract_version`; integer, optional) — Contract version of the page's Liquid template. Present (>= 1) marks a sanitized template; absent or 0 marks a legacy page served verbatim.
  - `created_at` (`access-custom-pages-update-a-custom-page.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `uid` (`access-custom-pages-update-a-custom-page.response.200.result.uid`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `updated_at` (`access-custom-pages-update-a-custom-page.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `warnings` (`access-custom-pages-update-a-custom-page.response.200.result.warnings`; array of object, optional) — Advisory validation findings returned when creating or updating a template. Omitted when empty.
    - `message` (`access-custom-pages-update-a-custom-page.response.200.result.warnings.message`; string, required) — Human-readable description of the finding.
    - `tier` (`access-custom-pages-update-a-custom-page.response.200.result.warnings.tier`; string, required) — The validation tier that produced the finding (e.g. html, liquid).
    - `ref` (`access-custom-pages-update-a-custom-page.response.200.result.warnings.ref`; string, optional) — Optional pointer to the part of the template the finding refers to.

### 422

Template failed content validation; the verdict rides in the result.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "errors": [
      {
        "message": "string",
        "ref": "string",
        "tier": "string"
      }
    ],
    "page_type": "identity_denied",
    "version": 0,
    "warnings": [
      {
        "message": "string",
        "ref": "string",
        "tier": "string"
      }
    ]
  }
}
```

- `errors` (`access-custom-pages-update-a-custom-page.response.422.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-custom-pages-update-a-custom-page.response.422.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-custom-pages-update-a-custom-page.response.422.errors.message`; string, required)
  - `documentation_url` (`access-custom-pages-update-a-custom-page.response.422.errors.documentation_url`; string, optional)
  - `source` (`access-custom-pages-update-a-custom-page.response.422.errors.source`; object, optional)
    - `pointer` (`access-custom-pages-update-a-custom-page.response.422.errors.source.pointer`; string, optional)
- `messages` (`access-custom-pages-update-a-custom-page.response.422.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-custom-pages-update-a-custom-page.response.422.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-custom-pages-update-a-custom-page.response.422.messages.message`; string, required)
  - `documentation_url` (`access-custom-pages-update-a-custom-page.response.422.messages.documentation_url`; string, optional)
  - `source` (`access-custom-pages-update-a-custom-page.response.422.messages.source`; object, optional)
    - `pointer` (`access-custom-pages-update-a-custom-page.response.422.messages.source.pointer`; string, optional)
- `success` (`access-custom-pages-update-a-custom-page.response.422.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-custom-pages-update-a-custom-page.response.422.result`; object, optional) — The result of validating a template's content.
  - `errors` (`access-custom-pages-update-a-custom-page.response.422.result.errors`; array of object, required) — Blocking findings; a non-empty list means the template cannot be published.
    - `message` (`access-custom-pages-update-a-custom-page.response.422.result.errors.message`; string, required) — Human-readable description of the finding.
    - `tier` (`access-custom-pages-update-a-custom-page.response.422.result.errors.tier`; string, required) — The validation tier that produced the finding (e.g. html, liquid).
    - `ref` (`access-custom-pages-update-a-custom-page.response.422.result.errors.ref`; string, optional) — Optional pointer to the part of the template the finding refers to.
  - `page_type` (`access-custom-pages-update-a-custom-page.response.422.result.page_type`; string, required) — Custom page type.
    - one of `"identity_denied"`, `"forbidden"`, `"login"`, `"interstitial"`
  - `version` (`access-custom-pages-update-a-custom-page.response.422.result.version`; integer, required) — The contract version the template was validated against.
  - `warnings` (`access-custom-pages-update-a-custom-page.response.422.result.warnings`; array of object, required) — Advisory findings that do not block publishing.
    - `message` (`access-custom-pages-update-a-custom-page.response.422.result.warnings.message`; string, required) — Human-readable description of the finding.
    - `tier` (`access-custom-pages-update-a-custom-page.response.422.result.warnings.tier`; string, required) — The validation tier that produced the finding (e.g. html, liquid).
    - `ref` (`access-custom-pages-update-a-custom-page.response.422.result.warnings.ref`; string, optional) — Optional pointer to the part of the template the finding refers to.

### 4XX

Update a custom page response failure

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

- `errors` (`access-custom-pages-update-a-custom-page.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-custom-pages-update-a-custom-page.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-custom-pages-update-a-custom-page.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-custom-pages-update-a-custom-page.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/custom-pages/methods/update/index.md
