---
title: "List sourcing kit migrations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List sourcing kit migrations

Path: API Reference › Images › Import

`GET /accounts/{account_id}/images/v2/sourcingkit/migrations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v2/sourcingkit/migrations`

List CF Images imports.

Accepted token permissions (at least one required): `Images Metadata Read`, `Images Read`, `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-sourcingkit-list-migrations.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `offset` (`cloudflare-images-sourcingkit-list-migrations.query.offset`; integer, optional) — Number of items to skip before returning results.
  - minimum: `0` · default: `0`
- `limit` (`cloudflare-images-sourcingkit-list-migrations.query.limit`; integer, optional) — Maximum number of items to return.
  - maximum: `100` · minimum: `1` · default: `25`

## Code samples

### cf CLI

```cf
cf images import list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v2/sourcingkit/migrations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List sourcing kit migrations response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "migrations": [
      {
        "conflictBehaviour": "skip",
        "createdAt": "2019-08-24T14:15:22Z",
        "endedAt": "2019-08-24T14:15:22Z",
        "excludedContentTypes": [
          "image/jpeg"
        ],
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "imagesPathPrefix": "string",
        "logStopped": true,
        "pathPrefix": "string",
        "rootDirectory": "string",
        "sourceId": "797f5a94-3689-4ac8-82fd-d749511ea2b2",
        "startedAt": "2019-08-24T14:15:22Z",
        "status": "pending"
      }
    ]
  },
  "success": true
}
```

- `errors` (`cloudflare-images-sourcingkit-list-migrations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-list-migrations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-list-migrations.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-sourcingkit-list-migrations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-list-migrations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-list-migrations.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-sourcingkit-list-migrations.response.200.result`; object, required)
  - `migrations` (`cloudflare-images-sourcingkit-list-migrations.response.200.result.migrations`; array of object, optional)
    - `conflictBehaviour` (`cloudflare-images-sourcingkit-list-migrations.response.200.result.migrations.conflictBehaviour`; string, optional) — How to handle objects that already exist at the destination.
      - one of `"skip"`, `"overwrite"` · default: `"skip"`
    - `createdAt` (`cloudflare-images-sourcingkit-list-migrations.response.200.result.migrations.createdAt`; string, optional)
      - format: `date-time`
    - `endedAt` (`cloudflare-images-sourcingkit-list-migrations.response.200.result.migrations.endedAt`; string, optional, nullable)
      - format: `date-time`
    - `excludedContentTypes` (`cloudflare-images-sourcingkit-list-migrations.response.200.result.migrations.excludedContentTypes`; array of string, optional, nullable) — Content types to skip during migration.
      - one of `"image/jpeg"`, `"image/png"`, `"image/webp"`, `"image/gif"`, `"image/avif"`, `"image/heic"`, `"image/svg+xml"`
    - `id` (`cloudflare-images-sourcingkit-list-migrations.response.200.result.migrations.id`; string, optional) — Migration unique identifier.
      - format: `uuid`
    - `imagesPathPrefix` (`cloudflare-images-sourcingkit-list-migrations.response.200.result.migrations.imagesPathPrefix`; string, optional, nullable) — Alias for pathPrefix (deprecated).
    - `logStopped` (`cloudflare-images-sourcingkit-list-migrations.response.200.result.migrations.logStopped`; boolean, optional) — Whether logging was stopped due to excessive log volume.
    - `pathPrefix` (`cloudflare-images-sourcingkit-list-migrations.response.200.result.migrations.pathPrefix`; string, optional, nullable) — Prefix to prepend to image custom IDs.
    - `rootDirectory` (`cloudflare-images-sourcingkit-list-migrations.response.200.result.migrations.rootDirectory`; string, optional, nullable) — Only import objects under this prefix in the source bucket.
    - `sourceId` (`cloudflare-images-sourcingkit-list-migrations.response.200.result.migrations.sourceId`; string, optional, nullable) — The source this migration imports from.
      - format: `uuid`
    - `startedAt` (`cloudflare-images-sourcingkit-list-migrations.response.200.result.migrations.startedAt`; string, optional, nullable)
      - format: `date-time`
    - `status` (`cloudflare-images-sourcingkit-list-migrations.response.200.result.migrations.status`; string, optional) — Current status of the migration.
      - one of `"pending"`, `"processing"`, `"success"`, `"error"`, `"aborted"`
- `success` (`cloudflare-images-sourcingkit-list-migrations.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

