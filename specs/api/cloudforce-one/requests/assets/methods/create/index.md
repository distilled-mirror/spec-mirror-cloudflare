---
title: "List Request Assets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Request Assets

Path: API Reference › Cloudforce One › Requests › Assets

`POST /accounts/{account_id}/cloudforce-one/requests/{request_id}/asset`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/requests/{request_id}/asset`

Lists assets attached to a Cloudforce One intelligence request.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-request-asset-list.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `request_id` (`cloudforce-one-request-asset-list.path.request_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `page` (`cloudforce-one-request-asset-list.page`; integer, required) — Page number of results.
- `per_page` (`cloudforce-one-request-asset-list.per_page`; integer, required) — Number of results per page.
  - example: `10`

## Example request

```json
{
  "page": 0,
  "per_page": 10
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/requests/$REQUEST_ID/asset \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"page":0,"per_page":10}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const assetCreateResponse of client.cloudforceOne.requests.assets.create(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    page: 0,
    per_page: 10,
  },
)) {
  console.log(assetCreateResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
page = client.cloudforce_one.requests.assets.create(
    request_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    page=0,
    per_page=10,
)
page = page.result[0]
print(page.id)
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
  page, err := client.CloudforceOne.Requests.Assets.New(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    cloudforce_one.RequestAssetNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Page: cloudflare.F(int64(0)),
      PerPage: cloudflare.F(int64(10)),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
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

List request assets response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "created": "2022-01-01T00:00:00Z",
      "description": "example description",
      "file_type": "docx",
      "id": 0,
      "name": "example.docx"
    }
  ]
}
```

- `errors` (`cloudforce-one-request-asset-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-asset-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-asset-list.response.200.errors.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-asset-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-asset-list.response.200.errors.source`; object, optional)
    - `pointer` (`cloudforce-one-request-asset-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`cloudforce-one-request-asset-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-asset-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-asset-list.response.200.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-asset-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-asset-list.response.200.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-request-asset-list.response.200.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-request-asset-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`cloudforce-one-request-asset-list.response.200.result`; array of object, optional)
  - `id` (`cloudforce-one-request-asset-list.response.200.result.id`; integer, required) — Asset ID.
  - `name` (`cloudforce-one-request-asset-list.response.200.result.name`; string, required) — Asset name.
    - example: `"example.docx"`
  - `created` (`cloudforce-one-request-asset-list.response.200.result.created`; string, optional) — Defines the asset creation time.
    - format: `date-time` · example: `"2022-01-01T00:00:00Z"`
  - `description` (`cloudforce-one-request-asset-list.response.200.result.description`; string, optional) — Asset description.
    - example: `"example description"`
  - `file_type` (`cloudforce-one-request-asset-list.response.200.result.file_type`; string, optional) — Asset file type.
    - example: `"docx"`

### 4XX

List request assets response failure.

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

- `errors` (`cloudforce-one-request-asset-list.response.4XX.errors`; array of object, required)
  - example: `[{"code":10433,"message":"request error"}]`
- `messages` (`cloudforce-one-request-asset-list.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudforce-one-request-asset-list.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudforce-one-request-asset-list.response.4XX.messages.message`; string, required)
  - `documentation_url` (`cloudforce-one-request-asset-list.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`cloudforce-one-request-asset-list.response.4XX.messages.source`; object, optional)
    - `pointer` (`cloudforce-one-request-asset-list.response.4XX.messages.source.pointer`; string, optional)
- `success` (`cloudforce-one-request-asset-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/assets/methods/create/index.md
