---
title: "Get rule approval details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get rule approval details

Path: API Reference › Cloudforce One › Rules › Approvals

`GET /accounts/{account_id}/cloudforce-one/rules/approvals/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/approvals/{id}`

Get a single rule approval with current rule data.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-get-rule-approval.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`cloudforce-one-get-rule-approval.path.id`; string, required) — The unique identifier for the approval.
  - example: `"1"`

## Code samples

### cf CLI

```cf
cf cloudforce-one rules approvals get <id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/approvals/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Approval details.

#### Example

```json
{
  "approval": {
    "audit_log_id": 1,
    "base_rule": {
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
    },
    "can_review": true,
    "cancelled_at": 1679529600000,
    "cancelled_by": "requester@example.com",
    "change_description": "Updated rule content",
    "change_type": "create",
    "commit_message": "Tighten regex to reduce false positives on legit CI workers.",
    "compiler_warnings": [
      {
        "code": "string",
        "column": 0,
        "footers": [],
        "labels": [],
        "line": 0,
        "text": "string",
        "title": "string"
      }
    ],
    "current_rule": {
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
    },
    "id": 12345,
    "proposed_changes": {
      "content": "string",
      "created_at": 0,
      "created_by": "string",
      "description": "string",
      "enabled": true,
      "id": "string",
      "is_public": true,
      "name": "string",
      "namespaces": [
        "string"
      ],
      "path": "string",
      "structured_source": "string",
      "sync_message": "string",
      "sync_source": "string",
      "type": "create"
    },
    "rejection_reason": "Narrow the hostname match to avoid false positives.",
    "requested_at": 1679529600000,
    "requested_by": "user@example.com",
    "reviewed_at": 1679529600000,
    "reviewer_scope": "email",
    "revision_number": 2,
    "rule_id": "550e8400-e29b-41d4-a716-446655440000",
    "rule_name": "suspicious_email.yar",
    "status": "pending",
    "superseded_by_approval_id": 12346,
    "supersedes_approval_id": 12344
  }
}
```

- `approval` (`cloudforce-one-get-rule-approval.response.200.approval`; object, required)
  - `audit_log_id` (`cloudforce-one-get-rule-approval.response.200.approval.audit_log_id`; number, required)
    - example: `1`
  - `can_review` (`cloudforce-one-get-rule-approval.response.200.approval.can_review`; boolean, required) — Whether the authenticated user may approve or reject this pending change.
    - example: `true`
  - `cancelled_at` (`cloudforce-one-get-rule-approval.response.200.approval.cancelled_at`; number, required, nullable) — Time at which the requester cancelled the approval.
    - example: `1679529600000`
  - `cancelled_by` (`cloudforce-one-get-rule-approval.response.200.approval.cancelled_by`; string, required, nullable) — Requester who cancelled the pending approval.
    - example: `"requester@example.com"`
  - `change_description` (`cloudforce-one-get-rule-approval.response.200.approval.change_description`; string, required)
    - example: `"Updated rule content"`
  - `change_type` (`cloudforce-one-get-rule-approval.response.200.approval.change_type`; string, required)
    - one of `"create"`, `"update"`, `"delete"`, `"unresolved"` · example: `"create"`
  - `commit_message` (`cloudforce-one-get-rule-approval.response.200.approval.commit_message`; string, required, nullable) — The requester supplies this human-readable justification with the change. Internal-account mutations require it; customer accounts and sync-originated changes may omit it.
    - example: `"Tighten regex to reduce false positives on legit CI workers."`
  - `current_rule` (`cloudforce-one-get-rule-approval.response.200.approval.current_rule`; any of, required, nullable)
    - any of the following:
      - `cloudforce-one_RulePreview`
        - `created_at` (`cloudforce-one_RulePreview.created_at`; number, required)
          - example: `1679529600000`
        - `created_by` (`cloudforce-one_RulePreview.created_by`; string, required)
          - example: `"user@example.com"`
        - `description` (`cloudforce-one_RulePreview.description`; string, required)
          - example: `"Detects malicious proxy workers"`
        - `enabled` (`cloudforce-one_RulePreview.enabled`; boolean, required) — Whether this rule is active for dice consumers.
          - example: `true`
        - `id` (`cloudforce-one_RulePreview.id`; string, required)
          - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
        - `is_public` (`cloudforce-one_RulePreview.is_public`; boolean, required) — Whether this rule is visible to other internal accounts.
          - example: `false`
        - `name` (`cloudforce-one_RulePreview.name`; string, required)
          - example: `"block-malicious-workers"`
        - `namespaces` (`cloudforce-one_RulePreview.namespaces`; array of string, required)
          - example: `["yara/workers"]`
        - `path` (`cloudforce-one_RulePreview.path`; string, required)
          - example: `"yara/workers"`
        - `pending_approval_id` (`cloudforce-one_RulePreview.pending_approval_id`; number, required, nullable) — ID of an open approval workflow targeting this rule, or null if none is pending.
        - `pending_change` (`cloudforce-one_RulePreview.pending_change`; object, required, nullable) — Proposed update or deletion awaiting approval. The other rule fields describe the currently applied version.
          - `approval_id` (`cloudforce-one_RulePreview.pending_change.approval_id`; number, required)
            - example: `12345`
          - `requested_at` (`cloudforce-one_RulePreview.pending_change.requested_at`; number, required)
            - example: `1679529600000`
          - `requested_by` (`cloudforce-one_RulePreview.pending_change.requested_by`; string, required)
            - example: `"user@example.com"`
          - `type` (`cloudforce-one_RulePreview.pending_change.type`; string, required)
            - one of `"update"`, `"delete"` · example: `"update"`
        - `updated_at` (`cloudforce-one_RulePreview.updated_at`; number, required)
          - example: `1679529600000`
        - `updated_by` (`cloudforce-one_RulePreview.updated_by`; string, required)
          - example: `"user@example.com"`
        - `content` (`cloudforce-one_RulePreview.content`; string, optional)
          - example: `"rule example { condition: true }"`
        - `meta` (`cloudforce-one_RulePreview.meta`; array of object, optional) — Structured meta entries for the rule (parsed from content plus any request-supplied meta). Returned in source order.
          - `key` (`cloudforce-one_RulePreview.meta.key`; string, required)
          - `type` (`cloudforce-one_RulePreview.meta.type`; string, required)
            - one of `"string"`, `"bool"`, `"int"`
          - `value` (`cloudforce-one_RulePreview.meta.value`; any of, required)
            - any of the following: `string`, `boolean`, `number`
        - `structured_source` (`cloudforce-one_RulePreview.structured_source`; string, optional, nullable) — Original JSON payload for rules created via the structured rules API. Null for hand-written rules.
  - `id` (`cloudforce-one-get-rule-approval.response.200.approval.id`; number, required)
    - example: `12345`
  - `proposed_changes` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes`; cloudforce-one\_ApprovalProposedChanges, required, nullable) — Contains structured proposed rule changes, or null for unresolved persisted data.
    - every option has:
      - `sync_message` (`<option>.sync_message`; string, optional)
      - `sync_source` (`<option>.sync_source`; string, optional)
    - one of the following, each adding:
      - `object` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.1`)
        - `created_at` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.1.created_at`; number, required)
        - `created_by` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.1.created_by`; string, required)
        - `description` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.1.description`; string, required)
        - `enabled` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.1.enabled`; boolean, required)
        - `id` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.1.id`; string, required)
        - `is_public` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.1.is_public`; boolean, required)
        - `name` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.1.name`; string, required)
        - `namespaces` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.1.namespaces`; array of string, required)
        - `path` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.1.path`; string, required)
          - minLength: `1`
        - `type` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.1.type`; string, required)
          - one of `"create"`
        - `content` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.1.content`; string, optional)
        - `structured_source` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.1.structured_source`; string, optional, nullable)
      - `object` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.2`)
        - `type` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.2.type`; string, required)
          - one of `"update"`
        - `content` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.2.content`; string, optional)
        - `description` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.2.description`; string, optional)
        - `enabled` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.2.enabled`; boolean, optional)
        - `is_public` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.2.is_public`; boolean, optional)
        - `name` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.2.name`; string, optional)
        - `namespaces` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.2.namespaces`; array of string, optional)
        - `path` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.2.path`; string, optional)
          - minLength: `1`
        - `structured_source` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.2.structured_source`; string, optional, nullable)
      - `object` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.3`)
        - `id` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.3.id`; string, required)
        - `name` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.3.name`; string, required)
        - `type` (`cloudforce-one-get-rule-approval.response.200.approval.proposed_changes.3.type`; string, required)
          - one of `"delete"`
  - `rejection_reason` (`cloudforce-one-get-rule-approval.response.200.approval.rejection_reason`; string, required, nullable) — The reviewer may supply a reason when rejecting the change.
    - example: `"Narrow the hostname match to avoid false positives."`
  - `requested_at` (`cloudforce-one-get-rule-approval.response.200.approval.requested_at`; number, required)
    - example: `1679529600000`
  - `requested_by` (`cloudforce-one-get-rule-approval.response.200.approval.requested_by`; string, required)
    - example: `"user@example.com"`
  - `reviewed_at` (`cloudforce-one-get-rule-approval.response.200.approval.reviewed_at`; number, required, nullable)
    - example: `1679529600000`
  - `reviewer_scope` (`cloudforce-one-get-rule-approval.response.200.approval.reviewer_scope`; string, required) — Review policy: general Nomos approvers for default; general approvers or Phishguard for email.
    - one of `"default"`, `"email"`, `"unresolved"` · example: `"email"`
  - `revision_number` (`cloudforce-one-get-rule-approval.response.200.approval.revision_number`; integer, required) — Revision number within this approval request chain.
    - minimum: `0` · example: `2`
  - `rule_id` (`cloudforce-one-get-rule-approval.response.200.approval.rule_id`; string, required)
    - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
  - `rule_name` (`cloudforce-one-get-rule-approval.response.200.approval.rule_name`; string, required)
    - example: `"suspicious_email.yar"`
  - `status` (`cloudforce-one-get-rule-approval.response.200.approval.status`; string, required)
    - one of `"pending"`, `"approved"`, `"rejected"`, `"cancelled"` · example: `"pending"`
  - `superseded_by_approval_id` (`cloudforce-one-get-rule-approval.response.200.approval.superseded_by_approval_id`; number, required, nullable) — Newer approval revision that replaced this approval.
    - example: `12346`
  - `supersedes_approval_id` (`cloudforce-one-get-rule-approval.response.200.approval.supersedes_approval_id`; number, required, nullable) — This approval replaces the referenced approval revision.
    - example: `12344`
  - `base_rule` (`cloudforce-one-get-rule-approval.response.200.approval.base_rule`; any of, optional, nullable) — Rule state captured when the approval was requested. Null for creates, when no prior state was recorded, or when the stored snapshot cannot be parsed.
    - any of the following:
      - `cloudforce-one_RulePreview`
        - `created_at` (`cloudforce-one_RulePreview.created_at`; number, required)
          - example: `1679529600000`
        - `created_by` (`cloudforce-one_RulePreview.created_by`; string, required)
          - example: `"user@example.com"`
        - `description` (`cloudforce-one_RulePreview.description`; string, required)
          - example: `"Detects malicious proxy workers"`
        - `enabled` (`cloudforce-one_RulePreview.enabled`; boolean, required) — Whether this rule is active for dice consumers.
          - example: `true`
        - `id` (`cloudforce-one_RulePreview.id`; string, required)
          - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
        - `is_public` (`cloudforce-one_RulePreview.is_public`; boolean, required) — Whether this rule is visible to other internal accounts.
          - example: `false`
        - `name` (`cloudforce-one_RulePreview.name`; string, required)
          - example: `"block-malicious-workers"`
        - `namespaces` (`cloudforce-one_RulePreview.namespaces`; array of string, required)
          - example: `["yara/workers"]`
        - `path` (`cloudforce-one_RulePreview.path`; string, required)
          - example: `"yara/workers"`
        - `pending_approval_id` (`cloudforce-one_RulePreview.pending_approval_id`; number, required, nullable) — ID of an open approval workflow targeting this rule, or null if none is pending.
        - `pending_change` (`cloudforce-one_RulePreview.pending_change`; object, required, nullable) — Proposed update or deletion awaiting approval. The other rule fields describe the currently applied version.
          - `approval_id` (`cloudforce-one_RulePreview.pending_change.approval_id`; number, required)
            - example: `12345`
          - `requested_at` (`cloudforce-one_RulePreview.pending_change.requested_at`; number, required)
            - example: `1679529600000`
          - `requested_by` (`cloudforce-one_RulePreview.pending_change.requested_by`; string, required)
            - example: `"user@example.com"`
          - `type` (`cloudforce-one_RulePreview.pending_change.type`; string, required)
            - one of `"update"`, `"delete"` · example: `"update"`
        - `updated_at` (`cloudforce-one_RulePreview.updated_at`; number, required)
          - example: `1679529600000`
        - `updated_by` (`cloudforce-one_RulePreview.updated_by`; string, required)
          - example: `"user@example.com"`
        - `content` (`cloudforce-one_RulePreview.content`; string, optional)
          - example: `"rule example { condition: true }"`
        - `meta` (`cloudforce-one_RulePreview.meta`; array of object, optional) — Structured meta entries for the rule (parsed from content plus any request-supplied meta). Returned in source order.
          - `key` (`cloudforce-one_RulePreview.meta.key`; string, required)
          - `type` (`cloudforce-one_RulePreview.meta.type`; string, required)
            - one of `"string"`, `"bool"`, `"int"`
          - `value` (`cloudforce-one_RulePreview.meta.value`; any of, required)
            - any of the following: `string`, `boolean`, `number`
        - `structured_source` (`cloudforce-one_RulePreview.structured_source`; string, optional, nullable) — Original JSON payload for rules created via the structured rules API. Null for hand-written rules.
  - `compiler_warnings` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings`; array of object, optional)
    - `code` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.code`; string, required)
    - `text` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.text`; string, required)
    - `title` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.title`; string, required)
    - `column` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.column`; integer, optional)
    - `footers` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.footers`; array of object, optional)
      - default: `[]`
      - `level` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.footers.level`; string, required)
      - `text` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.footers.text`; string, required)
    - `labels` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.labels`; array of object, optional)
      - default: `[]`
      - `code_origin` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.labels.code_origin`; string, required, nullable)
      - `column` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.labels.column`; integer, required)
      - `level` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.labels.level`; string, required)
      - `line` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.labels.line`; integer, required)
      - `span` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.labels.span`; object, required)
        - `end` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.labels.span.end`; integer, required)
        - `start` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.labels.span.start`; integer, required)
      - `text` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.labels.text`; string, required)
    - `line` (`cloudforce-one-get-rule-approval.response.200.approval.compiler_warnings.line`; integer, optional)

### 400

Invalid approval detail request.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-get-rule-approval.response.400.error`; string, required)
  - example: `"Not found"`

### 403

Cross-account approval access is restricted.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-get-rule-approval.response.403.error`; string, required)
  - example: `"Not found"`

### 404

Approval not found.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-get-rule-approval.response.404.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/approvals/methods/get/index.md
