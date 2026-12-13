---
title: "Delete a custom page"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a custom page

Path: API Reference › Zero Trust › Access › Custom Pages

`DELETE /accounts/{account_id}/access/custom_pages/{custom_page_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/custom_pages/{custom_page_id}`

Delete a custom page

Accepted token permissions (at least one required): `Access: Custom Pages Write`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `custom_page_id` (`access-custom-pages-delete-a-custom-page.path.custom_page_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`access-custom-pages-delete-a-custom-page.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access custom-pages delete <custom-page-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/custom_pages/$CUSTOM_PAGE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customPage = await client.zeroTrust.access.customPages.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(customPage.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_page = client.zero_trust.access.custom_pages.delete(
    custom_page_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  customPage, err := client.ZeroTrust.Access.CustomPages.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessCustomPageDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

### 202

Delete a custom page response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

- `errors` (`access-custom-pages-delete-a-custom-page.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-custom-pages-delete-a-custom-page.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-custom-pages-delete-a-custom-page.response.202.errors.message`; string, required)
  - `documentation_url` (`access-custom-pages-delete-a-custom-page.response.202.errors.documentation_url`; string, optional)
  - `source` (`access-custom-pages-delete-a-custom-page.response.202.errors.source`; object, optional)
    - `pointer` (`access-custom-pages-delete-a-custom-page.response.202.errors.source.pointer`; string, optional)
- `messages` (`access-custom-pages-delete-a-custom-page.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-custom-pages-delete-a-custom-page.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-custom-pages-delete-a-custom-page.response.202.messages.message`; string, required)
  - `documentation_url` (`access-custom-pages-delete-a-custom-page.response.202.messages.documentation_url`; string, optional)
  - `source` (`access-custom-pages-delete-a-custom-page.response.202.messages.source`; object, optional)
    - `pointer` (`access-custom-pages-delete-a-custom-page.response.202.messages.source.pointer`; string, optional)
- `success` (`access-custom-pages-delete-a-custom-page.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-custom-pages-delete-a-custom-page.response.202.result`; object, optional)
  - `id` (`access-custom-pages-delete-a-custom-page.response.202.result.id`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

### 4XX

Delete a custom page response failure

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

- `errors` (`access-custom-pages-delete-a-custom-page.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-custom-pages-delete-a-custom-page.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-custom-pages-delete-a-custom-page.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-custom-pages-delete-a-custom-page.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/custom-pages/methods/delete/index.md
