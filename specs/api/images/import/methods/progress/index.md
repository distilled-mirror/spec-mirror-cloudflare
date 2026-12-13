---
title: "Get migration progress"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get migration progress

Path: API Reference › Images › Import

`GET /accounts/{account_id}/images/v2/sourcingkit/migrations/{migration_id}/lifecycle`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v2/sourcingkit/migrations/{migration_id}/lifecycle`

Get progress and object counts for a CF Images import.

Accepted token permissions (at least one required): `Images Metadata Read`, `Images Read`, `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-sourcingkit-get-migration-progress.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `migration_id` (`cloudflare-images-sourcingkit-get-migration-progress.path.migration_id`; string, required) — Sourcing kit resource identifier.
  - format: `uuid` · example: `"5ca167e6-4e40-4ced-a209-ca1b9dd6a265"`

## Code samples

### cf CLI

```cf
cf images import progress <migration-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v2/sourcingkit/migrations/$MIGRATION_ID/lifecycle \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Migration progress response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "endedAt": "2019-08-24T14:15:22Z",
    "importErrorsCount": 0,
    "importSuccessCount": 0,
    "isAccurate": true,
    "scannedCount": 0,
    "skippedConflictCount": 0,
    "skippedExcludedContentTypeCount": 0,
    "skippedInvalidMediaCount": 0,
    "skippedInvalidNameCount": 0,
    "skippedOversizeCount": 0,
    "skippedStorageClassCount": 0,
    "skippedUnsupportedContentTypeCount": 0,
    "startedAt": "2019-08-24T14:15:22Z",
    "status": "pending"
  },
  "success": true
}
```

- `errors` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result`; object, required)
  - `endedAt` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result.endedAt`; string, optional, nullable)
    - format: `date-time`
  - `importErrorsCount` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result.importErrorsCount`; integer, optional) — Objects that failed to import.
  - `importSuccessCount` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result.importSuccessCount`; integer, optional) — Objects successfully imported.
  - `isAccurate` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result.isAccurate`; boolean, optional) — Whether the counts are accurate or estimated.
  - `scannedCount` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result.scannedCount`; integer, optional) — Total number of objects scanned in the source.
  - `skippedConflictCount` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result.skippedConflictCount`; integer, optional) — Objects skipped due to existing images at destination.
  - `skippedExcludedContentTypeCount` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result.skippedExcludedContentTypeCount`; integer, optional) — Objects skipped because their content type was excluded.
  - `skippedInvalidMediaCount` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result.skippedInvalidMediaCount`; integer, optional) — Objects skipped because the media could not be decoded.
  - `skippedInvalidNameCount` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result.skippedInvalidNameCount`; integer, optional) — Objects skipped because their name is not valid.
  - `skippedOversizeCount` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result.skippedOversizeCount`; integer, optional) — Objects skipped because they exceed the size limit.
  - `skippedStorageClassCount` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result.skippedStorageClassCount`; integer, optional) — Objects skipped due to unsupported storage class.
  - `skippedUnsupportedContentTypeCount` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result.skippedUnsupportedContentTypeCount`; integer, optional) — Objects skipped because their content type is not supported.
  - `startedAt` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result.startedAt`; string, optional, nullable)
    - format: `date-time`
  - `status` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.result.status`; string, optional) — Current status of the migration.
    - one of `"pending"`, `"processing"`, `"success"`, `"error"`, `"aborted"`
- `success` (`cloudflare-images-sourcingkit-get-migration-progress.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Migration progress response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "endedAt": "2019-08-24T14:15:22Z",
    "importErrorsCount": 0,
    "importSuccessCount": 0,
    "isAccurate": true,
    "scannedCount": 0,
    "skippedConflictCount": 0,
    "skippedExcludedContentTypeCount": 0,
    "skippedInvalidMediaCount": 0,
    "skippedInvalidNameCount": 0,
    "skippedOversizeCount": 0,
    "skippedStorageClassCount": 0,
    "skippedUnsupportedContentTypeCount": 0,
    "startedAt": "2019-08-24T14:15:22Z",
    "status": "pending"
  },
  "success": true
}
```

Any of the following:

- `images_sourcingkit_migration_progress_response`
  - `errors` (`images_sourcingkit_migration_progress_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_migration_progress_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_migration_progress_response.errors.message`; string, required)
  - `messages` (`images_sourcingkit_migration_progress_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_migration_progress_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_migration_progress_response.messages.message`; string, required)
  - `result` (`images_sourcingkit_migration_progress_response.result`; object, required)
    - `endedAt` (`images_sourcingkit_migration_progress_response.result.endedAt`; string, optional, nullable)
      - format: `date-time`
    - `importErrorsCount` (`images_sourcingkit_migration_progress_response.result.importErrorsCount`; integer, optional) — Objects that failed to import.
    - `importSuccessCount` (`images_sourcingkit_migration_progress_response.result.importSuccessCount`; integer, optional) — Objects successfully imported.
    - `isAccurate` (`images_sourcingkit_migration_progress_response.result.isAccurate`; boolean, optional) — Whether the counts are accurate or estimated.
    - `scannedCount` (`images_sourcingkit_migration_progress_response.result.scannedCount`; integer, optional) — Total number of objects scanned in the source.
    - `skippedConflictCount` (`images_sourcingkit_migration_progress_response.result.skippedConflictCount`; integer, optional) — Objects skipped due to existing images at destination.
    - `skippedExcludedContentTypeCount` (`images_sourcingkit_migration_progress_response.result.skippedExcludedContentTypeCount`; integer, optional) — Objects skipped because their content type was excluded.
    - `skippedInvalidMediaCount` (`images_sourcingkit_migration_progress_response.result.skippedInvalidMediaCount`; integer, optional) — Objects skipped because the media could not be decoded.
    - `skippedInvalidNameCount` (`images_sourcingkit_migration_progress_response.result.skippedInvalidNameCount`; integer, optional) — Objects skipped because their name is not valid.
    - `skippedOversizeCount` (`images_sourcingkit_migration_progress_response.result.skippedOversizeCount`; integer, optional) — Objects skipped because they exceed the size limit.
    - `skippedStorageClassCount` (`images_sourcingkit_migration_progress_response.result.skippedStorageClassCount`; integer, optional) — Objects skipped due to unsupported storage class.
    - `skippedUnsupportedContentTypeCount` (`images_sourcingkit_migration_progress_response.result.skippedUnsupportedContentTypeCount`; integer, optional) — Objects skipped because their content type is not supported.
    - `startedAt` (`images_sourcingkit_migration_progress_response.result.startedAt`; string, optional, nullable)
      - format: `date-time`
    - `status` (`images_sourcingkit_migration_progress_response.result.status`; string, optional) — Current status of the migration.
      - one of `"pending"`, `"processing"`, `"success"`, `"error"`, `"aborted"`
  - `success` (`images_sourcingkit_migration_progress_response.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/import/methods/progress/index.md
