---
title: "Create an email rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an email rule

Path: API Reference › Cloudforce One › Rules › Email

`POST /accounts/{account_id}/cloudforce-one/rules/structured`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/structured`

Create a structured email rule.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-create-email-rule.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `condition` (`cloudforce-one-create-email-rule.condition`; object, required) — Nested condition groups support up to 10 levels of depth.
  - `conditions` (`cloudforce-one-create-email-rule.condition.conditions`; array of cloudforce-one\_EmailRuleCondition, required)
    - one of the following:
      - `cloudforce-one_EmailRuleArrayCondition` (`array`)
        - `conditions` (`cloudforce-one_EmailRuleArrayCondition.conditions`; array of object, required)
          - `operator` (`cloudforce-one_EmailRuleArrayCondition.conditions.operator`; string, required)
            - one of `"=="`, `"!="`, `">"`, `">="`, `"<"`, `"<="`, `"contains"`, `"matches"`
          - `subfield` (`cloudforce-one_EmailRuleArrayCondition.conditions.subfield`; string, required)
            - maxLength: `128` · minLength: `1`
          - `value` (`cloudforce-one_EmailRuleArrayCondition.conditions.value`; one of, required)
            - one of the following: `string`, `number`, `boolean`
        - `field` (`cloudforce-one_EmailRuleArrayCondition.field`; string, required)
          - maxLength: `256` · minLength: `1`
        - `type` (`cloudforce-one_EmailRuleArrayCondition.type`; string, required)
          - one of `"array"`
        - `quantifier` (`cloudforce-one_EmailRuleArrayCondition.quantifier`; string, optional)
          - one of `"any"`, `"all"` · default: `"any"`
      - `cloudforce-one_EmailRuleConditionGroup` (`group`)
        - `conditions` (`cloudforce-one_EmailRuleConditionGroup.conditions`; array of cloudforce-one\_EmailRuleCondition, required)
          - one of the following: `cloudforce-one_EmailRuleArrayCondition` (`array`), `cloudforce-one_EmailRuleConditionGroup` (`group`), `cloudforce-one_EmailRuleHeaderCondition` (`header`), `cloudforce-one_EmailRuleScalarCondition` (`scalar`)
          - discriminator: `type`
        - `operator` (`cloudforce-one_EmailRuleConditionGroup.operator`; string, required)
          - one of `"and"`, `"or"`
        - `type` (`cloudforce-one_EmailRuleConditionGroup.type`; string, required)
          - one of `"group"`
      - `cloudforce-one_EmailRuleHeaderCondition` (`header`)
        - `header_name` (`cloudforce-one_EmailRuleHeaderCondition.header_name`; string, required)
          - maxLength: `256` · minLength: `1`
        - `match_type` (`cloudforce-one_EmailRuleHeaderCondition.match_type`; string, required)
          - one of `"any"`, `"all"`, `"first"`, `"last"`, `"count"`
        - `operator` (`cloudforce-one_EmailRuleHeaderCondition.operator`; string, required)
          - one of `"=="`, `"!="`, `">"`, `">="`, `"<"`, `"<="`, `"contains"`, `"matches"`
        - `type` (`cloudforce-one_EmailRuleHeaderCondition.type`; string, required)
          - one of `"header"`
        - `value` (`cloudforce-one_EmailRuleHeaderCondition.value`; one of, required)
          - one of the following: `string`, `number`
      - `cloudforce-one_EmailRuleScalarCondition` (`scalar`)
        - `field` (`cloudforce-one_EmailRuleScalarCondition.field`; string, required)
          - maxLength: `256` · minLength: `1`
        - `operator` (`cloudforce-one_EmailRuleScalarCondition.operator`; string, required)
          - one of `"=="`, `"!="`, `">"`, `">="`, `"<"`, `"<="`, `"contains"`, `"matches"`
        - `type` (`cloudforce-one_EmailRuleScalarCondition.type`; string, required)
          - one of `"scalar"`
        - `value` (`cloudforce-one_EmailRuleScalarCondition.value`; one of, required)
          - one of the following: `string`, `number`, `boolean`
    - discriminator: `type`
  - `operator` (`cloudforce-one-create-email-rule.condition.operator`; string, required)
    - one of `"and"`, `"or"`
  - `type` (`cloudforce-one-create-email-rule.condition.type`; string, required)
    - one of `"group"`
- `name` (`cloudforce-one-create-email-rule.name`; string, required)
  - maxLength: `255` · minLength: `1`
- `description` (`cloudforce-one-create-email-rule.description`; string, optional)
  - maxLength: `1000`
- `enabled` (`cloudforce-one-create-email-rule.enabled`; boolean, optional)
  - default: `true`
- `meta` (`cloudforce-one-create-email-rule.meta`; array of object, optional)
  - `key` (`cloudforce-one-create-email-rule.meta.key`; string, required)
    - maxLength: `128` · minLength: `1` · pattern: `^[a-zA-Z_][a-zA-Z0-9_]*$`
  - `value` (`cloudforce-one-create-email-rule.meta.value`; any of, required)
    - any of the following: `string`, `number`, `boolean`
- `status` (`cloudforce-one-create-email-rule.status`; string, optional) — Disposition for matching email. This emits status metadata with the selected value.
  - one of `"silent"`, `"blocking"` · default: `"silent"`
- `strings` (`cloudforce-one-create-email-rule.strings`; array of object, optional)
  - default: `[]`
  - `identifier` (`cloudforce-one-create-email-rule.strings.identifier`; string, required)
    - maxLength: `128` · minLength: `1` · pattern: `^[a-zA-Z_][a-zA-Z0-9_]*$`
  - `type` (`cloudforce-one-create-email-rule.strings.type`; string, required)
    - one of `"string_match"`
  - `value` (`cloudforce-one-create-email-rule.strings.value`; string, required)
    - maxLength: `10000` · minLength: `1`
  - `match_type` (`cloudforce-one-create-email-rule.strings.match_type`; string, optional)
    - one of `"text"`, `"hex"`, `"regex"` · default: `"text"`
  - `modifiers` (`cloudforce-one-create-email-rule.strings.modifiers`; array of string, optional)
    - one of `"nocase"`, `"wide"`, `"ascii"`, `"fullword"` · default: `[]`

## Example request

```json
{
  "condition": {
    "conditions": [
      {
        "field": "string",
        "operator": "==",
        "type": "scalar",
        "value": "string"
      }
    ],
    "operator": "and",
    "type": "group"
  },
  "description": "string",
  "enabled": true,
  "meta": [
    {
      "key": "string",
      "value": "string"
    }
  ],
  "name": "string",
  "status": "silent",
  "strings": []
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one rules email create \
    --condition-conditions <condition-conditions> \
    --condition-operator <condition-operator> \
    --condition-type <condition-type> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/structured \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"condition":{"conditions":[{"field":"<field>","operator":"==","type":"scalar","value":"<value>"}],"operator":"and","type":"group"},"name":"<name>"}'
