---
title: "Delete a sourcing kit migration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a sourcing kit migration

Path: API Reference › Images › Import

`DELETE /accounts/{account_id}/images/v2/sourcingkit/migrations/{migration_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v2/sourcingkit/migrations/{migration_id}`

Delete a completed, failed, or aborted CF Images import.

Accepted token permissions (at least one required): `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-sourcingkit-delete-migration.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `migration_id` (`cloudflare-images-sourcingkit-delete-migration.path.migration_id`; string, required) — Sourcing kit resource identifier.
  - format: `uuid` · example: `"5ca167e6-4e40-4ced-a209-ca1b9dd6a265"`

## Code samples

### cf CLI

```cf
cf images import delete <migration-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v2/sourcingkit/migrations/$MIGRATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete sourcing kit migration response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`cloudflare-images-sourcingkit-delete-migration.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-delete-migration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-delete-migration.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-sourcingkit-delete-migration.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-sourcingkit-delete-migration.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-sourcingkit-delete-migration.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-sourcingkit-delete-migration.response.200.result`; object, required)
  - example: `{}`
- `success` (`cloudflare-images-sourcingkit-delete-migration.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Delete sourcing kit migration response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

Any of the following:

- `images_deleted_response`
  - `errors` (`images_deleted_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_deleted_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_deleted_response.errors.message`; string, required)
  - `messages` (`images_deleted_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_deleted_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_deleted_response.messages.message`; string, required)
  - `result` (`images_deleted_response.result`; object, required)
    - example: `{}`
  - `success` (`images_deleted_response.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/import/methods/delete/index.md
