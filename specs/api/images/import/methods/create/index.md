---
title: "Create a sourcing kit migration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a sourcing kit migration

Path: API Reference › Images › Import

`POST /accounts/{account_id}/images/v2/sourcingkit/migrations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v2/sourcingkit/migrations`

Create a pending CF Images import from a configured source.

Accepted token permissions (at least one required): `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-sourcingkit-create-migration.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `sourceId` (`cloudflare-images-sourcingkit-create-migration.sourceId`; string, required) — The identifier of the source to migrate from.
  - format: `uuid`
- `conflictBehaviour` (`cloudflare-images-sourcingkit-create-migration.conflictBehaviour`; string, optional) — How to handle objects that already exist at the destination.
  - one of `"skip"`, `"overwrite"` · default: `"skip"`
- `excludedContentTypes` (`cloudflare-images-sourcingkit-create-migration.excludedContentTypes`; array of string, optional) — Content types to skip during migration.
  - one of `"image/jpeg"`, `"image/png"`, `"image/webp"`, `"image/gif"`, `"image/avif"`, `"image/heic"`, `"image/svg+xml"`
- `pathPrefix` (`cloudflare-images-sourcingkit-create-migration.pathPrefix`; string, optional) — Prefix to prepend to image custom IDs.
  - maxLength: `128` · minLength: `1`
- `rootDirectory` (`cloudflare-images-sourcingkit-create-migration.rootDirectory`; string, optional) — Only import objects under this prefix in the source bucket.
  - maxLength: `128` · minLength: `1`

## Example request

```json
{
  "conflictBehaviour": "skip",
  "excludedContentTypes": [
    "image/jpeg"
  ],
  "pathPrefix": "string",
  "rootDirectory": "string",
  "sourceId": "797f5a94-3689-4ac8-82fd-d749511ea2b2"
}
```

## Code samples

### cf CLI

```cf
cf images import create \
    --source-id <source-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v2/sourcingkit/migrations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"sourceId":"<sourceId>"}'
```

## Responses

### 200

Create sourcing kit migration response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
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
  },
  "success": true
}
```

- `errors` (`cloudflare-images-sourcingkit-create-migration.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-create-migration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-create-migration.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-sourcingkit-create-migration.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-create-migration.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-create-migration.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-sourcingkit-create-migration.response.200.result`; object, required)
  - `conflictBehaviour` (`cloudflare-images-sourcingkit-create-migration.response.200.result.conflictBehaviour`; string, optional) — How to handle objects that already exist at the destination.
    - one of `"skip"`, `"overwrite"` · default: `"skip"`
  - `createdAt` (`cloudflare-images-sourcingkit-create-migration.response.200.result.createdAt`; string, optional)
    - format: `date-time`
  - `endedAt` (`cloudflare-images-sourcingkit-create-migration.response.200.result.endedAt`; string, optional, nullable)
    - format: `date-time`
  - `excludedContentTypes` (`cloudflare-images-sourcingkit-create-migration.response.200.result.excludedContentTypes`; array of string, optional, nullable) — Content types to skip during migration.
    - one of `"image/jpeg"`, `"image/png"`, `"image/webp"`, `"image/gif"`, `"image/avif"`, `"image/heic"`, `"image/svg+xml"`
  - `id` (`cloudflare-images-sourcingkit-create-migration.response.200.result.id`; string, optional) — Migration unique identifier.
    - format: `uuid`
  - `imagesPathPrefix` (`cloudflare-images-sourcingkit-create-migration.response.200.result.imagesPathPrefix`; string, optional, nullable) — Alias for pathPrefix (deprecated).
  - `logStopped` (`cloudflare-images-sourcingkit-create-migration.response.200.result.logStopped`; boolean, optional) — Whether logging was stopped due to excessive log volume.
  - `pathPrefix` (`cloudflare-images-sourcingkit-create-migration.response.200.result.pathPrefix`; string, optional, nullable) — Prefix to prepend to image custom IDs.
  - `rootDirectory` (`cloudflare-images-sourcingkit-create-migration.response.200.result.rootDirectory`; string, optional, nullable) — Only import objects under this prefix in the source bucket.
  - `sourceId` (`cloudflare-images-sourcingkit-create-migration.response.200.result.sourceId`; string, optional, nullable) — The source this migration imports from.
    - format: `uuid`
  - `startedAt` (`cloudflare-images-sourcingkit-create-migration.response.200.result.startedAt`; string, optional, nullable)
    - format: `date-time`
  - `status` (`cloudflare-images-sourcingkit-create-migration.response.200.result.status`; string, optional) — Current status of the migration.
    - one of `"pending"`, `"processing"`, `"success"`, `"error"`, `"aborted"`
- `success` (`cloudflare-images-sourcingkit-create-migration.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create sourcing kit migration response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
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
  },
  "success": true
}
```

Any of the following:

- `images_sourcingkit_migration_create_response`
  - `errors` (`images_sourcingkit_migration_create_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_migration_create_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_migration_create_response.errors.message`; string, required)
  - `messages` (`images_sourcingkit_migration_create_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_migration_create_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_migration_create_response.messages.message`; string, required)
  - `result` (`images_sourcingkit_migration_create_response.result`; object, required)
    - `conflictBehaviour` (`images_sourcingkit_migration_create_response.result.conflictBehaviour`; string, optional) — How to handle objects that already exist at the destination.
      - one of `"skip"`, `"overwrite"` · default: `"skip"`
    - `createdAt` (`images_sourcingkit_migration_create_response.result.createdAt`; string, optional)
      - format: `date-time`
    - `endedAt` (`images_sourcingkit_migration_create_response.result.endedAt`; string, optional, nullable)
      - format: `date-time`
    - `excludedContentTypes` (`images_sourcingkit_migration_create_response.result.excludedContentTypes`; array of string, optional, nullable) — Content types to skip during migration.
      - one of `"image/jpeg"`, `"image/png"`, `"image/webp"`, `"image/gif"`, `"image/avif"`, `"image/heic"`, `"image/svg+xml"`
    - `id` (`images_sourcingkit_migration_create_response.result.id`; string, optional) — Migration unique identifier.
      - format: `uuid`
    - `imagesPathPrefix` (`images_sourcingkit_migration_create_response.result.imagesPathPrefix`; string, optional, nullable) — Alias for pathPrefix (deprecated).
    - `logStopped` (`images_sourcingkit_migration_create_response.result.logStopped`; boolean, optional) — Whether logging was stopped due to excessive log volume.
    - `pathPrefix` (`images_sourcingkit_migration_create_response.result.pathPrefix`; string, optional, nullable) — Prefix to prepend to image custom IDs.
    - `rootDirectory` (`images_sourcingkit_migration_create_response.result.rootDirectory`; string, optional, nullable) — Only import objects under this prefix in the source bucket.
    - `sourceId` (`images_sourcingkit_migration_create_response.result.sourceId`; string, optional, nullable) — The source this migration imports from.
      - format: `uuid`
    - `startedAt` (`images_sourcingkit_migration_create_response.result.startedAt`; string, optional, nullable)
      - format: `date-time`
    - `status` (`images_sourcingkit_migration_create_response.result.status`; string, optional) — Current status of the migration.
      - one of `"pending"`, `"processing"`, `"success"`, `"error"`, `"aborted"`
  - `success` (`images_sourcingkit_migration_create_response.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/import/methods/create/index.md
