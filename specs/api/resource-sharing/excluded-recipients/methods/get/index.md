---
title: "Get share excluded recipient by ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get share excluded recipient by ID

Path: API Reference › Resource Sharing › Excluded Recipients

`GET /accounts/{account_id}/shares/{share_id}/excluded-recipients/{excluded_recipient_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/shares/{share_id}/excluded-recipients/{excluded_recipient_id}`

Gets a single excluded recipient of a share by its identifier tag.

Accepted token permissions (at least one required): `Resource Sharing Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`share-excluded-recipients-get-by-id.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `share_id` (`share-excluded-recipients-get-by-id.path.share_id`; string, required) — Share identifier tag.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`
- `excluded_recipient_id` (`share-excluded-recipients-get-by-id.path.excluded_recipient_id`; string, required) — Share Excluded Recipient identifier tag.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"4ae96b85c43850f2c0a7b9101a0eeb18"`

## Code samples

### cf CLI

```cf
cf resource-sharing excluded-recipients get <excluded-recipient-id> \
    --share-id <share-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares/$SHARE_ID/excluded-recipients/$EXCLUDED_RECIPIENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get share excluded recipient response.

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

- `errors` (`share-excluded-recipients-get-by-id.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`share-excluded-recipients-get-by-id.response.200.errors.code`; integer, required)
  - `message` (`share-excluded-recipients-get-by-id.response.200.errors.message`; string, required)
- `success` (`share-excluded-recipients-get-by-id.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`share-excluded-recipients-get-by-id.response.200.result`; object, optional)
  - `account_id` (`share-excluded-recipients-get-by-id.response.200.result.account_id`; string, required) — Account identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `created` (`share-excluded-recipients-get-by-id.response.200.result.created`; string, required) — When the object was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`share-excluded-recipients-get-by-id.response.200.result.id`; string, required) — Share Excluded Recipient identifier tag.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"4ae96b85c43850f2c0a7b9101a0eeb18"`
  - `modified` (`share-excluded-recipients-get-by-id.response.200.result.modified`; string, required) — When the object was last modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`

### 4XX

Get share excluded recipient response failure.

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

- `errors` (`share-excluded-recipients-get-by-id.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-excluded-recipients-get-by-id.response.4XX.result`; object, required, nullable)
- `success` (`share-excluded-recipients-get-by-id.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

Get share excluded recipient response failure.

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

- `errors` (`share-excluded-recipients-get-by-id.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-excluded-recipients-get-by-id.response.5XX.result`; object, required, nullable)
- `success` (`share-excluded-recipients-get-by-id.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/resource-sharing/excluded-recipients/methods/get/index.md
