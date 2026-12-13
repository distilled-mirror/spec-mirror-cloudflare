---
title: "Update Images account configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Images account configuration

Path: API Reference › Images › Config

`PATCH /accounts/{account_id}/images/v1/config`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v1/config`

Update account-level Cloudflare Images settings. Only the settings included in the request are changed.

Accepted token permissions (at least one required): `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-config-edit.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `flexible_variants` (`cloudflare-images-config-edit.flexible_variants`; boolean, optional) — Whether flexible variants are enabled. When `true`, hosted images can be transformed with options in the URL (for example `https://imagedelivery.net/<ACCOUNT_HASH>/<IMAGE_ID>/w=400,sharpen=3`) instead of only through named variants. When `false` or absent, only named variants can be requested.
  - default: `false` · example: `true`
- `preserve_content_credentials` (`cloudflare-images-config-edit.preserve_content_credentials`; boolean, optional) — Retain C2PA provenance metadata on images delivered from hosted Cloudflare Images. When enabled, Cloudflare keeps any existing Content Credentials in the source image and cryptographically signs the transformations it applies during delivery.
  - default: `false` · example: `true`

## Example request

```json
{
  "preserve_content_credentials": true
}
```

## Code samples

### cf CLI

```cf
cf images config edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v1/config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"preserve_content_credentials":true}'
```

## Responses

### 200

Update Images account configuration response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "flexible_variants": true,
    "preserve_content_credentials": true
  },
  "success": true
}
```

- `errors` (`cloudflare-images-config-edit.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-config-edit.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-config-edit.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-config-edit.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-config-edit.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-config-edit.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-config-edit.response.200.result`; object, required) — Account-level Cloudflare Images settings. Settings that are `false` may be omitted from responses; treat an absent setting as `false`.
  - `flexible_variants` (`cloudflare-images-config-edit.response.200.result.flexible_variants`; boolean, optional) — Whether flexible variants are enabled. When `true`, hosted images can be transformed with options in the URL (for example `https://imagedelivery.net/<ACCOUNT_HASH>/<IMAGE_ID>/w=400,sharpen=3`) instead of only through named variants. When `false` or absent, only named variants can be requested.
    - default: `false` · example: `true`
  - `preserve_content_credentials` (`cloudflare-images-config-edit.response.200.result.preserve_content_credentials`; boolean, optional) — Retain C2PA provenance metadata on images delivered from hosted Cloudflare Images. When enabled, Cloudflare keeps any existing Content Credentials in the source image and cryptographically signs the transformations it applies during delivery.
    - default: `false` · example: `true`
- `success` (`cloudflare-images-config-edit.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update Images account configuration response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "flexible_variants": true,
    "preserve_content_credentials": true
  },
  "success": true
}
```

Any of the following:

- `images_images_config_response`
  - `errors` (`images_images_config_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_images_config_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_images_config_response.errors.message`; string, required)
  - `messages` (`images_images_config_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_images_config_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_images_config_response.messages.message`; string, required)
  - `result` (`images_images_config_response.result`; object, required) — Account-level Cloudflare Images settings. Settings that are `false` may be omitted from responses; treat an absent setting as `false`.
    - `flexible_variants` (`images_images_config_response.result.flexible_variants`; boolean, optional) — Whether flexible variants are enabled. When `true`, hosted images can be transformed with options in the URL (for example `https://imagedelivery.net/<ACCOUNT_HASH>/<IMAGE_ID>/w=400,sharpen=3`) instead of only through named variants. When `false` or absent, only named variants can be requested.
      - default: `false` · example: `true`
    - `preserve_content_credentials` (`images_images_config_response.result.preserve_content_credentials`; boolean, optional) — Retain C2PA provenance metadata on images delivered from hosted Cloudflare Images. When enabled, Cloudflare keeps any existing Content Credentials in the source image and cryptographically signs the transformations it applies during delivery.
      - default: `false` · example: `true`
  - `success` (`images_images_config_response.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/config/methods/edit/index.md