```

## Responses

### 201

Email rule created immediately when submitted by a customer with silent status and no compiler warnings.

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

- `created_at` (`cloudforce-one-create-email-rule.response.201.created_at`; number, required)
  - example: `1679529600000`
- `created_by` (`cloudforce-one-create-email-rule.response.201.created_by`; string, required)
  - example: `"user@example.com"`
- `description` (`cloudforce-one-create-email-rule.response.201.description`; string, required)
  - example: `"Detects malicious proxy workers"`
- `enabled` (`cloudforce-one-create-email-rule.response.201.enabled`; boolean, required) — Whether this rule is active for dice consumers.
  - example: `true`
- `id` (`cloudforce-one-create-email-rule.response.201.id`; string, required)
  - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
- `is_public` (`cloudforce-one-create-email-rule.response.201.is_public`; boolean, required) — Whether this rule is visible to other internal accounts.
  - example: `false`
- `name` (`cloudforce-one-create-email-rule.response.201.name`; string, required)
  - example: `"block-malicious-workers"`
- `namespaces` (`cloudforce-one-create-email-rule.response.201.namespaces`; array of string, required)
  - example: `["yara/workers"]`
- `path` (`cloudforce-one-create-email-rule.response.201.path`; string, required)
  - example: `"yara/workers"`
- `pending_approval_id` (`cloudforce-one-create-email-rule.response.201.pending_approval_id`; number, required, nullable) — ID of an open approval workflow targeting this rule, or null if none is pending.
- `pending_change` (`cloudforce-one-create-email-rule.response.201.pending_change`; object, required, nullable) — Proposed update or deletion awaiting approval. The other rule fields describe the currently applied version.
  - `approval_id` (`cloudforce-one-create-email-rule.response.201.pending_change.approval_id`; number, required)
    - example: `12345`
  - `requested_at` (`cloudforce-one-create-email-rule.response.201.pending_change.requested_at`; number, required)
    - example: `1679529600000`
  - `requested_by` (`cloudforce-one-create-email-rule.response.201.pending_change.requested_by`; string, required)
    - example: `"user@example.com"`
  - `type` (`cloudforce-one-create-email-rule.response.201.pending_change.type`; string, required)
    - one of `"update"`, `"delete"` · example: `"update"`
- `updated_at` (`cloudforce-one-create-email-rule.response.201.updated_at`; number, required)
  - example: `1679529600000`
- `updated_by` (`cloudforce-one-create-email-rule.response.201.updated_by`; string, required)
  - example: `"user@example.com"`
- `content` (`cloudforce-one-create-email-rule.response.201.content`; string, optional)
  - example: `"rule example { condition: true }"`
- `meta` (`cloudforce-one-create-email-rule.response.201.meta`; array of object, optional) — Structured meta entries for the rule (parsed from content plus any request-supplied meta). Returned in source order.
  - `key` (`cloudforce-one-create-email-rule.response.201.meta.key`; string, required)
  - `type` (`cloudforce-one-create-email-rule.response.201.meta.type`; string, required)
    - one of `"string"`, `"bool"`, `"int"`
  - `value` (`cloudforce-one-create-email-rule.response.201.meta.value`; any of, required)
    - any of the following: `string`, `boolean`, `number`
- `structured_source` (`cloudforce-one-create-email-rule.response.201.structured_source`; string, optional, nullable) — Original JSON payload for rules created via the structured rules API. Null for hand-written rules.

### 202

Rule pending approval (internal accounts, blocking customer rules, and customer rules with compiler warnings).

#### Example

```json
{
  "approval_id": 1,
  "message": "Rule creation pending approval"
}
```

- `approval_id` (`cloudforce-one-create-email-rule.response.202.approval_id`; number, required)
  - example: `1`
- `message` (`cloudforce-one-create-email-rule.response.202.message`; string, required)
  - example: `"Rule creation pending approval"`

### 400

Validation error.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-create-email-rule.response.400.error`; string, required)
  - example: `"Not found"`

### 401

Unauthorized.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-create-email-rule.response.401.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/email/methods/create/index.md
