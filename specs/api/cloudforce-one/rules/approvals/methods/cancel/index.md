---
title: "Cancel a pending approval"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Cancel a pending approval

Path: API Reference › Cloudforce One › Rules › Approvals

`POST /accounts/{account_id}/cloudforce-one/rules/approvals/{id}/cancel`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/approvals/{id}/cancel`

Cancel a pending rule approval. Only its original requester may cancel it.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-cancel-rule-approval.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`cloudforce-one-cancel-rule-approval.path.id`; string, required) — The unique identifier for the approval.
  - example: `"1"`

## Code samples

### cf CLI

```cf
cf cloudforce-one rules approvals cancel <id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/approvals/$ID/cancel \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Approval cancelled

#### Example

```json
{
  "success": true
}
```

- `success` (`cloudforce-one-cancel-rule-approval.response.200.success`; boolean, required)
  - example: `true`

### 403

Not authorized to cancel this approval

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-cancel-rule-approval.response.403.error`; string, required)
  - example: `"Not found"`

### 404

Approval not found

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-cancel-rule-approval.response.404.error`; string, required)
  - example: `"Not found"`

### 409

Approval is no longer pending

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-cancel-rule-approval.response.409.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/approvals/methods/cancel/index.md
