---
title: "List email rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List email rules

Path: API Reference › Cloudforce One › Rules › Email

`GET /accounts/{account_id}/cloudforce-one/rules/structured`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/structured`

Returns structured email rules.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-list-email-rules.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `limit` (`cloudforce-one-list-email-rules.query.limit`; number, optional)
  - maximum: `100` · minimum: `1` · default: `50`
- `offset` (`cloudforce-one-list-email-rules.query.offset`; number, optional)
  - minimum: `0` · default: `0`
- `search` (`cloudforce-one-list-email-rules.query.search`; string, optional)

## Code samples

### cf CLI

```cf
cf cloudforce-one rules email list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/structured \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of rules.

#### Example

```json
{
  "rules": [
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
  ],
  "total": 100
}
```

- `rules` (`cloudforce-one-list-email-rules.response.200.rules`; array of object, required)
  - `created_at` (`cloudforce-one-list-email-rules.response.200.rules.created_at`; number, required)
    - example: `1679529600000`
  - `created_by` (`cloudforce-one-list-email-rules.response.200.rules.created_by`; string, required)
    - example: `"user@example.com"`
  - `description` (`cloudforce-one-list-email-rules.response.200.rules.description`; string, required)
    - example: `"Detects malicious proxy workers"`
  - `enabled` (`cloudforce-one-list-email-rules.response.200.rules.enabled`; boolean, required) — Whether this rule is active for dice consumers.
    - example: `true`
  - `id` (`cloudforce-one-list-email-rules.response.200.rules.id`; string, required)
    - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
  - `is_public` (`cloudforce-one-list-email-rules.response.200.rules.is_public`; boolean, required) — Whether this rule is visible to other internal accounts.
    - example: `false`
  - `name` (`cloudforce-one-list-email-rules.response.200.rules.name`; string, required)
    - example: `"block-malicious-workers"`
  - `namespaces` (`cloudforce-one-list-email-rules.response.200.rules.namespaces`; array of string, required)
    - example: `["yara/workers"]`
  - `path` (`cloudforce-one-list-email-rules.response.200.rules.path`; string, required)
    - example: `"yara/workers"`
  - `pending_approval_id` (`cloudforce-one-list-email-rules.response.200.rules.pending_approval_id`; number, required, nullable) — ID of an open approval workflow targeting this rule, or null if none is pending.
  - `pending_change` (`cloudforce-one-list-email-rules.response.200.rules.pending_change`; object, required, nullable) — Proposed update or deletion awaiting approval. The other rule fields describe the currently applied version.
    - `approval_id` (`cloudforce-one-list-email-rules.response.200.rules.pending_change.approval_id`; number, required)
      - example: `12345`
    - `requested_at` (`cloudforce-one-list-email-rules.response.200.rules.pending_change.requested_at`; number, required)
      - example: `1679529600000`
    - `requested_by` (`cloudforce-one-list-email-rules.response.200.rules.pending_change.requested_by`; string, required)
      - example: `"user@example.com"`
    - `type` (`cloudforce-one-list-email-rules.response.200.rules.pending_change.type`; string, required)
      - one of `"update"`, `"delete"` · example: `"update"`
  - `updated_at` (`cloudforce-one-list-email-rules.response.200.rules.updated_at`; number, required)
    - example: `1679529600000`
  - `updated_by` (`cloudforce-one-list-email-rules.response.200.rules.updated_by`; string, required)
    - example: `"user@example.com"`
  - `content` (`cloudforce-one-list-email-rules.response.200.rules.content`; string, optional)
    - example: `"rule example { condition: true }"`
  - `meta` (`cloudforce-one-list-email-rules.response.200.rules.meta`; array of object, optional) — Structured meta entries for the rule (parsed from content plus any request-supplied meta). Returned in source order.
    - `key` (`cloudforce-one-list-email-rules.response.200.rules.meta.key`; string, required)
    - `type` (`cloudforce-one-list-email-rules.response.200.rules.meta.type`; string, required)
      - one of `"string"`, `"bool"`, `"int"`
    - `value` (`cloudforce-one-list-email-rules.response.200.rules.meta.value`; any of, required)
      - any of the following: `string`, `boolean`, `number`
  - `structured_source` (`cloudforce-one-list-email-rules.response.200.rules.structured_source`; string, optional, nullable) — Original JSON payload for rules created via the structured rules API. Null for hand-written rules.
- `total` (`cloudforce-one-list-email-rules.response.200.total`; number, required)
  - example: `100`

### 400

Validation error.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-list-email-rules.response.400.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/email/methods/list/index.md
