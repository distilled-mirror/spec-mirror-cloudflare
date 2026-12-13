---
title: "Evaluate flag with JSON context"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Evaluate flag with JSON context

Path: API Reference › Flagship › Apps › Flags

`POST /accounts/{account_id}/flagship/apps/{app_id}/evaluate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/flagship/apps/{app_id}/evaluate`

Evaluates a flag against the provided context, passed as a JSON request body (OFREP-shaped) rather than query parameters. Returns the same response shape as the GET variant.

Accepted token permissions (at least one required): `Flagship Read`, `Flagship Write`, `Flagship Evaluate`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`flagship_evaluate_flag_post.path.account_id`; string, required) — Cloudflare account ID that owns the Flagship app.
- `app_id` (`flagship_evaluate_flag_post.path.app_id`; string, required) — Flagship app ID returned when the app was created.

## Request body

_Required._

- `flagKey` (`flagship_evaluate_flag_post.flagKey`; string, required) — Key of the flag to evaluate within the app.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_-]+$`
- `context` (`flagship_evaluate_flag_post.context`; map of flagship\_JsonValue, optional) — Evaluation attributes keyed by name. Values may be any JSON value; the context supports up to 100 entries, nesting depth of 10, 10,000 values, and 32 KB.
  - default: `{}`

## Example request

```json
{
  "context": {},
  "flagKey": "string"
}
```

## Code samples

### cf CLI

```cf
cf flagship apps flags evaluate <app-id> \
    --flag-key <flag-key>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/flagship/apps/$APP_ID/evaluate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"flagKey":"<flagKey>"}'
```

## Responses

### 200

Flag evaluation result.

#### Example

```json
{
  "flagKey": "string",
  "metadata": {
    "property1": true,
    "property2": true
  },
  "reason": "STATIC",
  "value": "string",
  "variant": "string"
}
```

- `flagKey` (`flagship_evaluate_flag_post.response.200.flagKey`; string, required) — Key of the evaluated flag.
- `reason` (`flagship_evaluate_flag_post.response.200.reason`; string, required) — Reason the evaluator selected this variation.
  - one of `"STATIC"`, `"TARGETING_MATCH"`, `"DEFAULT"`, `"DISABLED"`, `"SPLIT"`
- `variant` (`flagship_evaluate_flag_post.response.200.variant`; string, required) — Name of the variation that supplied the resolved value.
- `metadata` (`flagship_evaluate_flag_post.response.200.metadata`; map of any of, optional) — Key-value metadata associated with the flag. Returned only when the flag has metadata.
- `value` (`flagship_evaluate_flag_post.response.200.value`; flagship\_JsonValue, optional)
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

### 400

Missing or invalid flagKey, or malformed context.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true,
  "errorCode": "PROVIDER_NOT_READY"
}
```

- `errors` (`flagship_evaluate_flag_post.response.400.errors`; array of object, required)
  - `message` (`flagship_evaluate_flag_post.response.400.errors.message`; string, required)
- `messages` (`flagship_evaluate_flag_post.response.400.messages`; array of object, required)
  - `message` (`flagship_evaluate_flag_post.response.400.messages.message`; string, required)
- `result` (`flagship_evaluate_flag_post.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_evaluate_flag_post.response.400.success`; boolean, required)
- `errorCode` (`flagship_evaluate_flag_post.response.400.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`

### 401

Unauthorized.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_evaluate_flag_post.response.401.errors`; array of object, required)
  - `message` (`flagship_evaluate_flag_post.response.401.errors.message`; string, required)
- `messages` (`flagship_evaluate_flag_post.response.401.messages`; array of object, required)
  - `message` (`flagship_evaluate_flag_post.response.401.messages.message`; string, required)
- `result` (`flagship_evaluate_flag_post.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_evaluate_flag_post.response.401.success`; boolean, required)

### 403

Forbidden.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_evaluate_flag_post.response.403.errors`; array of object, required)
  - `message` (`flagship_evaluate_flag_post.response.403.errors.message`; string, required)
- `messages` (`flagship_evaluate_flag_post.response.403.messages`; array of object, required)
  - `message` (`flagship_evaluate_flag_post.response.403.messages.message`; string, required)
- `result` (`flagship_evaluate_flag_post.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_evaluate_flag_post.response.403.success`; boolean, required)

### 404

Flag or app not found.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true,
  "errorCode": "PROVIDER_NOT_READY"
}
```

- `errors` (`flagship_evaluate_flag_post.response.404.errors`; array of object, required)
  - `message` (`flagship_evaluate_flag_post.response.404.errors.message`; string, required)
- `messages` (`flagship_evaluate_flag_post.response.404.messages`; array of object, required)
  - `message` (`flagship_evaluate_flag_post.response.404.messages.message`; string, required)
- `result` (`flagship_evaluate_flag_post.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_evaluate_flag_post.response.404.success`; boolean, required)
- `errorCode` (`flagship_evaluate_flag_post.response.404.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`

### 500

Evaluation error.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true,
  "errorCode": "PROVIDER_NOT_READY"
}
```

- `errors` (`flagship_evaluate_flag_post.response.500.errors`; array of object, required)
  - `message` (`flagship_evaluate_flag_post.response.500.errors.message`; string, required)
- `messages` (`flagship_evaluate_flag_post.response.500.messages`; array of object, required)
  - `message` (`flagship_evaluate_flag_post.response.500.messages.message`; string, required)
- `result` (`flagship_evaluate_flag_post.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_evaluate_flag_post.response.500.success`; boolean, required)
- `errorCode` (`flagship_evaluate_flag_post.response.500.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`

### 503

Flag store temporarily unavailable.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true,
  "errorCode": "PROVIDER_NOT_READY"
}
```

- `errors` (`flagship_evaluate_flag_post.response.503.errors`; array of object, required)
  - `message` (`flagship_evaluate_flag_post.response.503.errors.message`; string, required)
- `messages` (`flagship_evaluate_flag_post.response.503.messages`; array of object, required)
  - `message` (`flagship_evaluate_flag_post.response.503.messages.message`; string, required)
- `result` (`flagship_evaluate_flag_post.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_evaluate_flag_post.response.503.success`; boolean, required)
- `errorCode` (`flagship_evaluate_flag_post.response.503.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`


Source: https://docs.cf-api-docs.workers.dev/api/flagship/apps/flags/methods/evaluate/index.md
