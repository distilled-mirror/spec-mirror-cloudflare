---
title: "Update a sourcing kit source"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a sourcing kit source

Path: API Reference › Images › Import › Sources

`PATCH /accounts/{account_id}/images/v2/sourcingkit/sources/{source_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v2/sourcingkit/sources/{source_id}`

Rename a source configured for CF Images imports.

Accepted token permissions (at least one required): `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-sourcingkit-update-source.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `source_id` (`cloudflare-images-sourcingkit-update-source.path.source_id`; string, required) — Sourcing kit resource identifier.
  - format: `uuid` · example: `"5ca167e6-4e40-4ced-a209-ca1b9dd6a265"`

## Request body

_Required._

- `name` (`cloudflare-images-sourcingkit-update-source.name`; string, required) — Updated name for the source.
  - maxLength: `128` · minLength: `1` · example: `"my-renamed-bucket"`

## Example request

```json
{
  "name": "my-renamed-bucket"
}
```

## Code samples

### cf CLI

```cf
cf images import sources update <source-id> \
    --name <name>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v2/sourcingkit/sources/$SOURCE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"my-renamed-bucket"}'
```

## Responses

### 200

Update sourcing kit source response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "bucket": "my-images-bucket",
    "createdAt": "2019-08-24T14:15:22Z",
    "id": "5ca167e6-4e40-4ced-a209-ca1b9dd6a265",
    "name": "my-s3-bucket",
    "region": "us-east-1",
    "updatedAt": "2019-08-24T14:15:22Z",
    "vendor": "s3"
  },
  "success": true
}
```

- `errors` (`cloudflare-images-sourcingkit-update-source.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-update-source.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-update-source.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-sourcingkit-update-source.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-update-source.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-update-source.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-sourcingkit-update-source.response.200.result`; object, required)
  - `bucket` (`cloudflare-images-sourcingkit-update-source.response.200.result.bucket`; string, optional) — The name of the storage bucket.
    - example: `"my-images-bucket"`
  - `createdAt` (`cloudflare-images-sourcingkit-update-source.response.200.result.createdAt`; string, optional) — When the source was created.
    - format: `date-time`
  - `id` (`cloudflare-images-sourcingkit-update-source.response.200.result.id`; string, optional) — Source unique identifier.
    - format: `uuid` · example: `"5ca167e6-4e40-4ced-a209-ca1b9dd6a265"`
  - `name` (`cloudflare-images-sourcingkit-update-source.response.200.result.name`; string, optional) — A human-readable name for the source.
    - example: `"my-s3-bucket"`
  - `region` (`cloudflare-images-sourcingkit-update-source.response.200.result.region`; string, optional, nullable) — The region of the storage bucket (S3 sources only).
    - example: `"us-east-1"`
  - `updatedAt` (`cloudflare-images-sourcingkit-update-source.response.200.result.updatedAt`; string, optional) — When the source was last updated.
    - format: `date-time`
  - `vendor` (`cloudflare-images-sourcingkit-update-source.response.200.result.vendor`; string, optional) — The cloud storage vendor of the source bucket.
    - one of `"s3"`, `"r2"` · example: `"s3"`
- `success` (`cloudflare-images-sourcingkit-update-source.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update sourcing kit source response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "bucket": "my-images-bucket",
    "createdAt": "2019-08-24T14:15:22Z",
    "id": "5ca167e6-4e40-4ced-a209-ca1b9dd6a265",
    "name": "my-s3-bucket",
    "region": "us-east-1",
    "updatedAt": "2019-08-24T14:15:22Z",
    "vendor": "s3"
  },
  "success": true
}
```

Any of the following:

- `images_sourcingkit_source_update_response`
  - `errors` (`images_sourcingkit_source_update_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_source_update_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_source_update_response.errors.message`; string, required)
  - `messages` (`images_sourcingkit_source_update_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_source_update_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_source_update_response.messages.message`; string, required)
  - `result` (`images_sourcingkit_source_update_response.result`; object, required)
    - `bucket` (`images_sourcingkit_source_update_response.result.bucket`; string, optional) — The name of the storage bucket.
      - example: `"my-images-bucket"`
    - `createdAt` (`images_sourcingkit_source_update_response.result.createdAt`; string, optional) — When the source was created.
      - format: `date-time`
    - `id` (`images_sourcingkit_source_update_response.result.id`; string, optional) — Source unique identifier.
      - format: `uuid` · example: `"5ca167e6-4e40-4ced-a209-ca1b9dd6a265"`
    - `name` (`images_sourcingkit_source_update_response.result.name`; string, optional) — A human-readable name for the source.
      - example: `"my-s3-bucket"`
    - `region` (`images_sourcingkit_source_update_response.result.region`; string, optional, nullable) — The region of the storage bucket (S3 sources only).
      - example: `"us-east-1"`
    - `updatedAt` (`images_sourcingkit_source_update_response.result.updatedAt`; string, optional) — When the source was last updated.
      - format: `date-time`
    - `vendor` (`images_sourcingkit_source_update_response.result.vendor`; string, optional) — The cloud storage vendor of the source bucket.
      - one of `"s3"`, `"r2"` · example: `"s3"`
  - `success` (`images_sourcingkit_source_update_response.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/import/sources/methods/update/index.md
