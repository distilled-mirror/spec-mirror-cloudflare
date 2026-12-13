---
title: "Update image"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update image

Path: API Reference › Images

`PATCH /accounts/{account_id}/images/v1/{image_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v1/{image_id}`

Update a CF Images image's metadata, creator, or access control. On access control change, all copies of the image are purged from cache.

Accepted token permissions (at least one required): `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `image_id` (`cloudflare-images-update-image.path.image_id`; string, required) — Image unique identifier.
  - maxLength: `32` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
- `account_id` (`cloudflare-images-update-image.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `creator` (`cloudflare-images-update-image.creator`; string, optional) — Can set the creator field with an internal user ID.
- `metadata` (`cloudflare-images-update-image.metadata`; object, optional) — User modifiable key-value store. Can be used for keeping references to another system of record for managing images. No change if not specified.
- `requireSignedURLs` (`cloudflare-images-update-image.requireSignedURLs`; boolean, optional) — Indicates whether the image can be accessed using only its UID. If set to `true`, a signed token needs to be generated with a signing key to view the image. Returns a new UID on a change. No change if not specified.
  - example: `true`

## Example request

```json
{
  "creator": "string",
  "metadata": {},
  "requireSignedURLs": true
}
```

## Code samples

### cf CLI

```cf
cf images edit <image-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v1/$IMAGE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"requireSignedURLs":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const image = await client.images.v1.edit('image_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(image.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
image = client.images.v1.edit(
    image_id="image_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(image.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/images"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  image, err := client.Images.V1.Edit(
    context.TODO(),
    "image_id",
    images.V1EditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", image.ID)
}

```

### Terraform

```terraform
resource "cloudflare_image" "example_image" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  id = "id"
  creator = "creator"
  file = "Example data"
  metadata = jsonencode({})
  require_signed_urls = true
  url = "https://example.com/path/to/logo.png"
}

# Import an existing cloudflare_image:
# terraform import cloudflare_image.example '<account_id>/<image_id>'
```

## Responses

### 200

Update image response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "creator": "107b9558-dd06-4bbd-5fef-9c2c16bb7900",
    "filename": "logo.png",
    "id": "107b9558-dd06-4bbd-5fef-9c2c16bb7900",
    "meta": {
      "key": "value"
    },
    "requireSignedURLs": true,
    "uploaded": "2014-01-02T02:20:00.123Z",
    "variants": [
      "https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/thumbnail",
      "https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/hero",
      "https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/original"
    ]
  },
  "success": true
}
```

- `errors` (`cloudflare-images-update-image.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-update-image.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-update-image.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-update-image.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-update-image.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-update-image.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-update-image.response.200.result`; object, required)
  - `creator` (`cloudflare-images-update-image.response.200.result.creator`; string, optional, nullable) — Can set the creator field with an internal user ID.
    - maxLength: `1024` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
  - `filename` (`cloudflare-images-update-image.response.200.result.filename`; string, optional) — Image file name.
    - maxLength: `255` · example: `"logo.png"`
  - `id` (`cloudflare-images-update-image.response.200.result.id`; string, optional) — Image unique identifier.
    - maxLength: `32` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
  - `meta` (`cloudflare-images-update-image.response.200.result.meta`; object, optional) — User modifiable key-value store. Can be used for keeping references to another system of record for managing images. Metadata must not exceed 1024 bytes.
    - example: `{"key":"value"}`
  - `requireSignedURLs` (`cloudflare-images-update-image.response.200.result.requireSignedURLs`; boolean, optional) — Indicates whether the image can be a accessed only using it's UID. If set to true, a signed token needs to be generated with a signing key to view the image.
    - default: `false` · example: `true`
  - `uploaded` (`cloudflare-images-update-image.response.200.result.uploaded`; string, optional) — When the media item was uploaded.
    - format: `date-time` · example: `"2014-01-02T02:20:00.123Z"`
  - `variants` (`cloudflare-images-update-image.response.200.result.variants`; images\_image\_variants (array), optional) — Object specifying available variants for an image.
    - example: `["https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/thumbnail","https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/hero","https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/original"]`
    - any of the following: `images_image_thumbnail_url`, `images_image_hero_url`, `images_image_original_url`
- `success` (`cloudflare-images-update-image.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update image response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "creator": "107b9558-dd06-4bbd-5fef-9c2c16bb7900",
    "filename": "logo.png",
    "id": "107b9558-dd06-4bbd-5fef-9c2c16bb7900",
    "meta": {
      "key": "value"
    },
    "requireSignedURLs": true,
    "uploaded": "2014-01-02T02:20:00.123Z",
    "variants": [
      "https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/thumbnail",
      "https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/hero",
      "https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/original"
    ]
  },
  "success": true
}
```

Any of the following:

- `images_image_response_single`
  - `errors` (`images_image_response_single.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_image_response_single.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_image_response_single.errors.message`; string, required)
  - `messages` (`images_image_response_single.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_image_response_single.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_image_response_single.messages.message`; string, required)
  - `result` (`images_image_response_single.result`; object, required)
    - `creator` (`images_image_response_single.result.creator`; string, optional, nullable) — Can set the creator field with an internal user ID.
      - maxLength: `1024` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
    - `filename` (`images_image_response_single.result.filename`; string, optional) — Image file name.
      - maxLength: `255` · example: `"logo.png"`
    - `id` (`images_image_response_single.result.id`; string, optional) — Image unique identifier.
      - maxLength: `32` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
    - `meta` (`images_image_response_single.result.meta`; object, optional) — User modifiable key-value store. Can be used for keeping references to another system of record for managing images. Metadata must not exceed 1024 bytes.
      - example: `{"key":"value"}`
    - `requireSignedURLs` (`images_image_response_single.result.requireSignedURLs`; boolean, optional) — Indicates whether the image can be a accessed only using it's UID. If set to true, a signed token needs to be generated with a signing key to view the image.
      - default: `false` · example: `true`
    - `uploaded` (`images_image_response_single.result.uploaded`; string, optional) — When the media item was uploaded.
      - format: `date-time` · example: `"2014-01-02T02:20:00.123Z"`
    - `variants` (`images_image_response_single.result.variants`; images\_image\_variants (array), optional) — Object specifying available variants for an image.
      - example: `["https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/thumbnail","https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/hero","https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/original"]`
      - any of the following: `images_image_thumbnail_url`, `images_image_hero_url`, `images_image_original_url`
  - `success` (`images_image_response_single.success`; boolean, required) — Whether the API call was successful
    - one of `true` · example: `true`
- `images_api-response-common-failure`
  - `errors` (`images_api-response-common-failure.errors`; array of object, required)
    - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `messages` (`images_api-response-common-failure.messages`; array of object, required)
    - example: `[]`
  - `result` (`images_api-response-common-failure.result`; object, required, nullable)
    - one of `null`
  - `success` (`images_api-response-common-failure.success`; boolean, required) — Whether the API call was successful
    - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/images/methods/edit/index.md
