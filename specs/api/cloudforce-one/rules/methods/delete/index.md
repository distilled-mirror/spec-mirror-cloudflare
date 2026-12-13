---
title: "Delete a rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a rule

Path: API Reference › Cloudforce One › Rules

`DELETE /accounts/{account_id}/cloudforce-one/rules/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/{id}`

Delete an existing rule.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-delete-rule.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`cloudforce-one-delete-rule.path.id`; string, required) — The unique identifier for the rule.
  - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`

## Request body

- `commit_message` (`cloudforce-one-delete-rule.commit_message`; string, optional) — Human-readable justification for the deletion. Required for internal-account submissions; optional for customer accounts and automated sync.
  - maxLength: `1000` · example: `"Rule superseded by yara/workers/tighter-panel.yar."`

## Example request

```json
{
  "commit_message": "Rule superseded by yara/workers/tighter-panel.yar."
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one rules delete <id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"commit_message":"Rule superseded by yara/workers/tighter-panel.yar."}'
```

## Responses

### 200

Rule deleted (non-email customer accounts).

#### Example

```json
{
  "success": true
}
```

- `success` (`cloudforce-one-delete-rule.response.200.success`; boolean, required)
  - example: `true`

### 202

Deletion pending approval (internal accounts and customer email rules).

#### Example

```json
{
  "approval_id": 1,
  "message": "Rule creation pending approval"
}
```

- `approval_id` (`cloudforce-one-delete-rule.response.202.approval_id`; number, required)
  - example: `1`
- `message` (`cloudforce-one-delete-rule.response.202.message`; string, required)
  - example: `"Rule creation pending approval"`

### 400

Validation error (e.g. commit_message exceeds max length).

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-delete-rule.response.400.error`; string, required)
  - example: `"Not found"`

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-delete-rule.response.401.error`; string, required)
  - example: `"Not found"`

### 404

Rule not found.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-delete-rule.response.404.error`; string, required)
  - example: `"Not found"`

### 409

Another approval is already pending for this rule.

#### Example

```json
{
  "approval_id": 12345,
  "code": "approval_pending",
  "error": "An approval is already pending for this rule."
}
```

- `approval_id` (`cloudforce-one-delete-rule.response.409.approval_id`; number, required)
  - example: `12345`
- `code` (`cloudforce-one-delete-rule.response.409.code`; string, required)
  - one of `"approval_pending"` · example: `"approval_pending"`
- `error` (`cloudforce-one-delete-rule.response.409.error`; string, required)
  - example: `"An approval is already pending for this rule."`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/methods/delete/index.md
