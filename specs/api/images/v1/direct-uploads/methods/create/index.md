---
title: "Create authenticated direct upload URL V1"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create authenticated direct upload URL V1

> **Deprecated.**

Path: API Reference › Images › V1 › Direct Uploads

`POST /accounts/{account_id}/images/v1/direct_upload`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v1/direct_upload`

Direct uploads allow users to upload images without API keys. A common use
case are web apps, client-side applications, or mobile devices where users
upload content directly to Cloudflare Images. This method creates a one-time
upload URL. Use the V2 endpoint for additional features such as custom IDs and
metadata.

Accepted token permissions (at least one required): `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-create-authenticated-direct-upload-url-v-1.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `expiry` (`cloudflare-images-create-authenticated-direct-upload-url-v-1.expiry`; string, optional) — The date after which the upload will not be accepted. Minimum: Now + 2 minutes. Maximum: Now + 6 hours.
  - format: `date-time` · example: `"2021-01-02T02:20:00Z"`

## Example request

```json
{
  "expiry": "2021-01-02T02:20:00Z"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v1/direct_upload \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"expiry":"2021-01-02T02:20:00Z"}'
```

## Responses

### 200

Create authenticated direct upload URL V1 response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "e22e9e6b-c02b-42fd-c405-6c32af5fe600",
    "uploadURL": "https://upload.imagedelivery.net/FxUufywByo0m2v3xhKSiU8/e22e9e6b-c02b-42fd-c405-6c32af5fe600"
  },
  "success": true
}
```

- `errors` (`cloudflare-images-create-authenticated-direct-upload-url-v-1.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-create-authenticated-direct-upload-url-v-1.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-create-authenticated-direct-upload-url-v-1.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-create-authenticated-direct-upload-url-v-1.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-create-authenticated-direct-upload-url-v-1.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-create-authenticated-direct-upload-url-v-1.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-create-authenticated-direct-upload-url-v-1.response.200.result`; object, required)
  - `id` (`cloudflare-images-create-authenticated-direct-upload-url-v-1.response.200.result.id`; string, optional) — Image unique identifier.
    - example: `"e22e9e6b-c02b-42fd-c405-6c32af5fe600"`
  - `uploadURL` (`cloudflare-images-create-authenticated-direct-upload-url-v-1.response.200.result.uploadURL`; string, optional) — The URL the unauthenticated upload can be performed to using a single HTTP POST (multipart/form-data) request.
    - example: `"https://upload.imagedelivery.net/FxUufywByo0m2v3xhKSiU8/e22e9e6b-c02b-42fd-c405-6c32af5fe600"`
- `success` (`cloudflare-images-create-authenticated-direct-upload-url-v-1.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create authenticated direct upload URL V1 response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "e22e9e6b-c02b-42fd-c405-6c32af5fe600",
    "uploadURL": "https://upload.imagedelivery.net/FxUufywByo0m2v3xhKSiU8/e22e9e6b-c02b-42fd-c405-6c32af5fe600"
  },
  "success": true
}
```

Any of the following:

- `images_image_direct_upload_response_v1`
  - `errors` (`images_image_direct_upload_response_v1.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_image_direct_upload_response_v1.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_image_direct_upload_response_v1.errors.message`; string, required)
  - `messages` (`images_image_direct_upload_response_v1.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_image_direct_upload_response_v1.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_image_direct_upload_response_v1.messages.message`; string, required)
  - `result` (`images_image_direct_upload_response_v1.result`; object, required)
    - `id` (`images_image_direct_upload_response_v1.result.id`; string, optional) — Image unique identifier.
      - example: `"e22e9e6b-c02b-42fd-c405-6c32af5fe600"`
    - `uploadURL` (`images_image_direct_upload_response_v1.result.uploadURL`; string, optional) — The URL the unauthenticated upload can be performed to using a single HTTP POST (multipart/form-data) request.
      - example: `"https://upload.imagedelivery.net/FxUufywByo0m2v3xhKSiU8/e22e9e6b-c02b-42fd-c405-6c32af5fe600"`
  - `success` (`images_image_direct_upload_response_v1.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/v1/direct-uploads/methods/create/index.md
