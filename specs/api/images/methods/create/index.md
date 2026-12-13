---
title: "Upload an image"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload an image

Path: API Reference › Images

`POST /accounts/{account_id}/images/v1`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v1`

Upload an image to CF Images. Images up to 10 Megabytes can be uploaded using a
single HTTP POST (multipart/form-data) request by sending an image file or
passing a URL accessible to the API.

Accepted token permissions (at least one required): `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-upload-an-image-via-url.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body (multipart/form-data)

_Required._

- `creator` (`cloudflare-images-upload-an-image-via-url.creator`; string, optional) — Can set the creator field with an internal user ID.
  - maxLength: `1024`
- `file` (`cloudflare-images-upload-an-image-via-url.file`; string, optional) — An image binary data. Only needed when type is uploading a file.
  - format: `binary`
- `id` (`cloudflare-images-upload-an-image-via-url.id`; string, optional) — An optional custom unique identifier for your image.
- `metadata` (`cloudflare-images-upload-an-image-via-url.metadata`; object, optional) — User modifiable key-value store. Can use used for keeping references to another system of record for managing images.
- `requireSignedURLs` (`cloudflare-images-upload-an-image-via-url.requireSignedURLs`; boolean, optional) — Indicates whether the image requires a signature token for the access.
  - default: `false` · example: `true`
- `url` (`cloudflare-images-upload-an-image-via-url.url`; string, optional) — A URL to fetch an image from origin. Only needed when type is uploading from a URL.
  - example: `"https://example.com/path/to/logo.png"`

## Example request

```text
{
  "creator": "string",
  "file": "<file>",
  "id": "string",
  "metadata": {},
  "requireSignedURLs": true,
  "url": "https://example.com/path/to/logo.png"
}
```

## Code samples

### cf CLI

```cf
cf images create
```

### TypeScript

```typescript
import fs from 'fs';
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const image = await client.images.v1.create({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(image.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
image = client.images.v1.create(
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
  image, err := client.Images.V1.New(context.TODO(), images.V1NewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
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

Upload an image response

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

- `errors` (`cloudflare-images-upload-an-image-via-url.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-upload-an-image-via-url.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-upload-an-image-via-url.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-upload-an-image-via-url.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-upload-an-image-via-url.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-upload-an-image-via-url.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-upload-an-image-via-url.response.200.result`; object, required)
  - `creator` (`cloudflare-images-upload-an-image-via-url.response.200.result.creator`; string, optional, nullable) — Can set the creator field with an internal user ID.
    - maxLength: `1024` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
  - `filename` (`cloudflare-images-upload-an-image-via-url.response.200.result.filename`; string, optional) — Image file name.
    - maxLength: `255` · example: `"logo.png"`
  - `id` (`cloudflare-images-upload-an-image-via-url.response.200.result.id`; string, optional) — Image unique identifier.
    - maxLength: `32` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
  - `meta` (`cloudflare-images-upload-an-image-via-url.response.200.result.meta`; object, optional) — User modifiable key-value store. Can be used for keeping references to another system of record for managing images. Metadata must not exceed 1024 bytes.
    - example: `{"key":"value"}`
  - `requireSignedURLs` (`cloudflare-images-upload-an-image-via-url.response.200.result.requireSignedURLs`; boolean, optional) — Indicates whether the image can be a accessed only using it's UID. If set to true, a signed token needs to be generated with a signing key to view the image.
    - default: `false` · example: `true`
  - `uploaded` (`cloudflare-images-upload-an-image-via-url.response.200.result.uploaded`; string, optional) — When the media item was uploaded.
    - format: `date-time` · example: `"2014-01-02T02:20:00.123Z"`
  - `variants` (`cloudflare-images-upload-an-image-via-url.response.200.result.variants`; images\_image\_variants (array), optional) — Object specifying available variants for an image.
    - example: `["https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/thumbnail","https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/hero","https://imagedelivery.net/MTt4OTd0b0w5aj/107b9558-dd06-4bbd-5fef-9c2c16bb7900/original"]`
    - any of the following: `images_image_thumbnail_url`, `images_image_hero_url`, `images_image_original_url`
- `success` (`cloudflare-images-upload-an-image-via-url.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Upload an image response failure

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


Source: https://docs.cf-api-docs.workers.dev/api/images/methods/create/index.md
