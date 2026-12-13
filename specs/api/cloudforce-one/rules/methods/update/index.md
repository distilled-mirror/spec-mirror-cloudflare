---
title: "Update a rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a rule

Path: API Reference › Cloudforce One › Rules

`PUT /accounts/{account_id}/cloudforce-one/rules/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/{id}`

Updates an existing rule.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-update-rule.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`cloudforce-one-update-rule.path.id`; string, required) — The unique identifier for the rule.
  - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`

## Request body

- `commit_message` (`cloudforce-one-update-rule.commit_message`; string, optional) — Human-readable justification for this change. Required for internal-account submissions; optional for customer accounts and automated sync.
  - maxLength: `1000` · example: `"Reduce false positives on legit CI workers."`
- `content` (`cloudforce-one-update-rule.content`; string, optional)
  - minLength: `1` · example: `"rule example { condition: true }"`
- `description` (`cloudforce-one-update-rule.description`; string, optional) — Human-readable description of the rule. Auto-extracted from YARA meta if present.
  - maxLength: `1000` · example: `"Detects malicious proxy workers"`
- `enabled` (`cloudforce-one-update-rule.enabled`; boolean, optional) — Whether this rule is active for dice consumers.
  - example: `true`
- `is_public` (`cloudforce-one-update-rule.is_public`; boolean, optional) — Whether this rule is visible to other internal accounts.
  - example: `false`
- `meta` (`cloudforce-one-update-rule.meta`; array of object, optional) — Adds YARA meta entries to the rule's meta block and stores them in rule_meta alongside content metadata. Use valid YARA identifiers for keys; exclude 'name', 'enabled', and 'description'. You may repeat keys.
  - `key` (`cloudforce-one-update-rule.meta.key`; string, required)
    - maxLength: `128` · minLength: `1` · pattern: `^[a-zA-Z_][a-zA-Z0-9_]*$`
  - `value` (`cloudforce-one-update-rule.meta.value`; any of, required)
    - any of the following: `string`, `number`, `boolean`
- `name` (`cloudforce-one-update-rule.name`; string, optional)
  - maxLength: `255` · minLength: `1` · example: `"block-malicious-workers"`
- `namespaces` (`cloudforce-one-update-rule.namespaces`; array of string, optional)
  - maxLength: `255` · minLength: `1` · example: `["yara/workers"]`
- `path` (`cloudforce-one-update-rule.path`; string, optional) — Path change goes through approval workflow.
  - minLength: `1` · example: `"yara/workers"`

## Example request

```json
{
  "commit_message": "Reduce false positives on legit CI workers.",
  "content": "rule example { condition: true }",
  "description": "Detects malicious proxy workers",
  "enabled": true,
  "is_public": false,
  "meta": [
    {
      "key": "string",
      "value": "string"
    }
  ],
  "name": "block-malicious-workers",
  "namespaces": [
    "yara/workers"
  ],
  "path": "yara/workers"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one rules update <id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"commit_message":"Reduce false positives on legit CI workers.","content":"rule example { condition: true }","description":"Detects malicious proxy workers","enabled":true,"is_public":false,"name":"block-malicious-workers","namespaces":["yara/workers"],"path":"yara/workers"}'
