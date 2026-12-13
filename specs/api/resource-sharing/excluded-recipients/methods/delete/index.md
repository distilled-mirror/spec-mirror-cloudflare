---
title: "Trigger an account un-exclusion from a share"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Trigger an account un-exclusion from a share

Path: API Reference › Resource Sharing › Excluded Recipients

`DELETE /accounts/{account_id}/shares/{share_id}/excluded-recipients/{excluded_recipient_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/shares/{share_id}/excluded-recipients/{excluded_recipient_id}`

Removes a single account from a share's excluded-recipient list. The account becomes eligible to receive the share again on the next reconciliation cycle.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`share-excluded-recipient-delete.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `share_id` (`share-excluded-recipient-delete.path.share_id`; string, required) — Share identifier tag.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`
- `excluded_recipient_id` (`share-excluded-recipient-delete.path.excluded_recipient_id`; string, required) — Share Excluded Recipient identifier tag.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"4ae96b85c43850f2c0a7b9101a0eeb18"`

## Code samples

### cf CLI

```cf
cf resource-sharing excluded-recipients delete <excluded-recipient-id> \
    --share-id <share-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares/$SHARE_ID/excluded-recipients/$EXCLUDED_RECIPIENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Share excluded recipient deleted.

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

- `errors` (`share-excluded-recipient-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`share-excluded-recipient-delete.response.200.errors.code`; integer, required)
  - `message` (`share-excluded-recipient-delete.response.200.errors.message`; string, required)
- `success` (`share-excluded-recipient-delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`share-excluded-recipient-delete.response.200.result`; object, optional)
  - `account_id` (`share-excluded-recipient-delete.response.200.result.account_id`; string, required) — Account identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `created` (`share-excluded-recipient-delete.response.200.result.created`; string, required) — When the object was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`share-excluded-recipient-delete.response.200.result.id`; string, required) — Share Excluded Recipient identifier tag.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"4ae96b85c43850f2c0a7b9101a0eeb18"`
  - `modified` (`share-excluded-recipient-delete.response.200.result.modified`; string, required) — When the object was last modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`

### 4XX

Delete share excluded recipient failure.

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

- `errors` (`share-excluded-recipient-delete.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-excluded-recipient-delete.response.4XX.result`; object, required, nullable)
- `success` (`share-excluded-recipient-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

Delete share excluded recipient failure.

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

- `errors` (`share-excluded-recipient-delete.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-excluded-recipient-delete.response.5XX.result`; object, required, nullable)
- `success` (`share-excluded-recipient-delete.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/resource-sharing/excluded-recipients/methods/delete/index.md
