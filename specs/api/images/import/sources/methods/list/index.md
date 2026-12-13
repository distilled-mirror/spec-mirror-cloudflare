---
title: "List sourcing kit sources"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List sourcing kit sources

Path: API Reference › Images › Import › Sources

`GET /accounts/{account_id}/images/v2/sourcingkit/sources`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v2/sourcingkit/sources`

List sources configured for CF Images imports.

Accepted token permissions (at least one required): `Images Metadata Read`, `Images Read`, `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-sourcingkit-list-sources.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `offset` (`cloudflare-images-sourcingkit-list-sources.query.offset`; integer, optional) — Number of items to skip before returning results.
  - minimum: `0` · default: `0`
- `limit` (`cloudflare-images-sourcingkit-list-sources.query.limit`; integer, optional) — Maximum number of items to return.
  - maximum: `100` · minimum: `1` · default: `25`
- `name` (`cloudflare-images-sourcingkit-list-sources.query.name`; string, optional) — Filter sources by name (partial match).

## Code samples

### cf CLI

```cf
cf images import sources list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v2/sourcingkit/sources \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List sourcing kit sources response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "sources": [
      {
        "bucket": "my-images-bucket",
        "createdAt": "2019-08-24T14:15:22Z",
        "id": "5ca167e6-4e40-4ced-a209-ca1b9dd6a265",
        "name": "my-s3-bucket",
        "region": "us-east-1",
        "updatedAt": "2019-08-24T14:15:22Z",
        "vendor": "s3"
      }
    ]
  },
  "success": true
}
```

- `errors` (`cloudflare-images-sourcingkit-list-sources.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-list-sources.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-list-sources.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-sourcingkit-list-sources.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-list-sources.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-list-sources.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-sourcingkit-list-sources.response.200.result`; object, required)
  - `sources` (`cloudflare-images-sourcingkit-list-sources.response.200.result.sources`; array of object, optional)
    - `bucket` (`cloudflare-images-sourcingkit-list-sources.response.200.result.sources.bucket`; string, optional) — The name of the storage bucket.
      - example: `"my-images-bucket"`
    - `createdAt` (`cloudflare-images-sourcingkit-list-sources.response.200.result.sources.createdAt`; string, optional) — When the source was created.
      - format: `date-time`
    - `id` (`cloudflare-images-sourcingkit-list-sources.response.200.result.sources.id`; string, optional) — Source unique identifier.
      - format: `uuid` · example: `"5ca167e6-4e40-4ced-a209-ca1b9dd6a265"`
    - `name` (`cloudflare-images-sourcingkit-list-sources.response.200.result.sources.name`; string, optional) — A human-readable name for the source.
      - example: `"my-s3-bucket"`
    - `region` (`cloudflare-images-sourcingkit-list-sources.response.200.result.sources.region`; string, optional, nullable) — The region of the storage bucket (S3 sources only).
      - example: `"us-east-1"`
    - `updatedAt` (`cloudflare-images-sourcingkit-list-sources.response.200.result.sources.updatedAt`; string, optional) — When the source was last updated.
      - format: `date-time`
    - `vendor` (`cloudflare-images-sourcingkit-list-sources.response.200.result.sources.vendor`; string, optional) — The cloud storage vendor of the source bucket.
      - one of `"s3"`, `"r2"` · example: `"s3"`
- `success` (`cloudflare-images-sourcingkit-list-sources.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

List sourcing kit sources response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "sources": [
      {
        "bucket": "my-images-bucket",
        "createdAt": "2019-08-24T14:15:22Z",
        "id": "5ca167e6-4e40-4ced-a209-ca1b9dd6a265",
        "name": "my-s3-bucket",
        "region": "us-east-1",
        "updatedAt": "2019-08-24T14:15:22Z",
        "vendor": "s3"
      }
    ]
  },
  "success": true
}
```

Any of the following:

- `images_sourcingkit_source_list_response`
  - `errors` (`images_sourcingkit_source_list_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_source_list_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_source_list_response.errors.message`; string, required)
  - `messages` (`images_sourcingkit_source_list_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_source_list_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_source_list_response.messages.message`; string, required)
  - `result` (`images_sourcingkit_source_list_response.result`; object, required)
    - `sources` (`images_sourcingkit_source_list_response.result.sources`; array of object, optional)
      - `bucket` (`images_sourcingkit_source_list_response.result.sources.bucket`; string, optional) — The name of the storage bucket.
        - example: `"my-images-bucket"`
      - `createdAt` (`images_sourcingkit_source_list_response.result.sources.createdAt`; string, optional) — When the source was created.
        - format: `date-time`
      - `id` (`images_sourcingkit_source_list_response.result.sources.id`; string, optional) — Source unique identifier.
        - format: `uuid` · example: `"5ca167e6-4e40-4ced-a209-ca1b9dd6a265"`
      - `name` (`images_sourcingkit_source_list_response.result.sources.name`; string, optional) — A human-readable name for the source.
        - example: `"my-s3-bucket"`
      - `region` (`images_sourcingkit_source_list_response.result.sources.region`; string, optional, nullable) — The region of the storage bucket (S3 sources only).
        - example: `"us-east-1"`
      - `updatedAt` (`images_sourcingkit_source_list_response.result.sources.updatedAt`; string, optional) — When the source was last updated.
        - format: `date-time`
      - `vendor` (`images_sourcingkit_source_list_response.result.sources.vendor`; string, optional) — The cloud storage vendor of the source bucket.
        - one of `"s3"`, `"r2"` · example: `"s3"`
  - `success` (`images_sourcingkit_source_list_response.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/import/sources/methods/list/index.md