```

## Responses

### 200

Rule updated (non-email customer accounts, or silent warning-free customer email rules).

#### Example

```json
{
  "content": "rule example { condition: true }",
  "created_at": 1679529600000,
  "created_by": "user@example.com",
  "description": "Detects malicious proxy workers",
  "enabled": true,
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "is_public": false,
  "meta": [
    {
      "key": "string",
      "type": "string",
      "value": "string"
    }
  ],
  "name": "block-malicious-workers",
  "namespaces": [
    "yara/workers"
  ],
  "path": "yara/workers",
  "pending_approval_id": 0,
  "pending_change": {
    "approval_id": 12345,
    "requested_at": 1679529600000,
    "requested_by": "user@example.com",
    "type": "update"
  },
  "structured_source": "string",
  "updated_at": 1679529600000,
  "updated_by": "user@example.com"
}
```

- `created_at` (`cloudforce-one-update-rule.response.200.created_at`; number, required)
  - example: `1679529600000`
- `created_by` (`cloudforce-one-update-rule.response.200.created_by`; string, required)
  - example: `"user@example.com"`
- `description` (`cloudforce-one-update-rule.response.200.description`; string, required)
  - example: `"Detects malicious proxy workers"`
- `enabled` (`cloudforce-one-update-rule.response.200.enabled`; boolean, required) — Whether this rule is active for dice consumers.
  - example: `true`
- `id` (`cloudforce-one-update-rule.response.200.id`; string, required)
  - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
- `is_public` (`cloudforce-one-update-rule.response.200.is_public`; boolean, required) — Whether this rule is visible to other internal accounts.
  - example: `false`
- `name` (`cloudforce-one-update-rule.response.200.name`; string, required)
  - example: `"block-malicious-workers"`
- `namespaces` (`cloudforce-one-update-rule.response.200.namespaces`; array of string, required)
  - example: `["yara/workers"]`
- `path` (`cloudforce-one-update-rule.response.200.path`; string, required)
  - example: `"yara/workers"`
- `pending_approval_id` (`cloudforce-one-update-rule.response.200.pending_approval_id`; number, required, nullable) — ID of an open approval workflow targeting this rule, or null if none is pending.
- `pending_change` (`cloudforce-one-update-rule.response.200.pending_change`; object, required, nullable) — Proposed update or deletion awaiting approval. The other rule fields describe the currently applied version.
  - `approval_id` (`cloudforce-one-update-rule.response.200.pending_change.approval_id`; number, required)
    - example: `12345`
  - `requested_at` (`cloudforce-one-update-rule.response.200.pending_change.requested_at`; number, required)
    - example: `1679529600000`
  - `requested_by` (`cloudforce-one-update-rule.response.200.pending_change.requested_by`; string, required)
    - example: `"user@example.com"`
  - `type` (`cloudforce-one-update-rule.response.200.pending_change.type`; string, required)
    - one of `"update"`, `"delete"` · example: `"update"`
- `updated_at` (`cloudforce-one-update-rule.response.200.updated_at`; number, required)
  - example: `1679529600000`
- `updated_by` (`cloudforce-one-update-rule.response.200.updated_by`; string, required)
  - example: `"user@example.com"`
- `content` (`cloudforce-one-update-rule.response.200.content`; string, optional)
  - example: `"rule example { condition: true }"`
- `meta` (`cloudforce-one-update-rule.response.200.meta`; array of object, optional) — Structured meta entries for the rule (parsed from content plus any request-supplied meta). Returned in source order.
  - `key` (`cloudforce-one-update-rule.response.200.meta.key`; string, required)
  - `type` (`cloudforce-one-update-rule.response.200.meta.type`; string, required)
    - one of `"string"`, `"bool"`, `"int"`
  - `value` (`cloudforce-one-update-rule.response.200.meta.value`; any of, required)
    - any of the following: `string`, `boolean`, `number`
- `structured_source` (`cloudforce-one-update-rule.response.200.structured_source`; string, optional, nullable) — Original JSON payload for rules created via the structured rules API. Null for hand-written rules.

### 202

Update pending approval (internal accounts, blocking customer email rules, and customer email rules with compiler warnings).

#### Example

```json
{
  "approval_id": 1,
  "message": "Rule creation pending approval"
}
```

- `approval_id` (`cloudforce-one-update-rule.response.202.approval_id`; number, required)
  - example: `1`
- `message` (`cloudforce-one-update-rule.response.202.message`; string, required)
  - example: `"Rule creation pending approval"`

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-update-rule.response.401.error`; string, required)
  - example: `"Not found"`

### 404

Rule not found.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-update-rule.response.404.error`; string, required)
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

- `approval_id` (`cloudforce-one-update-rule.response.409.approval_id`; number, required)
  - example: `12345`
- `code` (`cloudforce-one-update-rule.response.409.code`; string, required)
  - one of `"approval_pending"` · example: `"approval_pending"`
- `error` (`cloudforce-one-update-rule.response.409.error`; string, required)
  - example: `"An approval is already pending for this rule."`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/methods/update/index.md
