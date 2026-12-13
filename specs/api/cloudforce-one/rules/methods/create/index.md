---
title: "Create a rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a rule

Path: API Reference › Cloudforce One › Rules

`POST /accounts/{account_id}/cloudforce-one/rules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules`

Create a new detection rule.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-create-rule.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `content` (`cloudforce-one-create-rule.content`; string, required)
  - minLength: `1` · example: `"rule example { condition: true }"`
- `name` (`cloudforce-one-create-rule.name`; string, required)
  - maxLength: `255` · minLength: `1` · example: `"block-malicious-workers"`
- `path` (`cloudforce-one-create-rule.path`; string, required)
  - minLength: `1` · example: `"yara/workers"`
- `actions` (`cloudforce-one-create-rule.actions`; array of object, optional)
  - `action_config` (`cloudforce-one-create-rule.actions.action_config`; map of any of, required) — Action-specific configuration parameters.
  - `action_type` (`cloudforce-one-create-rule.actions.action_type`; string, required)
    - one of `"alert_gchat"`, `"webhook"`, `"logging"`, `"email"`, `"pipeline"`, `"remediation"`, `"throttle"`, `"delete"` · example: `"alert_gchat"`
  - `enabled` (`cloudforce-one-create-rule.actions.enabled`; boolean, optional)
    - default: `true`
- `commit_message` (`cloudforce-one-create-rule.commit_message`; string, optional) — Human-readable justification for this change. Required for internal-account submissions; optional for customer accounts and automated sync.
  - maxLength: `1000` · example: `"Add worker rule to catch bpb-panel variants."`
- `description` (`cloudforce-one-create-rule.description`; string, optional) — Human-readable description of the rule. Auto-extracted from YARA meta if present.
  - maxLength: `1000` · example: `"Detects malicious proxy workers"`
- `enabled` (`cloudforce-one-create-rule.enabled`; boolean, optional) — Whether this rule is active for dice consumers.
  - default: `true` · example: `true`
- `is_public` (`cloudforce-one-create-rule.is_public`; boolean, optional) — Whether this rule is visible to other internal accounts.
  - default: `false` · example: `false`
- `meta` (`cloudforce-one-create-rule.meta`; array of object, optional) — Adds YARA meta entries to the rule's meta block and stores them in rule_meta alongside content metadata. Use valid YARA identifiers for keys; exclude 'name', 'enabled', and 'description'. You may repeat keys.
  - `key` (`cloudforce-one-create-rule.meta.key`; string, required)
    - maxLength: `128` · minLength: `1` · pattern: `^[a-zA-Z_][a-zA-Z0-9_]*$`
  - `value` (`cloudforce-one-create-rule.meta.value`; any of, required)
    - any of the following: `string`, `number`, `boolean`
- `namespaces` (`cloudforce-one-create-rule.namespaces`; array of string, optional) — Optional WfP deployment tags (customer rules only). Internal rules leave empty.
  - maxLength: `255` · minLength: `1` · default: `[]` · example: `[]`

## Example request

```json
{
  "actions": [
    {
      "action_config": {
        "property1": "string",
        "property2": "string"
      },
      "action_type": "alert_gchat",
      "enabled": true
    }
  ],
  "commit_message": "Add worker rule to catch bpb-panel variants.",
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
  "namespaces": [],
  "path": "yara/workers"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one rules create \
    --content <content> \
    --name <name> \
    --path <path>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"content":"rule example { condition: true }","name":"block-malicious-workers","path":"yara/workers"}'
```

## Responses

### 201

Rule created (non-email customer accounts, or silent warning-free customer email rules).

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

- `content` (`cloudforce-one-create-rule.response.201.content`; string, required)
  - example: `"rule example { condition: true }"`
- `created_at` (`cloudforce-one-create-rule.response.201.created_at`; number, required)
  - example: `1679529600000`
- `created_by` (`cloudforce-one-create-rule.response.201.created_by`; string, required)
  - example: `"user@example.com"`
- `description` (`cloudforce-one-create-rule.response.201.description`; string, required)
  - example: `"Detects malicious proxy workers"`
- `enabled` (`cloudforce-one-create-rule.response.201.enabled`; boolean, required) — Whether this rule is active for dice consumers.
  - example: `true`
- `id` (`cloudforce-one-create-rule.response.201.id`; string, required)
  - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
- `is_public` (`cloudforce-one-create-rule.response.201.is_public`; boolean, required) — Whether this rule is visible to other internal accounts.
  - example: `false`
- `name` (`cloudforce-one-create-rule.response.201.name`; string, required)
  - example: `"block-malicious-workers"`
- `namespaces` (`cloudforce-one-create-rule.response.201.namespaces`; array of string, required)
  - example: `["yara/workers"]`
- `path` (`cloudforce-one-create-rule.response.201.path`; string, required)
  - example: `"yara/workers"`
- `pending_approval_id` (`cloudforce-one-create-rule.response.201.pending_approval_id`; number, required, nullable) — ID of an open approval workflow targeting this rule, or null if none is pending.
- `pending_change` (`cloudforce-one-create-rule.response.201.pending_change`; object, required, nullable) — Proposed update or deletion awaiting approval. The other rule fields describe the currently applied version.
  - `approval_id` (`cloudforce-one-create-rule.response.201.pending_change.approval_id`; number, required)
    - example: `12345`
  - `requested_at` (`cloudforce-one-create-rule.response.201.pending_change.requested_at`; number, required)
    - example: `1679529600000`
  - `requested_by` (`cloudforce-one-create-rule.response.201.pending_change.requested_by`; string, required)
    - example: `"user@example.com"`
  - `type` (`cloudforce-one-create-rule.response.201.pending_change.type`; string, required)
    - one of `"update"`, `"delete"` · example: `"update"`
- `updated_at` (`cloudforce-one-create-rule.response.201.updated_at`; number, required)
  - example: `1679529600000`
- `updated_by` (`cloudforce-one-create-rule.response.201.updated_by`; string, required)
  - example: `"user@example.com"`
- `meta` (`cloudforce-one-create-rule.response.201.meta`; array of object, optional) — Structured meta entries for the rule (parsed from content plus any request-supplied meta). Returned in source order.
  - `key` (`cloudforce-one-create-rule.response.201.meta.key`; string, required)
  - `type` (`cloudforce-one-create-rule.response.201.meta.type`; string, required)
    - one of `"string"`, `"bool"`, `"int"`
  - `value` (`cloudforce-one-create-rule.response.201.meta.value`; any of, required)
    - any of the following: `string`, `boolean`, `number`
- `structured_source` (`cloudforce-one-create-rule.response.201.structured_source`; string, optional, nullable) — Original JSON payload for rules created via the structured rules API. Null for hand-written rules.

### 202

Rule pending approval (internal accounts, blocking customer email rules, and customer email rules with compiler warnings).

#### Example

```json
{
  "approval_id": 1,
  "message": "Rule creation pending approval"
}
```

- `approval_id` (`cloudforce-one-create-rule.response.202.approval_id`; number, required)
  - example: `1`
- `message` (`cloudforce-one-create-rule.response.202.message`; string, required)
  - example: `"Rule creation pending approval"`

### 400

Validation error.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-create-rule.response.400.error`; string, required)
  - example: `"Not found"`

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-create-rule.response.401.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/methods/create/index.md
