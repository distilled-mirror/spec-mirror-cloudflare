---
title: "Delete a custom asset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a custom asset

Path: API Reference › Custom Pages › Account Assets

`DELETE /{account_or_zone}/{account_or_zone_id}/custom_pages/assets/{asset_name}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/custom_pages/assets/{asset_name}`

Deletes a custom asset from an account or zone.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`custom-assets-for-an-account-delete-a-custom-asset.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `asset_name` (`custom-assets-for-an-account-delete-a-custom-asset.path.asset_name`; string, required) — The unique name of the custom asset. Can only contain letters (A-Z, a-z), numbers (0-9), and underscores (_).
  - minLength: `1` · pattern: `^[A-Za-z0-9_]+$` · example: `"my_custom_error_page"`
- `account_or_zone_id` (`custom-assets-for-an-account-delete-a-custom-asset.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf custom-pages account-assets delete <asset-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/custom_pages/assets/$ASSET_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.customPages.assets.delete('my_custom_error_page', { account_id: 'account_id' });
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.custom_pages.assets.delete(
    asset_name="my_custom_error_page",
    account_id="account_id",
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/custom_pages"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.CustomPages.Assets.Delete(
    context.TODO(),
    "my_custom_error_page",
    custom_pages.AssetDeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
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

### 204

Delete a custom asset response

### 4XX

Delete a custom asset response failure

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

- `errors` (`custom-assets-for-an-account-delete-a-custom-asset.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-assets-for-an-account-delete-a-custom-asset.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-assets-for-an-account-delete-a-custom-asset.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-assets-for-an-account-delete-a-custom-asset.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/custom-pages/account-assets/methods/delete/index.md
