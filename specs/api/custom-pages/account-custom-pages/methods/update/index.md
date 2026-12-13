---
title: "Update a custom page"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a custom page

Path: API Reference › Custom Pages › Account Custom Pages

`PUT /{account_or_zone}/{account_or_zone_id}/custom_pages/{identifier}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/custom_pages/{identifier}`

Updates the configuration for a custom page type.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`custom-pages-for-an-account-update-a-custom-page.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `identifier` (`custom-pages-for-an-account-update-a-custom-page.path.identifier`; string, required) — Custom page type.
  - one of `"1000_errors"`, `"500_errors"`, `"basic_challenge"`, `"country_challenge"`, `"ip_block"`, `"managed_challenge"`, `"ratelimit_block"`, `"under_attack"`, `"waf_block"`, `"waf_challenge"` · example: `"ratelimit_block"`
- `account_or_zone_id` (`custom-pages-for-an-account-update-a-custom-page.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `state` (`custom-pages-for-an-account-update-a-custom-page.state`; string, required) — The custom page state.
  - one of `"default"`, `"customized"` · example: `"default"`
- `url` (`custom-pages-for-an-account-update-a-custom-page.url`; string, required) — The URL associated with the custom page.
  - format: `uri` · default: `""` · example: `"http://www.example.com"`

## Example request

```json
{
  "state": "default",
  "url": "http://www.example.com"
}
```

## Code samples

### cf CLI

```cf
cf custom-pages account-custom-pages update <identifier> \
    --state <state> \
    --url <url>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/custom_pages/$IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"state":"default","url":"http://www.example.com"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customPage = await client.customPages.update('ratelimit_block', {
  state: 'default',
  url: 'http://www.example.com',
  account_id: 'account_id',
});

console.log(customPage.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_page = client.custom_pages.update(
    identifier="ratelimit_block",
    state="default",
    url="http://www.example.com",
    account_id="account_id",
)
print(custom_page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/custom_pages"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  customPage, err := client.CustomPages.Update(
    context.TODO(),
    custom_pages.CustomPageUpdateParamsIdentifierRatelimitBlock,
    custom_pages.CustomPageUpdateParams{
      State: cloudflare.F(custom_pages.CustomPageUpdateParamsStateDefault),
      URL: cloudflare.F("http://www.example.com"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customPage.ID)
}

```

### Terraform

```terraform
resource "cloudflare_custom_pages" "example_custom_pages" {
  identifier = "ratelimit_block"
  state = "default"
  url = "http://www.example.com"
  zone_id = "zone_id"
}

# Import an existing cloudflare_custom_pages:
# terraform import cloudflare_custom_pages.example '<{accounts|zones}/{account_id|zone_id}>/<identifier>'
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
    "created_on": "2014-01-01T05:20:00.12345Z",
    "description": "Basic Challenge",
    "id": "basic_challenge",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "preview_target": "block:basic-sec-captcha",
    "required_tokens": [
      "::CAPTCHA_BOX::"
    ],
    "state": "default",
    "url": "http://www.example.com"
  }
}
```

- `errors` (`custom-pages-for-an-account-update-a-custom-page.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-pages-for-an-account-update-a-custom-page.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-pages-for-an-account-update-a-custom-page.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-pages-for-an-account-update-a-custom-page.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-pages-for-an-account-update-a-custom-page.response.200.errors.source`; object, optional)
    - `pointer` (`custom-pages-for-an-account-update-a-custom-page.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-pages-for-an-account-update-a-custom-page.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-pages-for-an-account-update-a-custom-page.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-pages-for-an-account-update-a-custom-page.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-pages-for-an-account-update-a-custom-page.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-pages-for-an-account-update-a-custom-page.response.200.messages.source`; object, optional)
    - `pointer` (`custom-pages-for-an-account-update-a-custom-page.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-pages-for-an-account-update-a-custom-page.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-pages-for-an-account-update-a-custom-page.response.200.result`; object, optional)
  - `created_on` (`custom-pages-for-an-account-update-a-custom-page.response.200.result.created_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`custom-pages-for-an-account-update-a-custom-page.response.200.result.description`; string, optional)
    - example: `"Basic Challenge"`
  - `id` (`custom-pages-for-an-account-update-a-custom-page.response.200.result.id`; string, optional)
    - example: `"basic_challenge"`
  - `modified_on` (`custom-pages-for-an-account-update-a-custom-page.response.200.result.modified_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `preview_target` (`custom-pages-for-an-account-update-a-custom-page.response.200.result.preview_target`; string, optional)
    - example: `"block:basic-sec-captcha"`
  - `required_tokens` (`custom-pages-for-an-account-update-a-custom-page.response.200.result.required_tokens`; array of string, optional)
    - example: `["::CAPTCHA_BOX::"]`
  - `state` (`custom-pages-for-an-account-update-a-custom-page.response.200.result.state`; string, optional) — The custom page state.
    - one of `"default"`, `"customized"` · example: `"default"`
  - `url` (`custom-pages-for-an-account-update-a-custom-page.response.200.result.url`; string, optional) — The URL associated with the custom page.
    - format: `uri` · default: `""` · example: `"http://www.example.com"`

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

- `errors` (`custom-pages-for-an-account-update-a-custom-page.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-pages-for-an-account-update-a-custom-page.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-pages-for-an-account-update-a-custom-page.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-pages-for-an-account-update-a-custom-page.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/custom-pages/account-custom-pages/methods/update/index.md
