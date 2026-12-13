---
title: "Delete a Request Asset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a Request Asset

Path: API Reference › Cloudforce One › Requests › Assets

`DELETE /accounts/{account_id}/cloudforce-one/requests/{request_id}/asset/{asset_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/requests/{request_id}/asset/{asset_id}`

Removes an asset from a Cloudforce One intelligence request.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-request-asset-delete.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `request_id` (`cloudforce-one-request-asset-delete.path.request_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `asset_id` (`cloudforce-one-request-asset-delete.path.asset_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/requests/$REQUEST_ID/asset/$ASSET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const asset = await client.cloudforceOne.requests.assets.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    request_id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  },
);

console.log(asset.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
asset = client.cloudforce_one.requests.assets.delete(
    asset_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    request_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
)
print(asset.errors)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  asset, err := client.CloudforceOne.Requests.Assets.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    cloudforce_one.RequestAssetDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", asset.Errors)
}

```

### Terraform

```terraform
resource "cloudflare_cloudforce_one_request_asset" "example_cloudforce_one_request_asset" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  request_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  page = 0
  per_page = 10
}

# Import an existing cloudflare_cloudforce_one_request_asset:
# terraform import cloudflare_cloudforce_one_request_asset.example '<account_id>/<request_id>/<asset_id>'
```

## Responses

### 200

Delete request asset response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`cloudforce-one-request-asset-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-asset-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-asset-delete.response.200.errors.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-asset-delete.response.200.errors.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-asset-delete.response.200.errors.source`; object, optional)
    - `pointer` (`cloudforce-one-request-asset-delete.response.200.errors.source.pointer`; string, optional)
- `messages` (`cloudforce-one-request-asset-delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-asset-delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-asset-delete.response.200.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-asset-delete.response.200.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-asset-delete.response.200.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-request-asset-delete.response.200.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-request-asset-delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete request asset response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 10433,
      "message": "request error"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`cloudforce-one-request-asset-delete.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`cloudforce-one-request-asset-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-asset-delete.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-asset-delete.response.4XX.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-asset-delete.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-asset-delete.response.4XX.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-request-asset-delete.response.4XX.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-request-asset-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/assets/methods/delete/index.md
