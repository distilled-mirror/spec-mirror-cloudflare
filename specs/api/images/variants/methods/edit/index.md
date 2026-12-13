---
title: "Update a variant"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a variant

Path: API Reference › Images › Variants

`PATCH /accounts/{account_id}/images/v1/variants/{variant_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v1/variants/{variant_id}`

Update a CF Images variant. This will purge the cache for all images associated with the variant.

Accepted token permissions (at least one required): `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `variant_id` (`cloudflare-images-variants-update-a-variant.path.variant_id`; string, required)
  - maxLength: `99` · pattern: `^[a-zA-Z0-9]+$` · example: `"hero"`
- `account_id` (`cloudflare-images-variants-update-a-variant.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `options` (`cloudflare-images-variants-update-a-variant.options`; object, required) — Allows you to define image resizing sizes for different use cases.
  - `fit` (`cloudflare-images-variants-update-a-variant.options.fit`; string, required) — The fit property describes how the width and height dimensions should be interpreted.
    - one of `"scale-down"`, `"contain"`, `"cover"`, `"crop"`, `"pad"` · example: `"scale-down"`
  - `height` (`cloudflare-images-variants-update-a-variant.options.height`; number, required) — Maximum height in image pixels.
    - minimum: `1` · example: `768`
  - `metadata` (`cloudflare-images-variants-update-a-variant.options.metadata`; string, required) — What EXIF data should be preserved in the output image.
    - one of `"keep"`, `"copyright"`, `"none"` · example: `"none"`
  - `width` (`cloudflare-images-variants-update-a-variant.options.width`; number, required) — Maximum width in image pixels.
    - minimum: `1` · example: `1366`
- `neverRequireSignedURLs` (`cloudflare-images-variants-update-a-variant.neverRequireSignedURLs`; boolean, optional) — Indicates whether the variant can access an image without a signature, regardless of image access control.
  - default: `false` · example: `true`

## Example request

```json
{
  "neverRequireSignedURLs": true,
  "options": {
    "fit": "scale-down",
    "height": 768,
    "metadata": "none",
    "width": 1366
  }
}
```

## Code samples

### cf CLI

```cf
cf images variants edit <variant-id> \
    --options-fit <options-fit> \
    --options-height <options-height> \
    --options-metadata <options-metadata> \
    --options-width <options-width>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v1/variants/$VARIANT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"options":{"fit":"scale-down","height":768,"metadata":"none","width":1366}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.images.v1.variants.edit('hero', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  options: {
    fit: 'scale-down',
    height: 768,
    metadata: 'none',
    width: 1366,
  },
});

console.log(response.variant);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.images.v1.variants.edit(
    variant_id="hero",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    options={
        "fit": "scale-down",
        "height": 768,
        "metadata": "none",
        "width": 1366,
    },
)
print(response.variant)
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
  response, err := client.Images.V1.Variants.Edit(
    context.TODO(),
    "hero",
    images.V1VariantEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Options: cloudflare.F(images.V1VariantEditParamsOptions{
        Fit: cloudflare.F(images.V1VariantEditParamsOptionsFitScaleDown),
        Height: cloudflare.F(768.000000),
        Metadata: cloudflare.F(images.V1VariantEditParamsOptionsMetadataNone),
        Width: cloudflare.F(1366.000000),
      }),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Variant)
}

```

### Terraform

```terraform
resource "cloudflare_image_variant" "example_image_variant" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  id = "hero"
  options = {
    fit = "scale-down"
    height = 768
    metadata = "none"
    width = 1366
  }
  never_require_signed_urls = true
}

# Import an existing cloudflare_image_variant:
# terraform import cloudflare_image_variant.example '<account_id>/<variant_id>'
```

## Responses

### 200

