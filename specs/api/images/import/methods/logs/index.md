---
title: "List migration logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List migration logs

Path: API Reference › Images › Import

`GET /accounts/{account_id}/images/v2/sourcingkit/migrations/{migration_id}/logs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v2/sourcingkit/migrations/{migration_id}/logs`

List log entries for a CF Images import.

Accepted token permissions (at least one required): `Images Metadata Read`, `Images Read`, `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-sourcingkit-list-migration-logs.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `migration_id` (`cloudflare-images-sourcingkit-list-migration-logs.path.migration_id`; string, required) — Sourcing kit resource identifier.
  - format: `uuid` · example: `"5ca167e6-4e40-4ced-a209-ca1b9dd6a265"`

## Query parameters

- `offset` (`cloudflare-images-sourcingkit-list-migration-logs.query.offset`; integer, optional) — Number of items to skip before returning results.
  - minimum: `0` · default: `0`
- `limit` (`cloudflare-images-sourcingkit-list-migration-logs.query.limit`; integer, optional) — Maximum number of items to return.
  - maximum: `100` · minimum: `1` · default: `25`

## Code samples

### cf CLI

```cf
cf images import logs <migration-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v2/sourcingkit/migrations/$MIGRATION_ID/logs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List migration logs response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "logs": [
      {
        "createdAt": "2019-08-24T14:15:22Z",
        "logType": "default",
        "msg": "string"
      }
    ]
  },
  "success": true
}
```

- `errors` (`cloudflare-images-sourcingkit-list-migration-logs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-list-migration-logs.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-list-migration-logs.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-sourcingkit-list-migration-logs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-list-migration-logs.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-list-migration-logs.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-sourcingkit-list-migration-logs.response.200.result`; object, required)
  - `logs` (`cloudflare-images-sourcingkit-list-migration-logs.response.200.result.logs`; array of object, optional)
    - `createdAt` (`cloudflare-images-sourcingkit-list-migration-logs.response.200.result.logs.createdAt`; string, optional, nullable)
      - format: `date-time`
    - `logType` (`cloudflare-images-sourcingkit-list-migration-logs.response.200.result.logs.logType`; string, optional) — The type of log entry.
      - one of `"default"`, `"importSkippedUnsupportedContentType"`, `"importSkippedExcludedContentType"`, `"importSkippedInvalidMedia"`, `"importErrorRetryExhaustion"`, `"importSkippedOversized"`, `"migrationErrorFailedContinuation"`, `"migrationStart"`, `"migrationAbort"`, `"migrationError"`, `"migrationComplete"`, `"importSkippedStorageClass"`
    - `msg` (`cloudflare-images-sourcingkit-list-migration-logs.response.200.result.logs.msg`; string, optional, nullable) — Log message detail.
- `success` (`cloudflare-images-sourcingkit-list-migration-logs.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

List migration logs response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "logs": [
      {
        "createdAt": "2019-08-24T14:15:22Z",
        "logType": "default",
        "msg": "string"
      }
    ]
  },
  "success": true
}
```

Any of the following:

- `images_sourcingkit_migration_log_list_response`
  - `errors` (`images_sourcingkit_migration_log_list_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_migration_log_list_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_migration_log_list_response.errors.message`; string, required)
  - `messages` (`images_sourcingkit_migration_log_list_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_sourcingkit_migration_log_list_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_sourcingkit_migration_log_list_response.messages.message`; string, required)
  - `result` (`images_sourcingkit_migration_log_list_response.result`; object, required)
    - `logs` (`images_sourcingkit_migration_log_list_response.result.logs`; array of object, optional)
      - `createdAt` (`images_sourcingkit_migration_log_list_response.result.logs.createdAt`; string, optional, nullable)
        - format: `date-time`
      - `logType` (`images_sourcingkit_migration_log_list_response.result.logs.logType`; string, optional) — The type of log entry.
        - one of `"default"`, `"importSkippedUnsupportedContentType"`, `"importSkippedExcludedContentType"`, `"importSkippedInvalidMedia"`, `"importErrorRetryExhaustion"`, `"importSkippedOversized"`, `"migrationErrorFailedContinuation"`, `"migrationStart"`, `"migrationAbort"`, `"migrationError"`, `"migrationComplete"`, `"importSkippedStorageClass"`
      - `msg` (`images_sourcingkit_migration_log_list_response.result.logs.msg`; string, optional, nullable) — Log message detail.
  - `success` (`images_sourcingkit_migration_log_list_response.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/import/methods/logs/index.md
