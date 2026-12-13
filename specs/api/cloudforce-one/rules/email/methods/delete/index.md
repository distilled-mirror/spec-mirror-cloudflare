---
title: "Delete an email rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an email rule

Path: API Reference › Cloudforce One › Rules › Email

`DELETE /accounts/{account_id}/cloudforce-one/rules/structured/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/structured/{id}`

Delete an existing structured email rule.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-delete-email-rule.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`cloudforce-one-delete-email-rule.path.id`; string, required) — The unique identifier for the rule.
  - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`

## Code samples

### cf CLI

```cf
cf cloudforce-one rules email delete <id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/structured/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Email rule deleted.

#### Example

```json
{
  "success": true
}
```

- `success` (`cloudforce-one-delete-email-rule.response.200.success`; boolean, required)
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

- `approval_id` (`cloudforce-one-delete-email-rule.response.202.approval_id`; number, required)
  - example: `1`
- `message` (`cloudforce-one-delete-email-rule.response.202.message`; string, required)
  - example: `"Rule creation pending approval"`

### 400

Validation error.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-delete-email-rule.response.400.error`; string, required)
  - example: `"Not found"`

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-delete-email-rule.response.401.error`; string, required)
  - example: `"Not found"`

### 404

Rule not found.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-delete-email-rule.response.404.error`; string, required)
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

- `approval_id` (`cloudforce-one-delete-email-rule.response.409.approval_id`; number, required)
  - example: `12345`
- `code` (`cloudforce-one-delete-email-rule.response.409.code`; string, required)
  - one of `"approval_pending"` · example: `"approval_pending"`
- `error` (`cloudforce-one-delete-email-rule.response.409.error`; string, required)
  - example: `"An approval is already pending for this rule."`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/email/methods/delete/index.md
