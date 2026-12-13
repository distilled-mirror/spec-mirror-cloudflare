---
title: "Create a custom asset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a custom asset

Path: API Reference › Custom Pages › Account Assets

`POST /{account_or_zone}/{account_or_zone_id}/custom_pages/assets`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/custom_pages/assets`

Creates a custom asset for an account or zone.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`custom-assets-for-an-account-create-a-custom-asset.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`custom-assets-for-an-account-create-a-custom-asset.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `description` (`custom-assets-for-an-account-create-a-custom-asset.description`; string, required) — A short description of the custom asset.
  - example: `"Custom 500 error page"`
- `name` (`custom-assets-for-an-account-create-a-custom-asset.name`; string, required) — The unique name of the custom asset. Can only contain letters (A-Z, a-z), numbers (0-9), and underscores (_).
  - minLength: `1` · pattern: `^[A-Za-z0-9_]+$` · example: `"my_custom_error_page"`
- `url` (`custom-assets-for-an-account-create-a-custom-asset.url`; string, required) — The URL where the asset content is fetched from.
  - format: `uri` · example: `"https://example.com/error.html"`

## Example request

```json
{
  "description": "Custom 500 error page",
  "name": "my_custom_error_page",
  "url": "https://example.com/error.html"
}
```

## Code samples

### cf CLI

```cf
cf custom-pages account-assets create \
    --description <description> \
    --name <name> \
    --url <url>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/custom_pages/assets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"description":"Custom 500 error page","name":"my_custom_error_page","url":"https://example.com/error.html"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const asset = await client.customPages.assets.create({
  description: 'Custom 500 error page',
  name: 'my_custom_error_page',
  url: 'https://example.com/error.html',
  account_id: 'account_id',
});

console.log(asset.description);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
asset = client.custom_pages.assets.create(
    description="Custom 500 error page",
    name="my_custom_error_page",
    url="https://example.com/error.html",
    account_id="account_id",
)
print(asset.description)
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
  asset, err := client.CustomPages.Assets.New(context.TODO(), custom_pages.AssetNewParams{
    Description: cloudflare.F("Custom 500 error page"),
    Name: cloudflare.F("my_custom_error_page"),
    URL: cloudflare.F("https://example.com/error.html"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", asset.Description)
}

```

### Terraform

```terraform
resource "cloudflare_custom_page_asset" "example_custom_page_asset" {
  description = "Custom 500 error page"
  name = "my_custom_error_page"
  url = "https://example.com/error.html"
  zone_id = "zone_id"
}

# Import an existing cloudflare_custom_page_asset:
# terraform import cloudflare_custom_page_asset.example '<{accounts|zones}/{account_id|zone_id}>/<asset_name>'
```

## Responses

### 200

Create custom asset response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "description": "Custom 500 error page",
    "last_updated": "2014-01-01T05:20:00.12345Z",
    "name": "my_custom_error_page",
    "size_bytes": 1024,
    "url": "https://example.com/error.html"
  }
}
```

- `errors` (`custom-assets-for-an-account-create-a-custom-asset.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-assets-for-an-account-create-a-custom-asset.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-assets-for-an-account-create-a-custom-asset.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-assets-for-an-account-create-a-custom-asset.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-assets-for-an-account-create-a-custom-asset.response.200.errors.source`; object, optional)
    - `pointer` (`custom-assets-for-an-account-create-a-custom-asset.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-assets-for-an-account-create-a-custom-asset.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-assets-for-an-account-create-a-custom-asset.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-assets-for-an-account-create-a-custom-asset.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-assets-for-an-account-create-a-custom-asset.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-assets-for-an-account-create-a-custom-asset.response.200.messages.source`; object, optional)
    - `pointer` (`custom-assets-for-an-account-create-a-custom-asset.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-assets-for-an-account-create-a-custom-asset.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-assets-for-an-account-create-a-custom-asset.response.200.result`; object, optional)
  - `description` (`custom-assets-for-an-account-create-a-custom-asset.response.200.result.description`; string, optional) — A short description of the custom asset.
    - example: `"Custom 500 error page"`
  - `last_updated` (`custom-assets-for-an-account-create-a-custom-asset.response.200.result.last_updated`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`custom-assets-for-an-account-create-a-custom-asset.response.200.result.name`; string, optional) — The unique name of the custom asset. Can only contain letters (A-Z, a-z), numbers (0-9), and underscores (_).
    - minLength: `1` · pattern: `^[A-Za-z0-9_]+$` · example: `"my_custom_error_page"`
  - `size_bytes` (`custom-assets-for-an-account-create-a-custom-asset.response.200.result.size_bytes`; integer, optional) — The size of the asset content in bytes.
    - example: `1024`
  - `url` (`custom-assets-for-an-account-create-a-custom-asset.response.200.result.url`; string, optional) — The URL where the asset content is fetched from.
    - format: `uri` · example: `"https://example.com/error.html"`

### 4XX

Create custom asset response failure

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

- `errors` (`custom-assets-for-an-account-create-a-custom-asset.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-assets-for-an-account-create-a-custom-asset.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-assets-for-an-account-create-a-custom-asset.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-assets-for-an-account-create-a-custom-asset.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/custom-pages/account-assets/methods/create/index.md
