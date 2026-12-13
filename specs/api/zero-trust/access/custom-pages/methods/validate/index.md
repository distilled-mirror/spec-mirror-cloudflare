---
title: "Validate a custom page template"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Validate a custom page template

Path: API Reference › Zero Trust › Access › Custom Pages

`POST /accounts/{account_id}/access/custom_pages/validate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/custom_pages/validate`

Validate a Liquid template and return its errors and warnings without persisting it.

Accepted token permissions (at least one required): `Access: Custom Pages Write`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-custom-pages-validate-a-custom-page-template.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `template` (`access-custom-pages-validate-a-custom-page-template.template`; string, required) — The Liquid template to validate.
- `type` (`access-custom-pages-validate-a-custom-page-template.type`; string, required) — Custom page type.
  - one of `"identity_denied"`, `"forbidden"`, `"login"`, `"interstitial"`
- `version` (`access-custom-pages-validate-a-custom-page-template.version`; integer, optional) — Contract version to validate against; omit for the latest.

## Example request

```json
{
  "template": "string",
  "type": "identity_denied",
  "version": 0
}
```

## Code samples

### cf CLI

```cf
cf zero-trust access custom-pages validate \
    --template <template> \
    --type <type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/custom_pages/validate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"template":"<template>","type":"identity_denied"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.access.customPages.validate({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  template: 'template',
  type: 'identity_denied',
});

console.log(response.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.access.custom_pages.validate(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    template="template",
    type="identity_denied",
)
print(response.errors)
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
  response, err := client.ZeroTrust.Access.CustomPages.Validate(context.TODO(), zero_trust.AccessCustomPageValidateParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Template: cloudflare.F("template"),
    Type: cloudflare.F(zero_trust.AccessCustomPageValidateParamsTypeIdentityDenied),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Errors)
}

```

## Responses

### 200

Validate a custom page template response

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

- `errors` (`access-custom-pages-validate-a-custom-page-template.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-custom-pages-validate-a-custom-page-template.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-custom-pages-validate-a-custom-page-template.response.200.errors.message`; string, required)
  - `documentation_url` (`access-custom-pages-validate-a-custom-page-template.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-custom-pages-validate-a-custom-page-template.response.200.errors.source`; object, optional)
    - `pointer` (`access-custom-pages-validate-a-custom-page-template.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-custom-pages-validate-a-custom-page-template.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-custom-pages-validate-a-custom-page-template.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-custom-pages-validate-a-custom-page-template.response.200.messages.message`; string, required)
  - `documentation_url` (`access-custom-pages-validate-a-custom-page-template.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-custom-pages-validate-a-custom-page-template.response.200.messages.source`; object, optional)
    - `pointer` (`access-custom-pages-validate-a-custom-page-template.response.200.messages.source.pointer`; string, optional)
- `success` (`access-custom-pages-validate-a-custom-page-template.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-custom-pages-validate-a-custom-page-template.response.200.result`; object, optional) — The result of validating a template's content.
  - `errors` (`access-custom-pages-validate-a-custom-page-template.response.200.result.errors`; array of object, required) — Blocking findings; a non-empty list means the template cannot be published.
    - `message` (`access-custom-pages-validate-a-custom-page-template.response.200.result.errors.message`; string, required) — Human-readable description of the finding.
    - `tier` (`access-custom-pages-validate-a-custom-page-template.response.200.result.errors.tier`; string, required) — The validation tier that produced the finding (e.g. html, liquid).
    - `ref` (`access-custom-pages-validate-a-custom-page-template.response.200.result.errors.ref`; string, optional) — Optional pointer to the part of the template the finding refers to.
  - `page_type` (`access-custom-pages-validate-a-custom-page-template.response.200.result.page_type`; string, required) — Custom page type.
    - one of `"identity_denied"`, `"forbidden"`, `"login"`, `"interstitial"`
  - `version` (`access-custom-pages-validate-a-custom-page-template.response.200.result.version`; integer, required) — The contract version the template was validated against.
  - `warnings` (`access-custom-pages-validate-a-custom-page-template.response.200.result.warnings`; array of object, required) — Advisory findings that do not block publishing.
    - `message` (`access-custom-pages-validate-a-custom-page-template.response.200.result.warnings.message`; string, required) — Human-readable description of the finding.
    - `tier` (`access-custom-pages-validate-a-custom-page-template.response.200.result.warnings.tier`; string, required) — The validation tier that produced the finding (e.g. html, liquid).
    - `ref` (`access-custom-pages-validate-a-custom-page-template.response.200.result.warnings.ref`; string, optional) — Optional pointer to the part of the template the finding refers to.

### 4XX

Validate a custom page template response failure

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

- `errors` (`access-custom-pages-validate-a-custom-page-template.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-custom-pages-validate-a-custom-page-template.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-custom-pages-validate-a-custom-page-template.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-custom-pages-validate-a-custom-page-template.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/custom-pages/methods/validate/index.md