Update a variant response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "variant": {
      "id": "hero",
      "neverRequireSignedURLs": true,
      "options": {
        "fit": "scale-down",
        "height": 768,
        "metadata": "none",
        "width": 1366
      }
    }
  },
  "success": true
}
```

- `errors` (`cloudflare-images-variants-update-a-variant.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-variants-update-a-variant.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-variants-update-a-variant.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-variants-update-a-variant.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-variants-update-a-variant.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-variants-update-a-variant.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-variants-update-a-variant.response.200.result`; object, required)
  - `variant` (`cloudflare-images-variants-update-a-variant.response.200.result.variant`; object, optional)
    - `id` (`cloudflare-images-variants-update-a-variant.response.200.result.variant.id`; string, required)
      - maxLength: `99` · pattern: `^[a-zA-Z0-9]+$` · example: `"hero"`
    - `options` (`cloudflare-images-variants-update-a-variant.response.200.result.variant.options`; object, required) — Allows you to define image resizing sizes for different use cases.
      - `fit` (`cloudflare-images-variants-update-a-variant.response.200.result.variant.options.fit`; string, required) — The fit property describes how the width and height dimensions should be interpreted.
        - one of `"scale-down"`, `"contain"`, `"cover"`, `"crop"`, `"pad"` · example: `"scale-down"`
      - `height` (`cloudflare-images-variants-update-a-variant.response.200.result.variant.options.height`; number, required) — Maximum height in image pixels.
        - minimum: `1` · example: `768`
      - `metadata` (`cloudflare-images-variants-update-a-variant.response.200.result.variant.options.metadata`; string, required) — What EXIF data should be preserved in the output image.
        - one of `"keep"`, `"copyright"`, `"none"` · example: `"none"`
      - `width` (`cloudflare-images-variants-update-a-variant.response.200.result.variant.options.width`; number, required) — Maximum width in image pixels.
        - minimum: `1` · example: `1366`
    - `neverRequireSignedURLs` (`cloudflare-images-variants-update-a-variant.response.200.result.variant.neverRequireSignedURLs`; boolean, optional) — Indicates whether the variant can access an image without a signature, regardless of image access control.
      - default: `false` · example: `true`
- `success` (`cloudflare-images-variants-update-a-variant.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update a variant response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "variant": {
      "id": "hero",
      "neverRequireSignedURLs": true,
      "options": {
        "fit": "scale-down",
        "height": 768,
        "metadata": "none",
        "width": 1366
      }
    }
  },
  "success": true
}
```

Any of the following:

- `images_image_variant_simple_response`
  - `errors` (`images_image_variant_simple_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_image_variant_simple_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_image_variant_simple_response.errors.message`; string, required)
  - `messages` (`images_image_variant_simple_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_image_variant_simple_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_image_variant_simple_response.messages.message`; string, required)
  - `result` (`images_image_variant_simple_response.result`; object, required)
    - `variant` (`images_image_variant_simple_response.result.variant`; object, optional)
      - `id` (`images_image_variant_simple_response.result.variant.id`; string, required)
        - maxLength: `99` · pattern: `^[a-zA-Z0-9]+$` · example: `"hero"`
      - `options` (`images_image_variant_simple_response.result.variant.options`; object, required) — Allows you to define image resizing sizes for different use cases.
        - `fit` (`images_image_variant_simple_response.result.variant.options.fit`; string, required) — The fit property describes how the width and height dimensions should be interpreted.
          - one of `"scale-down"`, `"contain"`, `"cover"`, `"crop"`, `"pad"` · example: `"scale-down"`
        - `height` (`images_image_variant_simple_response.result.variant.options.height`; number, required) — Maximum height in image pixels.
          - minimum: `1` · example: `768`
        - `metadata` (`images_image_variant_simple_response.result.variant.options.metadata`; string, required) — What EXIF data should be preserved in the output image.
          - one of `"keep"`, `"copyright"`, `"none"` · example: `"none"`
        - `width` (`images_image_variant_simple_response.result.variant.options.width`; number, required) — Maximum width in image pixels.
          - minimum: `1` · example: `1366`
      - `neverRequireSignedURLs` (`images_image_variant_simple_response.result.variant.neverRequireSignedURLs`; boolean, optional) — Indicates whether the variant can access an image without a signature, regardless of image access control.
        - default: `false` · example: `true`
  - `success` (`images_image_variant_simple_response.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/variants/methods/edit/index.md
