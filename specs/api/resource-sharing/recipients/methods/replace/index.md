---
title: "Trigger recipient reconciliation on a share"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Trigger recipient reconciliation on a share

Path: API Reference › Resource Sharing › Recipients

`PUT /accounts/{account_id}/shares/{share_id}/recipients`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/shares/{share_id}/recipients`

Replaces the full recipient list for an account-targeted share. The
server computes the diff between the current and desired recipients:
new accounts are added, accounts no longer in the list are marked for
disassociation, and unchanged accounts are left as-is.

Returns an error if the share targets an organization
(`target_type=organization`) and the list is non-empty; org-targeted
shares derive their recipients dynamically from org membership and
cannot be modified through this endpoint.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`share-recipients-update.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `share_id` (`share-recipients-update.path.share_id`; string, required) — Share identifier tag.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`

## Request body

_Required._

- `account_id` (`share-recipients-update.account_id`; string, optional, deprecated) — Deprecated alias for `recipient_account_id`. Use `recipient_account_id` instead. The body field collided with the URL path parameter of the same name, which prevented SDK generators from distinguishing the source account (in the URL) from the recipient account (in the body). Both names will continue to be accepted until 2027-05-26 (see `x-sunset`).
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `recipient_account_id` (`share-recipients-update.recipient_account_id`; string, optional) — The account that will receive the share.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Example request

```json
[
  {
    "account_id": "023e105f4ecef8ad9ca31a8372d0c353",
    "recipient_account_id": "023e105f4ecef8ad9ca31a8372d0c353"
  }
]
```

## Code samples

### cf CLI

```cf
cf resource-sharing recipients replace <share-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares/$SHARE_ID/recipients \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{}]'
```

## Responses

### 204

Empty body.

### 4XX

Update share recipients failure.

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

- `errors` (`share-recipients-update.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-recipients-update.response.4XX.result`; object, required, nullable)
- `success` (`share-recipients-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

Update share recipients failure.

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

- `errors` (`share-recipients-update.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-recipients-update.response.5XX.result`; object, required, nullable)
- `success` (`share-recipients-update.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/resource-sharing/recipients/methods/replace/index.md
