---
title: "Validate an email rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Validate an email rule

Path: API Reference › Cloudforce One › Rules › Email

`POST /accounts/{account_id}/cloudforce-one/rules/structured/validate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/rules/structured/validate`

Validates structured email rule syntax and metadata.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudforce-one-validate-email-rule.path.account_id`; string, required) — Cloudflare account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `condition` (`cloudforce-one-validate-email-rule.condition`; object, required) — Nested condition groups support up to 10 levels of depth.
  - `conditions` (`cloudforce-one-validate-email-rule.condition.conditions`; array of cloudforce-one\_EmailRuleCondition, required)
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
  - `operator` (`cloudforce-one-validate-email-rule.condition.operator`; string, required)
    - one of `"and"`, `"or"`
  - `type` (`cloudforce-one-validate-email-rule.condition.type`; string, required)
    - one of `"group"`
- `name` (`cloudforce-one-validate-email-rule.name`; string, required)
  - maxLength: `255` · minLength: `1`
- `description` (`cloudforce-one-validate-email-rule.description`; string, optional)
  - maxLength: `1000`
- `enabled` (`cloudforce-one-validate-email-rule.enabled`; boolean, optional)
  - default: `true`
- `existing_rule_id` (`cloudforce-one-validate-email-rule.existing_rule_id`; string, optional) — Existing rule ID to exclude from duplicate-name checks when validating an update.
  - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
- `meta` (`cloudforce-one-validate-email-rule.meta`; array of object, optional)
  - `key` (`cloudforce-one-validate-email-rule.meta.key`; string, required)
    - maxLength: `128` · minLength: `1` · pattern: `^[a-zA-Z_][a-zA-Z0-9_]*$`
  - `value` (`cloudforce-one-validate-email-rule.meta.value`; any of, required)
    - any of the following: `string`, `number`, `boolean`
- `status` (`cloudforce-one-validate-email-rule.status`; string, optional) — Disposition for matching email. This emits status metadata with the selected value.
  - one of `"silent"`, `"blocking"` · default: `"silent"`
- `strings` (`cloudforce-one-validate-email-rule.strings`; array of object, optional)
  - default: `[]`
  - `identifier` (`cloudforce-one-validate-email-rule.strings.identifier`; string, required)
    - maxLength: `128` · minLength: `1` · pattern: `^[a-zA-Z_][a-zA-Z0-9_]*$`
  - `type` (`cloudforce-one-validate-email-rule.strings.type`; string, required)
    - one of `"string_match"`
  - `value` (`cloudforce-one-validate-email-rule.strings.value`; string, required)
    - maxLength: `10000` · minLength: `1`
  - `match_type` (`cloudforce-one-validate-email-rule.strings.match_type`; string, optional)
    - one of `"text"`, `"hex"`, `"regex"` · default: `"text"`
  - `modifiers` (`cloudforce-one-validate-email-rule.strings.modifiers`; array of string, optional)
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
  "existing_rule_id": "550e8400-e29b-41d4-a716-446655440000",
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
cf cloudforce-one rules email validate \
    --condition-conditions <condition-conditions> \
    --condition-operator <condition-operator> \
    --condition-type <condition-type> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/rules/structured/validate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"condition":{"conditions":[{"field":"<field>","operator":"==","type":"scalar","value":"<value>"}],"operator":"and","type":"group"},"name":"<name>"}'
```

## Responses

### 200

Validation result.

#### Example

```json
{
  "compiled_yara": "string",
  "error": "string",
  "valid": true
}
```

- `valid` (`cloudforce-one-validate-email-rule.response.200.valid`; boolean, required)
- `compiled_yara` (`cloudforce-one-validate-email-rule.response.200.compiled_yara`; string, optional)
- `error` (`cloudforce-one-validate-email-rule.response.200.error`; string, optional)

### 400

Validation error.

#### Example

```json
{
  "error": "Not found"
}
```

- `error` (`cloudforce-one-validate-email-rule.response.400.error`; string, required)
  - example: `"Not found"`


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/rules/email/methods/validate/index.md
