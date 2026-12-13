---
title: "List rule approvals"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List rule approvals

Path: API Reference › Cloudforce One › Rules › Approvals

`GET /accounts/{account_id}/cloudforce-one/rules/approvals`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/approvals`

Returns rule approvals with optional status, revision, reviewer-scope, and mutation-type filtering.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-list-rule-approvals.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `status` (`cloudforce-one-list-rule-approvals.query.status`; any of, optional) — Selects approval statuses. Repeat the parameter to OR-match statuses (for example, status=pending&status=rejected). Use status=all alone to disable status filtering.
  - default: `"pending"` · example: `["pending","rejected"]`
  - any of the following:
    - `string`: one of `"pending"`, `"approved"`, `"rejected"`, `"cancelled"`, `"all"`
    - `array<string>`
- `latest_only` (`cloudforce-one-list-rule-approvals.query.latest_only`; string, optional) — When true, returns the newest revision in each approval chain.
  - one of `"true"`, `"false"` · default: `"false"` · example: `"true"`
- `limit` (`cloudforce-one-list-rule-approvals.query.limit`; number, optional)
  - maximum: `100` · minimum: `1` · default: `50` · example: `50`
- `offset` (`cloudforce-one-list-rule-approvals.query.offset`; number, optional)
  - minimum: `0` · default: `0` · example: `0`
- `reviewer_scope` (`cloudforce-one-list-rule-approvals.query.reviewer_scope`; string, optional) — Limits approvals to the specified reviewer scope.
  - one of `"default"`, `"email"`, `"unresolved"` · example: `"email"`
- `change_type` (`cloudforce-one-list-rule-approvals.query.change_type`; string, optional) — Limits approvals to the specified mutation type.
  - one of `"create"`, `"update"`, `"delete"` · example: `"create"`
- `rule_id` (`cloudforce-one-list-rule-approvals.query.rule_id`; string, optional) — Filter approvals by rule ID.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one rules approvals list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/approvals \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of approvals.

#### Example

```json
{
  "approvals": [
    {
      "audit_log_id": 1,
      "can_review": true,
      "cancelled_at": 1679529600000,
      "cancelled_by": "requester@example.com",
      "change_description": "Updated rule content",
      "change_type": "create",
      "commit_message": "Tighten regex to reduce false positives on legit CI workers.",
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
  ],
  "total": 10
}
```

- `approvals` (`cloudforce-one-list-rule-approvals.response.200.approvals`; array of object, required)
  - `audit_log_id` (`cloudforce-one-list-rule-approvals.response.200.approvals.audit_log_id`; number, required)
    - example: `1`
  - `can_review` (`cloudforce-one-list-rule-approvals.response.200.approvals.can_review`; boolean, required) — Whether the authenticated user may approve or reject this pending change.
    - example: `true`
  - `cancelled_at` (`cloudforce-one-list-rule-approvals.response.200.approvals.cancelled_at`; number, required, nullable) — Time at which the requester cancelled the approval.
    - example: `1679529600000`
  - `cancelled_by` (`cloudforce-one-list-rule-approvals.response.200.approvals.cancelled_by`; string, required, nullable) — Requester who cancelled the pending approval.
    - example: `"requester@example.com"`
  - `change_description` (`cloudforce-one-list-rule-approvals.response.200.approvals.change_description`; string, required)
    - example: `"Updated rule content"`
  - `change_type` (`cloudforce-one-list-rule-approvals.response.200.approvals.change_type`; string, required)
    - one of `"create"`, `"update"`, `"delete"`, `"unresolved"` · example: `"create"`
  - `commit_message` (`cloudforce-one-list-rule-approvals.response.200.approvals.commit_message`; string, required, nullable) — The requester supplies this human-readable justification with the change. Internal-account mutations require it; customer accounts and sync-originated changes may omit it.
    - example: `"Tighten regex to reduce false positives on legit CI workers."`
  - `id` (`cloudforce-one-list-rule-approvals.response.200.approvals.id`; number, required)
    - example: `12345`
  - `proposed_changes` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes`; cloudforce-one\_ApprovalProposedChanges, required, nullable) — Contains structured proposed rule changes, or null for unresolved persisted data.
    - every option has:
      - `sync_message` (`<option>.sync_message`; string, optional)
      - `sync_source` (`<option>.sync_source`; string, optional)
    - one of the following, each adding:
      - `object` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.1`)
        - `created_at` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.1.created_at`; number, required)
        - `created_by` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.1.created_by`; string, required)
        - `description` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.1.description`; string, required)
        - `enabled` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.1.enabled`; boolean, required)
        - `id` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.1.id`; string, required)
        - `is_public` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.1.is_public`; boolean, required)
        - `name` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.1.name`; string, required)
        - `namespaces` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.1.namespaces`; array of string, required)
        - `path` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.1.path`; string, required)
          - minLength: `1`
        - `type` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.1.type`; string, required)
          - one of `"create"`
        - `content` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.1.content`; string, optional)
        - `structured_source` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.1.structured_source`; string, optional, nullable)
      - `object` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.2`)
        - `type` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.2.type`; string, required)
          - one of `"update"`
        - `content` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.2.content`; string, optional)
        - `description` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.2.description`; string, optional)
        - `enabled` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.2.enabled`; boolean, optional)
        - `is_public` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.2.is_public`; boolean, optional)
        - `name` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.2.name`; string, optional)
        - `namespaces` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.2.namespaces`; array of string, optional)
        - `path` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.2.path`; string, optional)
          - minLength: `1`
        - `structured_source` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.2.structured_source`; string, optional, nullable)
      - `object` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.3`)
        - `id` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.3.id`; string, required)
        - `name` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.3.name`; string, required)
        - `type` (`cloudforce-one-list-rule-approvals.response.200.approvals.proposed_changes.3.type`; string, required)
          - one of `"delete"`
  - `rejection_reason` (`cloudforce-one-list-rule-approvals.response.200.approvals.rejection_reason`; string, required, nullable) — The reviewer may supply a reason when rejecting the change.
    - example: `"Narrow the hostname match to avoid false positives."`
  - `requested_at` (`cloudforce-one-list-rule-approvals.response.200.approvals.requested_at`; number, required)
    - example: `1679529600000`
  - `requested_by` (`cloudforce-one-list-rule-approvals.response.200.approvals.requested_by`; string, required)
    - example: `"user@example.com"`
  - `reviewed_at` (`cloudforce-one-list-rule-approvals.response.200.approvals.reviewed_at`; number, required, nullable)
    - example: `1679529600000`
  - `reviewer_scope` (`cloudforce-one-list-rule-approvals.response.200.approvals.reviewer_scope`; string, required) — Review policy: general Nomos approvers for default; general approvers or Phishguard for email.
    - one of `"default"`, `"email"`, `"unresolved"` · example: `"email"`
  - `revision_number` (`cloudforce-one-list-rule-approvals.response.200.approvals.revision_number`; integer, required) — Revision number within this approval request chain.
    - minimum: `0` · example: `2`
  - `rule_id` (`cloudforce-one-list-rule-approvals.response.200.approvals.rule_id`; string, required)
    - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
  - `rule_name` (`cloudforce-one-list-rule-approvals.response.200.approvals.rule_name`; string, required)
    - example: `"suspicious_email.yar"`
  - `status` (`cloudforce-one-list-rule-approvals.response.200.approvals.status`; string, required)
    - one of `"pending"`, `"approved"`, `"rejected"`, `"cancelled"` · example: `"pending"`
  - `superseded_by_approval_id` (`cloudforce-one-list-rule-approvals.response.200.approvals.superseded_by_approval_id`; number, required, nullable) — Newer approval revision that replaced this approval.
    - example: `12346`
  - `supersedes_approval_id` (`cloudforce-one-list-rule-approvals.response.200.approvals.supersedes_approval_id`; number, required, nullable) — This approval replaces the referenced approval revision.
    - example: `12344`
- `total` (`cloudforce-one-list-rule-approvals.response.200.total`; number, required)
  - example: `10`

### 400

Invalid approval filter.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-list-rule-approvals.response.400.error`; string, required)
  - example: `"Not found"`

### 403

Cross-account approval access is restricted.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-list-rule-approvals.response.403.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/approvals/methods/list/index.md
