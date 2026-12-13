---
title: "Trigger excluded-account reconciliation on a share"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Trigger excluded-account reconciliation on a share

Path: API Reference › Resource Sharing › Excluded Recipients

`PUT /accounts/{account_id}/shares/{share_id}/excluded-recipients`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/shares/{share_id}/excluded-recipients`

Reconciles a share's excluded recipients to match the given list. Only valid for shares with `target_type=organization`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`share-excluded-recipients-update.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `share_id` (`share-excluded-recipients-update.path.share_id`; string, required) — Share identifier tag.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`

## Request body

_Required._

- `account_id` (`share-excluded-recipients-update.account_id`; string, required) — The account to exclude from the organization-targeted share.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Example request

```json
[
  {
    "account_id": "023e105f4ecef8ad9ca31a8372d0c353"
  }
]
```

## Code samples

### cf CLI

```cf
cf resource-sharing excluded-recipients replace <share-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares/$SHARE_ID/excluded-recipients \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"account_id":"023e105f4ecef8ad9ca31a8372d0c353"}]'
```

## Responses

### 204

Empty body.

### 4XX

Update share excluded recipients failure.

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

- `errors` (`share-excluded-recipients-update.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-excluded-recipients-update.response.4XX.result`; object, required, nullable)
- `success` (`share-excluded-recipients-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

Update share excluded recipients failure.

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

- `errors` (`share-excluded-recipients-update.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-excluded-recipients-update.response.5XX.result`; object, required, nullable)
- `success` (`share-excluded-recipients-update.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/resource-sharing/excluded-recipients/methods/replace/index.md
