---
title: "Abort a migration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Abort a migration

Path: API Reference › Images › Import

`PATCH /accounts/{account_id}/images/v2/sourcingkit/migrations/{migration_id}/lifecycle/abort`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v2/sourcingkit/migrations/{migration_id}/lifecycle/abort`

Abort a running CF Images import. Already imported images will remain.

Accepted token permissions (at least one required): `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-sourcingkit-abort-migration.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `migration_id` (`cloudflare-images-sourcingkit-abort-migration.path.migration_id`; string, required) — Sourcing kit resource identifier.
  - format: `uuid` · example: `"5ca167e6-4e40-4ced-a209-ca1b9dd6a265"`

## Code samples

### cf CLI

```cf
cf images import abort <migration-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v2/sourcingkit/migrations/$MIGRATION_ID/lifecycle/abort \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Abort migration response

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

- `errors` (`cloudflare-images-sourcingkit-abort-migration.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-abort-migration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-abort-migration.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-sourcingkit-abort-migration.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-abort-migration.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-abort-migration.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-sourcingkit-abort-migration.response.200.result`; object, required)
  - `conflictBehaviour` (`cloudflare-images-sourcingkit-abort-migration.response.200.result.conflictBehaviour`; string, optional) — How to handle objects that already exist at the destination.
    - one of `"skip"`, `"overwrite"` · default: `"skip"`
  - `createdAt` (`cloudflare-images-sourcingkit-abort-migration.response.200.result.createdAt`; string, optional)
    - format: `date-time`
  - `endedAt` (`cloudflare-images-sourcingkit-abort-migration.response.200.result.endedAt`; string, optional, nullable)
    - format: `date-time`
  - `excludedContentTypes` (`cloudflare-images-sourcingkit-abort-migration.response.200.result.excludedContentTypes`; array of string, optional, nullable) — Content types to skip during migration.
    - one of `"image/jpeg"`, `"image/png"`, `"image/webp"`, `"image/gif"`, `"image/avif"`, `"image/heic"`, `"image/svg+xml"`
  - `id` (`cloudflare-images-sourcingkit-abort-migration.response.200.result.id`; string, optional) — Migration unique identifier.
    - format: `uuid`
  - `imagesPathPrefix` (`cloudflare-images-sourcingkit-abort-migration.response.200.result.imagesPathPrefix`; string, optional, nullable) — Alias for pathPrefix (deprecated).
  - `logStopped` (`cloudflare-images-sourcingkit-abort-migration.response.200.result.logStopped`; boolean, optional) — Whether logging was stopped due to excessive log volume.
  - `pathPrefix` (`cloudflare-images-sourcingkit-abort-migration.response.200.result.pathPrefix`; string, optional, nullable) — Prefix to prepend to image custom IDs.
  - `rootDirectory` (`cloudflare-images-sourcingkit-abort-migration.response.200.result.rootDirectory`; string, optional, nullable) — Only import objects under this prefix in the source bucket.
  - `sourceId` (`cloudflare-images-sourcingkit-abort-migration.response.200.result.sourceId`; string, optional, nullable) — The source this migration imports from.
    - format: `uuid`
  - `startedAt` (`cloudflare-images-sourcingkit-abort-migration.response.200.result.startedAt`; string, optional, nullable)
    - format: `date-time`
  - `status` (`cloudflare-images-sourcingkit-abort-migration.response.200.result.status`; string, optional) — Current status of the migration.
    - one of `"pending"`, `"processing"`, `"success"`, `"error"`, `"aborted"`
- `success` (`cloudflare-images-sourcingkit-abort-migration.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Abort migration response failure

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`cloudflare-images-sourcingkit-abort-migration.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`cloudflare-images-sourcingkit-abort-migration.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`cloudflare-images-sourcingkit-abort-migration.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`cloudflare-images-sourcingkit-abort-migration.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/images/import/methods/abort/index.md
