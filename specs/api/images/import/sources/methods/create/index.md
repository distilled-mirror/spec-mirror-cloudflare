---
title: "Create a sourcing kit source"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a sourcing kit source

Path: API Reference › Images › Import › Sources

`POST /accounts/{account_id}/images/v2/sourcingkit/sources`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v2/sourcingkit/sources`

Configure an S3 source for CF Images imports.

Accepted token permissions (at least one required): `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-sourcingkit-create-source.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `bucket` (`cloudflare-images-sourcingkit-create-source.bucket`; string, required) — The name of the storage bucket.
  - maxLength: `128` · minLength: `1` · example: `"my-images-bucket"`
- `name` (`cloudflare-images-sourcingkit-create-source.name`; string, required) — A human-readable name for the source.
  - maxLength: `128` · minLength: `1` · example: `"my-s3-bucket"`
- `secret` (`cloudflare-images-sourcingkit-create-source.secret`; object, required) — Storage credentials for accessing the bucket. Shape depends on vendor.
- `vendor` (`cloudflare-images-sourcingkit-create-source.vendor`; string, required) — The cloud storage vendor of the source bucket.
  - one of `"s3"`, `"r2"` · example: `"s3"`
- `account` (`cloudflare-images-sourcingkit-create-source.account`; string, optional) — Account identifier for the bucket (required for R2 vendor).

## Example request

```json
{
  "account": "string",
  "bucket": "my-images-bucket",
  "name": "my-s3-bucket",
  "secret": {},
  "vendor": "s3"
}
```

## Code samples

### cf CLI

```cf
cf images import sources create \
    --bucket <bucket> \
    --name <name> \
    --secret <secret> \
    --vendor <vendor>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v2/sourcingkit/sources \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"bucket":"my-images-bucket","name":"my-s3-bucket","secret":{},"vendor":"s3"}'
```

## Responses

### 200

Create sourcing kit source response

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

- `errors` (`cloudflare-images-sourcingkit-create-source.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-create-source.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-create-source.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-sourcingkit-create-source.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-create-source.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-create-source.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-sourcingkit-create-source.response.200.result`; object, required)
  - `bucket` (`cloudflare-images-sourcingkit-create-source.response.200.result.bucket`; string, optional) — The name of the storage bucket.
    - example: `"my-images-bucket"`
  - `createdAt` (`cloudflare-images-sourcingkit-create-source.response.200.result.createdAt`; string, optional) — When the source was created.
    - format: `date-time`
  - `id` (`cloudflare-images-sourcingkit-create-source.response.200.result.id`; string, optional) — Source unique identifier.
    - format: `uuid` · example: `"5ca167e6-4e40-4ced-a209-ca1b9dd6a265"`
  - `name` (`cloudflare-images-sourcingkit-create-source.response.200.result.name`; string, optional) — A human-readable name for the source.
    - example: `"my-s3-bucket"`
  - `region` (`cloudflare-images-sourcingkit-create-source.response.200.result.region`; string, optional, nullable) — The region of the storage bucket (S3 sources only).
    - example: `"us-east-1"`
  - `updatedAt` (`cloudflare-images-sourcingkit-create-source.response.200.result.updatedAt`; string, optional) — When the source was last updated.
    - format: `date-time`
  - `vendor` (`cloudflare-images-sourcingkit-create-source.response.200.result.vendor`; string, optional) — The cloud storage vendor of the source bucket.
    - one of `"s3"`, `"r2"` · example: `"s3"`
- `success` (`cloudflare-images-sourcingkit-create-source.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create sourcing kit source response failure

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

- `images_sourcingkit_source_create_response`
  - `errors` (`images_sourcingkit_source_create_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_source_create_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_source_create_response.errors.message`; string, required)
  - `messages` (`images_sourcingkit_source_create_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_source_create_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_source_create_response.messages.message`; string, required)
  - `result` (`images_sourcingkit_source_create_response.result`; object, required)
    - `bucket` (`images_sourcingkit_source_create_response.result.bucket`; string, optional) — The name of the storage bucket.
      - example: `"my-images-bucket"`
    - `createdAt` (`images_sourcingkit_source_create_response.result.createdAt`; string, optional) — When the source was created.
      - format: `date-time`
    - `id` (`images_sourcingkit_source_create_response.result.id`; string, optional) — Source unique identifier.
      - format: `uuid` · example: `"5ca167e6-4e40-4ced-a209-ca1b9dd6a265"`
    - `name` (`images_sourcingkit_source_create_response.result.name`; string, optional) — A human-readable name for the source.
      - example: `"my-s3-bucket"`
    - `region` (`images_sourcingkit_source_create_response.result.region`; string, optional, nullable) — The region of the storage bucket (S3 sources only).
      - example: `"us-east-1"`
    - `updatedAt` (`images_sourcingkit_source_create_response.result.updatedAt`; string, optional) — When the source was last updated.
      - format: `date-time`
    - `vendor` (`images_sourcingkit_source_create_response.result.vendor`; string, optional) — The cloud storage vendor of the source bucket.
      - one of `"s3"`, `"r2"` · example: `"s3"`
  - `success` (`images_sourcingkit_source_create_response.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/import/sources/methods/create/index.md
