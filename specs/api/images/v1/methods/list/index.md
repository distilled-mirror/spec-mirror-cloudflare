---
title: "List images"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List images

> **Deprecated.**

Path: API Reference › Images › V1

`GET /accounts/{account_id}/images/v1`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v1`

List up to 100 images with one request. Use the optional parameters below to get a specific range of images.

Accepted token permissions (at least one required): `Images Metadata Read`, `Images Read`, `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-list-images.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`cloudflare-images-list-images.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`cloudflare-images-list-images.query.per_page`; number, optional) — Number of items per page.
  - maximum: `10000` · minimum: `10` · default: `1000`
- `creator` (`cloudflare-images-list-images.query.creator`; string, optional) — Internal user ID set within the creator field. Setting to empty string "" will return images where creator field is not set

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v1 \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const v1ListResponse of client.images.v1.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(v1ListResponse.images);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.images.v1.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result.items[0]
print(page.images)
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
  page, err := client.Images.V1.List(context.TODO(), images.V1ListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_images" "example_images" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  creator = "creator"
}
```

## Responses

### 200

List images response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "images": [
      {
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
      }
    ]
  },
  "success": true
}
```

- `errors` (`cloudflare-images-list-images.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-list-images.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-list-images.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-list-images.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-list-images.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-list-images.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-list-images.response.200.result`; object, required)
  - `images` (`cloudflare-images-list-images.response.200.result.images`; array of object, optional)
    - `creator` (`cloudflare-images-list-images.response.200.result.images.creator`; string, optional, nullable) — Can set the creator field with an internal user ID.
      - maxLength: `1024` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
    - `filename` (`cloudflare-images-list-images.response.200.result.images.filename`; string, optional) — Image file name.
      - maxLength: `255` · example: `"logo.png"`
    - `id` (`cloudflare-images-list-images.response.200.result.images.id`; string, optional) — Image unique identifier.
      - maxLength: `32` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
    - `meta` (`cloudflare-images-list-images.response.200.result.images.meta`; object, optional) — User modifiable key-value store. Can be used for keeping references to another system of record for managing images. Metadata must not exceed 1024 bytes.
      - example: `{"key":"value"}`
    - `requireSignedURLs` (`cloudflare-images-list-images.response.200.result.images.requireSignedURLs`; boolean, optional) — Indicates whether the image can be a accessed only using it's UID. If set to true, a signed token needs to be generated with a signing key to view the image.
      - default: `false` · example: `true`
    - `uploaded` (`cloudflare-images-list-images.response.200.result.images.uploaded`; string, optional) — When the media item was uploaded.
      - format: `date-time` · example: `"2014-01-02T02:20:00.123Z"`
    - `variants` (`cloudflare-images-list-images.response.200.result.images.variants`; images\_image\_variants (array), optional) — Object specifying available variants for an image.
      - example: `["https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/thumbnail","https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/hero","https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/original"]`
      - any of the following: `images_image_thumbnail_url`, `images_image_hero_url`, `images_image_original_url`
- `success` (`cloudflare-images-list-images.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

List images response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "images": [
      {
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
      }
    ]
  },
  "success": true
}
```

Any of the following:

- `images_images_list_response`
  - `errors` (`images_images_list_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_images_list_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_images_list_response.errors.message`; string, required)
  - `messages` (`images_images_list_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_images_list_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_images_list_response.messages.message`; string, required)
  - `result` (`images_images_list_response.result`; object, required)
    - `images` (`images_images_list_response.result.images`; array of object, optional)
      - `creator` (`images_images_list_response.result.images.creator`; string, optional, nullable) — Can set the creator field with an internal user ID.
        - maxLength: `1024` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
      - `filename` (`images_images_list_response.result.images.filename`; string, optional) — Image file name.
        - maxLength: `255` · example: `"logo.png"`
      - `id` (`images_images_list_response.result.images.id`; string, optional) — Image unique identifier.
        - maxLength: `32` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
      - `meta` (`images_images_list_response.result.images.meta`; object, optional) — User modifiable key-value store. Can be used for keeping references to another system of record for managing images. Metadata must not exceed 1024 bytes.
        - example: `{"key":"value"}`
      - `requireSignedURLs` (`images_images_list_response.result.images.requireSignedURLs`; boolean, optional) — Indicates whether the image can be a accessed only using it's UID. If set to true, a signed token needs to be generated with a signing key to view the image.
        - default: `false` · example: `true`
      - `uploaded` (`images_images_list_response.result.images.uploaded`; string, optional) — When the media item was uploaded.
        - format: `date-time` · example: `"2014-01-02T02:20:00.123Z"`
      - `variants` (`images_images_list_response.result.images.variants`; images\_image\_variants (array), optional) — Object specifying available variants for an image.
        - example: `["https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/thumbnail","https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/hero","https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/original"]`
        - any of the following: `images_image_thumbnail_url`, `images_image_hero_url`, `images_image_original_url`
  - `success` (`images_images_list_response.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/v1/methods/list/index.md
