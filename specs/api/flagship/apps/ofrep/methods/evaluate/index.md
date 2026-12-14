---
title: "Evaluate flag (OFREP)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Evaluate flag (OFREP)

Path: API Reference › Flagship › Apps › Ofrep

`POST /accounts/{account_id}/flagship/apps/{app_id}/ofrep/v1/evaluate/flags/{flag_key}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/flagship/apps/{app_id}/ofrep/v1/evaluate/flags/{flag_key}`

Evaluates a single flag following the [OpenFeature Remote Evaluation Protocol](https://github.com/open-feature/protocol) (OFREP). Send the evaluation context as `{ "context": { ... } }`; it may be omitted. A disabled flag returns `reason: DISABLED` without `value` or `variant` so the client uses its own default. Failures use the OFREP error shape `{ key, errorCode, errorDetails }`.

Accepted token permissions (at least one required): `Flagship Read`, `Flagship Write`, `Flagship Evaluate`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`flagship_ofrep_evaluate_flag.path.account_id`; string, required) — Cloudflare account ID that owns the Flagship app.
- `app_id` (`flagship_ofrep_evaluate_flag.path.app_id`; string, required) — Flagship app ID returned when the app was created.
- `flag_key` (`flagship_ofrep_evaluate_flag.path.flag_key`; string, required) — Case-sensitive key identifying the flag within the app.

## Request body

_Required._

- `context` (`flagship_ofrep_evaluate_flag.context`; map of flagship\_JsonValue, optional) — Evaluation attributes keyed by name. Values may be any JSON value; the context supports up to 100 entries, nesting depth of 10, 10,000 values, and 32 KB. Omit for an empty context.
  - default: `{}`

## Example request

```json
{
  "context": {}
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/flagship/apps/$APP_ID/ofrep/v1/evaluate/flags/$FLAG_KEY \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Flag evaluation result.

#### Example

```json
{
  "key": "string",
  "metadata": {
    "property1": true,
    "property2": true
  },
  "reason": "STATIC",
  "value": "string",
  "variant": "string"
}
```

- `key` (`flagship_ofrep_evaluate_flag.response.200.key`; string, required) — Key of the evaluated flag.
- `reason` (`flagship_ofrep_evaluate_flag.response.200.reason`; string, required) — Reason the evaluator selected this variation.
  - one of `"STATIC"`, `"TARGETING_MATCH"`, `"DEFAULT"`, `"DISABLED"`, `"SPLIT"`
- `metadata` (`flagship_ofrep_evaluate_flag.response.200.metadata`; map of any of, optional) — Key-value metadata associated with the flag. Returned only when the flag has metadata.
- `value` (`flagship_ofrep_evaluate_flag.response.200.value`; flagship\_JsonValue, optional)
  - one of the following:
    - `string`
    - `number`
    - `boolean`
    - `map<unknown>`
    - `array<unknown>`
      - one of the following:
        - `string`
        - `number`
        - `boolean`
        - `map<unknown>`
        - `array<unknown>`
- `variant` (`flagship_ofrep_evaluate_flag.response.200.variant`; string, optional) — Name of the variation that supplied the resolved value. Omitted when the flag is disabled.

### 400

Malformed JSON, non-object body, or invalid context.

#### Example

```json
{
  "errorCode": "PROVIDER_NOT_READY",
  "errorDetails": "string",
  "key": "string"
}
```

- `errorCode` (`flagship_ofrep_evaluate_flag.response.400.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`
- `errorDetails` (`flagship_ofrep_evaluate_flag.response.400.errorDetails`; string, optional) — Human-readable description of the failure.
- `key` (`flagship_ofrep_evaluate_flag.response.400.key`; string, optional) — Key of the flag that failed. Omitted on request-level errors.

### 401

Unauthorized.

#### Example

```json
{
  "error": "string",
  "success": false
}
```

- `error` (`flagship_ofrep_evaluate_flag.response.401.error`; string, required)
- `success` (`flagship_ofrep_evaluate_flag.response.401.success`; boolean, required)
  - one of `false`

### 403

Forbidden.

#### Example

```json
{
  "error": "string",
  "success": false
}
```

- `error` (`flagship_ofrep_evaluate_flag.response.403.error`; string, required)
- `success` (`flagship_ofrep_evaluate_flag.response.403.success`; boolean, required)
  - one of `false`

### 404

Flag or app not found.

#### Example

```json
{
  "errorCode": "PROVIDER_NOT_READY",
  "errorDetails": "string",
  "key": "string"
}
```

- `errorCode` (`flagship_ofrep_evaluate_flag.response.404.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`
- `errorDetails` (`flagship_ofrep_evaluate_flag.response.404.errorDetails`; string, optional) — Human-readable description of the failure.
- `key` (`flagship_ofrep_evaluate_flag.response.404.key`; string, optional) — Key of the flag that failed. Omitted on request-level errors.

### 413

Request body exceeds 64 KiB.

#### Example

```json
{
  "errorCode": "PROVIDER_NOT_READY",
  "errorDetails": "string",
  "key": "string"
}
```

- `errorCode` (`flagship_ofrep_evaluate_flag.response.413.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`
- `errorDetails` (`flagship_ofrep_evaluate_flag.response.413.errorDetails`; string, optional) — Human-readable description of the failure.
- `key` (`flagship_ofrep_evaluate_flag.response.413.key`; string, optional) — Key of the flag that failed. Omitted on request-level errors.

### 500

Evaluation error.

#### Example

```json
{
  "errorCode": "PROVIDER_NOT_READY",
  "errorDetails": "string",
  "key": "string"
}
```

- `errorCode` (`flagship_ofrep_evaluate_flag.response.500.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`
- `errorDetails` (`flagship_ofrep_evaluate_flag.response.500.errorDetails`; string, optional) — Human-readable description of the failure.
- `key` (`flagship_ofrep_evaluate_flag.response.500.key`; string, optional) — Key of the flag that failed. Omitted on request-level errors.

### 503

Flag store temporarily unavailable.

#### Example

```json
{
  "errorCode": "PROVIDER_NOT_READY",
  "errorDetails": "string",
  "key": "string"
}
```

- `errorCode` (`flagship_ofrep_evaluate_flag.response.503.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`
- `errorDetails` (`flagship_ofrep_evaluate_flag.response.503.errorDetails`; string, optional) — Human-readable description of the failure.
- `key` (`flagship_ofrep_evaluate_flag.response.503.key`; string, optional) — Key of the flag that failed. Omitted on request-level errors.


Source: https://docs.cf-api-docs.workers.dev/api/flagship/apps/ofrep/methods/evaluate/index.md
