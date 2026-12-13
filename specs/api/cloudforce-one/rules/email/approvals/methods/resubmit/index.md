---
title: "Revise and resubmit a rejected structured email rule approval"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Revise and resubmit a rejected structured email rule approval

Path: API Reference › Cloudforce One › Rules › Email › Approvals

`POST /accounts/{account_id}/cloudforce-one/rules/structured/approvals/{id}/resubmit`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/structured/approvals/{id}/resubmit`

Validates and compiles a complete structured email rule, then creates an immutable pending revision of its rejected approval.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-resubmit-email-rule-approval.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`cloudforce-one-resubmit-email-rule-approval.path.id`; string, required) — The unique identifier for the approval.
  - example: `"1"`

## Query parameters

- `module` (`cloudforce-one-resubmit-email-rule-approval.query.module`; string, optional) — Structured rule module.
  - one of `"eml"` · default: `"eml"` · example: `"eml"`

## Request body

- `condition` (`cloudforce-one-resubmit-email-rule-approval.condition`; object, required) — Nested condition groups support up to 10 levels of depth.
  - `conditions` (`cloudforce-one-resubmit-email-rule-approval.condition.conditions`; array of cloudforce-one\_EmailRuleCondition, required)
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
  - `operator` (`cloudforce-one-resubmit-email-rule-approval.condition.operator`; string, required)
    - one of `"and"`, `"or"`
  - `type` (`cloudforce-one-resubmit-email-rule-approval.condition.type`; string, required)
    - one of `"group"`
- `name` (`cloudforce-one-resubmit-email-rule-approval.name`; string, required)
  - maxLength: `255` · minLength: `1`
- `description` (`cloudforce-one-resubmit-email-rule-approval.description`; string, optional)
  - maxLength: `1000`
- `enabled` (`cloudforce-one-resubmit-email-rule-approval.enabled`; boolean, optional)
  - default: `true`
- `meta` (`cloudforce-one-resubmit-email-rule-approval.meta`; array of object, optional)
  - `key` (`cloudforce-one-resubmit-email-rule-approval.meta.key`; string, required)
    - maxLength: `128` · minLength: `1` · pattern: `^[a-zA-Z_][a-zA-Z0-9_]*$`
  - `value` (`cloudforce-one-resubmit-email-rule-approval.meta.value`; any of, required)
    - any of the following: `string`, `number`, `boolean`
- `status` (`cloudforce-one-resubmit-email-rule-approval.status`; string, optional) — Disposition for matching email. This emits status metadata with the selected value.
  - one of `"silent"`, `"blocking"` · default: `"silent"`
- `strings` (`cloudforce-one-resubmit-email-rule-approval.strings`; array of object, optional)
  - default: `[]`
  - `identifier` (`cloudforce-one-resubmit-email-rule-approval.strings.identifier`; string, required)
    - maxLength: `128` · minLength: `1` · pattern: `^[a-zA-Z_][a-zA-Z0-9_]*$`
  - `type` (`cloudforce-one-resubmit-email-rule-approval.strings.type`; string, required)
    - one of `"string_match"`
  - `value` (`cloudforce-one-resubmit-email-rule-approval.strings.value`; string, required)
    - maxLength: `10000` · minLength: `1`
  - `match_type` (`cloudforce-one-resubmit-email-rule-approval.strings.match_type`; string, optional)
    - one of `"text"`, `"hex"`, `"regex"` · default: `"text"`
  - `modifiers` (`cloudforce-one-resubmit-email-rule-approval.strings.modifiers`; array of string, optional)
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
cf cloudforce-one rules email approvals resubmit <id> \
    --condition-conditions <condition-conditions> \
    --condition-operator <condition-operator> \
    --condition-type <condition-type> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/structured/approvals/$ID/resubmit \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"condition":{"conditions":[{"field":"<field>","operator":"==","type":"scalar","value":"<value>"}],"operator":"and","type":"group"},"name":"<name>"}'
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

- `approval_id` (`cloudforce-one-resubmit-email-rule-approval.response.202.approval_id`; number, required)
- `message` (`cloudforce-one-resubmit-email-rule-approval.response.202.message`; string, required)
- `requires_approval` (`cloudforce-one-resubmit-email-rule-approval.response.202.requires_approval`; boolean, required)
  - one of `true`
- `revision_number` (`cloudforce-one-resubmit-email-rule-approval.response.202.revision_number`; integer, required)
  - minimum: `0`
- `supersedes_approval_id` (`cloudforce-one-resubmit-email-rule-approval.response.202.supersedes_approval_id`; number, required)

### 400

Structured rule validation or compilation failed.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-resubmit-email-rule-approval.response.400.error`; string, required)
  - example: `"Not found"`

### 403

Not authorized to resubmit this approval.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-resubmit-email-rule-approval.response.403.error`; string, required)
  - example: `"Not found"`

### 404

Approval or underlying rule not found.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-resubmit-email-rule-approval.response.404.error`; string, required)
  - example: `"Not found"`

### 409

Approval is not rejected or was already superseded.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-resubmit-email-rule-approval.response.409.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/email/approvals/methods/resubmit/index.md