List sourcing kit migrations response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "migrations": [
      {
        "conflictBehaviour": "skip",
        "createdAt": "2019-08-24T14:15:22Z",
        "endedAt": "2019-08-24T14:15:22Z",
        "excludedContentTypes": [
          "image/jpeg"
        ],
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "imagesPathPrefix": "string",
        "logStopped": true,
        "pathPrefix": "string",
        "rootDirectory": "string",
        "sourceId": "797f5a94-3689-4ac8-82fd-d749511ea2b2",
        "startedAt": "2019-08-24T14:15:22Z",
        "status": "pending"
      }
    ]
  },
  "success": true
}
```

Any of the following:

- `images_sourcingkit_migration_list_response`
  - `errors` (`images_sourcingkit_migration_list_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_migration_list_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_migration_list_response.errors.message`; string, required)
  - `messages` (`images_sourcingkit_migration_list_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_migration_list_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_migration_list_response.messages.message`; string, required)
  - `result` (`images_sourcingkit_migration_list_response.result`; object, required)
    - `migrations` (`images_sourcingkit_migration_list_response.result.migrations`; array of object, optional)
      - `conflictBehaviour` (`images_sourcingkit_migration_list_response.result.migrations.conflictBehaviour`; string, optional) — How to handle objects that already exist at the destination.
        - one of `"skip"`, `"overwrite"` · default: `"skip"`
      - `createdAt` (`images_sourcingkit_migration_list_response.result.migrations.createdAt`; string, optional)
        - format: `date-time`
      - `endedAt` (`images_sourcingkit_migration_list_response.result.migrations.endedAt`; string, optional, nullable)
        - format: `date-time`
      - `excludedContentTypes` (`images_sourcingkit_migration_list_response.result.migrations.excludedContentTypes`; array of string, optional, nullable) — Content types to skip during migration.
        - one of `"image/jpeg"`, `"image/png"`, `"image/webp"`, `"image/gif"`, `"image/avif"`, `"image/heic"`, `"image/svg+xml"`
      - `id` (`images_sourcingkit_migration_list_response.result.migrations.id`; string, optional) — Migration unique identifier.
        - format: `uuid`
      - `imagesPathPrefix` (`images_sourcingkit_migration_list_response.result.migrations.imagesPathPrefix`; string, optional, nullable) — Alias for pathPrefix (deprecated).
      - `logStopped` (`images_sourcingkit_migration_list_response.result.migrations.logStopped`; boolean, optional) — Whether logging was stopped due to excessive log volume.
      - `pathPrefix` (`images_sourcingkit_migration_list_response.result.migrations.pathPrefix`; string, optional, nullable) — Prefix to prepend to image custom IDs.
      - `rootDirectory` (`images_sourcingkit_migration_list_response.result.migrations.rootDirectory`; string, optional, nullable) — Only import objects under this prefix in the source bucket.
      - `sourceId` (`images_sourcingkit_migration_list_response.result.migrations.sourceId`; string, optional, nullable) — The source this migration imports from.
        - format: `uuid`
      - `startedAt` (`images_sourcingkit_migration_list_response.result.migrations.startedAt`; string, optional, nullable)
        - format: `date-time`
      - `status` (`images_sourcingkit_migration_list_response.result.migrations.status`; string, optional) — Current status of the migration.
        - one of `"pending"`, `"processing"`, `"success"`, `"error"`, `"aborted"`
  - `success` (`images_sourcingkit_migration_list_response.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/import/methods/list/index.md
