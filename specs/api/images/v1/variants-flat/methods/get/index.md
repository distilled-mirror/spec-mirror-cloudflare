---
title: "Variant details (flat)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Variant details (flat)

> **Deprecated.**

Path: API Reference › Images › V1 › Variants Flat

`GET /accounts/{account_id}/images/v1/variants/{variant_id}/flat`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v1/variants/{variant_id}/flat`

Fetch details for a single variant with properties at the top level of the result.

Accepted token permissions (at least one required): `Images Metadata Read`, `Images Read`, `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `variant_id` (`cloudflare-images-variants-variant-details-flat.path.variant_id`; string, required)
  - maxLength: `99` · pattern: `^[a-zA-Z0-9]+$` · example: `"hero"`
- `account_id` (`cloudflare-images-variants-variant-details-flat.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v1/variants/$VARIANT_ID/flat \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Variant details flat response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "hero",
    "neverRequireSignedURLs": true,
    "options": {
      "fit": "scale-down",
      "height": 768,
      "metadata": "none",
      "width": 1366
    }
  },
  "success": true
}
```

- `errors` (`cloudflare-images-variants-variant-details-flat.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-variants-variant-details-flat.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-variants-variant-details-flat.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-variants-variant-details-flat.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-variants-variant-details-flat.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-variants-variant-details-flat.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-variants-variant-details-flat.response.200.result`; object, required)
  - `id` (`cloudflare-images-variants-variant-details-flat.response.200.result.id`; string, required)
    - maxLength: `99` · pattern: `^[a-zA-Z0-9]+$` · example: `"hero"`
  - `options` (`cloudflare-images-variants-variant-details-flat.response.200.result.options`; object, required) — Allows you to define image resizing sizes for different use cases.
    - `fit` (`cloudflare-images-variants-variant-details-flat.response.200.result.options.fit`; string, required) — The fit property describes how the width and height dimensions should be interpreted.
      - one of `"scale-down"`, `"contain"`, `"cover"`, `"crop"`, `"pad"` · example: `"scale-down"`
    - `height` (`cloudflare-images-variants-variant-details-flat.response.200.result.options.height`; number, required) — Maximum height in image pixels.
      - minimum: `1` · example: `768`
    - `metadata` (`cloudflare-images-variants-variant-details-flat.response.200.result.options.metadata`; string, required) — What EXIF data should be preserved in the output image.
      - one of `"keep"`, `"copyright"`, `"none"` · example: `"none"`
    - `width` (`cloudflare-images-variants-variant-details-flat.response.200.result.options.width`; number, required) — Maximum width in image pixels.
      - minimum: `1` · example: `1366`
  - `neverRequireSignedURLs` (`cloudflare-images-variants-variant-details-flat.response.200.result.neverRequireSignedURLs`; boolean, optional) — Indicates whether the variant can access an image without a signature, regardless of image access control.
    - default: `false` · example: `true`
- `success` (`cloudflare-images-variants-variant-details-flat.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Variant details flat response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "hero",
    "neverRequireSignedURLs": true,
    "options": {
      "fit": "scale-down",
      "height": 768,
      "metadata": "none",
      "width": 1366
    }
  },
  "success": true
}
```

Any of the following:

- `images_image_variant_flat_response`
  - `errors` (`images_image_variant_flat_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_image_variant_flat_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_image_variant_flat_response.errors.message`; string, required)
  - `messages` (`images_image_variant_flat_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_image_variant_flat_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_image_variant_flat_response.messages.message`; string, required)
  - `result` (`images_image_variant_flat_response.result`; object, required)
    - `id` (`images_image_variant_flat_response.result.id`; string, required)
      - maxLength: `99` · pattern: `^[a-zA-Z0-9]+$` · example: `"hero"`
    - `options` (`images_image_variant_flat_response.result.options`; object, required) — Allows you to define image resizing sizes for different use cases.
      - `fit` (`images_image_variant_flat_response.result.options.fit`; string, required) — The fit property describes how the width and height dimensions should be interpreted.
        - one of `"scale-down"`, `"contain"`, `"cover"`, `"crop"`, `"pad"` · example: `"scale-down"`
      - `height` (`images_image_variant_flat_response.result.options.height`; number, required) — Maximum height in image pixels.
        - minimum: `1` · example: `768`
      - `metadata` (`images_image_variant_flat_response.result.options.metadata`; string, required) — What EXIF data should be preserved in the output image.
        - one of `"keep"`, `"copyright"`, `"none"` · example: `"none"`
      - `width` (`images_image_variant_flat_response.result.options.width`; number, required) — Maximum width in image pixels.
        - minimum: `1` · example: `1366`
    - `neverRequireSignedURLs` (`images_image_variant_flat_response.result.neverRequireSignedURLs`; boolean, optional) — Indicates whether the variant can access an image without a signature, regardless of image access control.
      - default: `false` · example: `true`
  - `success` (`images_image_variant_flat_response.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/v1/variants-flat/methods/get/index.md
