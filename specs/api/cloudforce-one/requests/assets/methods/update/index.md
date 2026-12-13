---
title: "Update a Request Asset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a Request Asset

Path: API Reference › Cloudforce One › Requests › Assets

`PUT /accounts/{account_id}/cloudforce-one/requests/{request_id}/asset/{asset_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/requests/{request_id}/asset/{asset_id}`

Updates an asset in a Cloudforce One intelligence request.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-request-asset-update.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `request_id` (`cloudforce-one-request-asset-update.path.request_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `asset_id` (`cloudforce-one-request-asset-update.path.asset_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `source` (`cloudforce-one-request-asset-update.source`; string, optional) — Asset file to upload.
  - example: `"@/Users/me/example.docx"`

## Example request

```json
{
  "source": "@/Users/me/example.docx"
}
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/requests/$REQUEST_ID/asset/$ASSET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"source":"@/Users/me/example.docx"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const asset = await client.cloudforceOne.requests.assets.update(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    request_id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  },
);

console.log(asset.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
asset = client.cloudforce_one.requests.assets.update(
    asset_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    request_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
)
print(asset.id)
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
  asset, err := client.CloudforceOne.Requests.Assets.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    cloudforce_one.RequestAssetUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", asset.ID)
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

Update request asset response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created": "2022-01-01T00:00:00Z",
    "description": "example description",
    "file_type": "docx",
    "id": 0,
    "name": "example.docx"
  }
}
```

- `errors` (`cloudforce-one-request-asset-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-asset-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-asset-update.response.200.errors.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-asset-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-asset-update.response.200.errors.source`; object, optional)
    - `pointer` (`cloudforce-one-request-asset-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`cloudforce-one-request-asset-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-asset-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-asset-update.response.200.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-asset-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-asset-update.response.200.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-request-asset-update.response.200.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-request-asset-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`cloudforce-one-request-asset-update.response.200.result`; object, optional)
  - `id` (`cloudforce-one-request-asset-update.response.200.result.id`; integer, required) — Asset ID.
  - `name` (`cloudforce-one-request-asset-update.response.200.result.name`; string, required) — Asset name.
    - example: `"example.docx"`
  - `created` (`cloudforce-one-request-asset-update.response.200.result.created`; string, optional) — Defines the asset creation time.
    - format: `date-time` · example: `"2022-01-01T00:00:00Z"`
  - `description` (`cloudforce-one-request-asset-update.response.200.result.description`; string, optional) — Asset description.
    - example: `"example description"`
  - `file_type` (`cloudforce-one-request-asset-update.response.200.result.file_type`; string, optional) — Asset file type.
    - example: `"docx"`

### 4XX

Update request asset response failure.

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

- `errors` (`cloudforce-one-request-asset-update.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`cloudforce-one-request-asset-update.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-asset-update.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-asset-update.response.4XX.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-asset-update.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-asset-update.response.4XX.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-request-asset-update.response.4XX.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-request-asset-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/assets/methods/update/index.md
