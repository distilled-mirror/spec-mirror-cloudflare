---
title: "Revise and resubmit a rejected approval"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Revise and resubmit a rejected approval

Path: API Reference › Cloudforce One › Rules › Approvals

`POST /accounts/{account_id}/cloudforce-one/rules/approvals/{id}/resubmit`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/approvals/{id}/resubmit`

Create a new pending revision from a rejected rule approval. Only the original requester may resubmit the latest revision.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-resubmit-rule-approval.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`cloudforce-one-resubmit-rule-approval.path.id`; string, required) — The unique identifier for the approval.
  - example: `"1"`

## Request body

- `commit_message` (`cloudforce-one-resubmit-rule-approval.commit_message`; string, optional)
  - maxLength: `1000` · minLength: `1`
- `content` (`cloudforce-one-resubmit-rule-approval.content`; string, optional)
  - minLength: `1`
- `description` (`cloudforce-one-resubmit-rule-approval.description`; string, optional)
  - maxLength: `1000`
- `enabled` (`cloudforce-one-resubmit-rule-approval.enabled`; boolean, optional)
- `name` (`cloudforce-one-resubmit-rule-approval.name`; string, optional)
  - maxLength: `255` · minLength: `1`
- `namespaces` (`cloudforce-one-resubmit-rule-approval.namespaces`; array of string, optional)

## Example request

```json
{
  "commit_message": "string",
  "content": "string",
  "description": "string",
  "enabled": true,
  "name": "string",
  "namespaces": [
    "string"
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one rules approvals resubmit <id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/approvals/$ID/resubmit \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 202

New approval revision submitted.

#### Example

```json
{
  "approval_id": 0,
  "message": "string",
  "requires_approval": true,
  "revision_number": 0,
  "supersedes_approval_id": 0
}
```

- `approval_id` (`cloudforce-one-resubmit-rule-approval.response.202.approval_id`; number, required)
- `message` (`cloudforce-one-resubmit-rule-approval.response.202.message`; string, required)
- `requires_approval` (`cloudforce-one-resubmit-rule-approval.response.202.requires_approval`; boolean, required)
  - one of `true`
- `revision_number` (`cloudforce-one-resubmit-rule-approval.response.202.revision_number`; integer, required)
  - minimum: `0`
- `supersedes_approval_id` (`cloudforce-one-resubmit-rule-approval.response.202.supersedes_approval_id`; number, required)

### 400

Validation error.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-resubmit-rule-approval.response.400.error`; string, required)
  - example: `"Not found"`

### 403

Not authorized to resubmit this approval.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-resubmit-rule-approval.response.403.error`; string, required)
  - example: `"Not found"`

### 404

Approval or underlying rule not found.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-resubmit-rule-approval.response.404.error`; string, required)
  - example: `"Not found"`

### 409

Resubmission requires a rejected, unsuperseded approval.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-resubmit-rule-approval.response.409.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/approvals/methods/resubmit/index.md
