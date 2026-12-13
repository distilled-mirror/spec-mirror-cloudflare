---
title: "Trigger an account exclusion from a share"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Trigger an account exclusion from a share

Path: API Reference › Resource Sharing › Excluded Recipients

`POST /accounts/{account_id}/shares/{share_id}/excluded-recipients`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/shares/{share_id}/excluded-recipients`

Excludes a single account from an organization-targeted share. The share continues to target the entire organization, but the excluded account is skipped during reconciliation.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`share-excluded-recipient-create.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `share_id` (`share-excluded-recipient-create.path.share_id`; string, required) — Share identifier tag.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`

## Request body

_Required._

- `account_id` (`share-excluded-recipient-create.account_id`; string, required) — The account to exclude from the organization-targeted share.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Example request

```json
{
  "account_id": "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Code samples

### cf CLI

```cf
cf resource-sharing excluded-recipients create <share-id> \
    --excluded-account-id <excluded-account-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares/$SHARE_ID/excluded-recipients \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"account_id":"023e105f4ecef8ad9ca31a8372d0c353"}'
```

## Responses

### 201

Share excluded recipient created.

#### Example

```json
{
  "errors": [],
  "success": true,
  "result": {
    "account_id": "023e105f4ecef8ad9ca31a8372d0c353",
    "created": "2023-09-21T18:56:32.624632Z",
    "id": "4ae96b85c43850f2c0a7b9101a0eeb18",
    "modified": "2023-09-21T18:56:32.624632Z"
  }
}
```

- `errors` (`share-excluded-recipient-create.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`share-excluded-recipient-create.response.201.errors.code`; integer, required)
  - `message` (`share-excluded-recipient-create.response.201.errors.message`; string, required)
- `success` (`share-excluded-recipient-create.response.201.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`share-excluded-recipient-create.response.201.result`; object, optional)
  - `account_id` (`share-excluded-recipient-create.response.201.result.account_id`; string, required) — Account identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `created` (`share-excluded-recipient-create.response.201.result.created`; string, required) — When the object was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`share-excluded-recipient-create.response.201.result.id`; string, required) — Share Excluded Recipient identifier tag.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"4ae96b85c43850f2c0a7b9101a0eeb18"`
  - `modified` (`share-excluded-recipient-create.response.201.result.modified`; string, required) — When the object was last modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`

### 4XX

Create share excluded recipient failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`share-excluded-recipient-create.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-excluded-recipient-create.response.4XX.result`; object, required, nullable)
- `success` (`share-excluded-recipient-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

Create share excluded recipient failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`share-excluded-recipient-create.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-excluded-recipient-create.response.5XX.result`; object, required, nullable)
- `success` (`share-excluded-recipient-create.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/resource-sharing/excluded-recipients/methods/create/index.md
