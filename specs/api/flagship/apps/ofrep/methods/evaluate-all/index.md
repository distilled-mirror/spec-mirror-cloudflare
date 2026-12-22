---
title: "Evaluate all flags (OFREP)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Evaluate all flags (OFREP)

Path: API Reference › Flagship › Apps › Ofrep

`POST /accounts/{account_id}/flagship/apps/{app_id}/ofrep/v1/evaluate/flags`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/flagship/apps/{app_id}/ofrep/v1/evaluate/flags`

Evaluates every flag in the app following the [OpenFeature Remote Evaluation Protocol](https://github.com/open-feature/protocol) (OFREP) bulk contract. A flag with an invalid config appears as a failure entry rather than failing the request. Send the returned `ETag` in `If-None-Match` to receive `304` when the evaluated results and `metadata.version` are unchanged; pass an SSE event version as `flagConfigEtag` to refetch with `200` even if the HTTP validator matches. A rollout whose targeting attribute is missing re-buckets randomly on each request, so it does not stay cached. Request-level failures omit `key` from the OFREP error body.

Accepted token permissions (at least one required): `Flagship Read`, `Flagship Write`, `Flagship Evaluate`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`flagship_ofrep_evaluate_flags.path.account_id`; string, required) — Cloudflare account ID that owns the Flagship app.
- `app_id` (`flagship_ofrep_evaluate_flags.path.app_id`; string, required) — Flagship app ID returned when the app was created.

## Query parameters

- `flagConfigEtag` (`flagship_ofrep_evaluate_flags.query.flagConfigEtag`; string, optional) — Configuration version from a `refetchEvaluation` SSE event; forces a fresh 200 response even if `If-None-Match` matches.
  - pattern: `^[0-9a-f]{64}$`

## Header parameters

- `If-None-Match` (`flagship_ofrep_evaluate_flags.header.If-None-Match`; string, optional) — Previously returned ETag, or `*`.
- `Flagship-Event-Stream` (`flagship_ofrep_evaluate_flags.header.Flagship-Event-Stream`; string, optional) — Set to `sse` to request a single-use ticketed configuration stream in `eventStreams`.
  - one of `"sse"`

## Request body

_Required._

- `context` (`flagship_ofrep_evaluate_flags.context`; map of flagship\_JsonValue, optional) — Evaluation attributes keyed by name. Values may be any JSON value; the context supports up to 100 entries, nesting depth of 10, 10,000 values, and 32 KB. Omit for an empty context.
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
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/flagship/apps/$APP_ID/ofrep/v1/evaluate/flags \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Evaluation results for every flag.

#### Example

```json
{
  "eventStreams": [
    {
      "inactivityDelaySec": 0,
      "type": "sse",
      "url": "http://example.com"
    }
  ],
  "flags": [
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
  ],
  "metadata": {
    "version": "string"
  }
}
```

Headers:

- `ETag` (`flagship_ofrep_evaluate_flags.response.200.header.ETag`; string, optional) — Strong entity tag over the evaluated results (not the config and context).

Body:

- `flags` (`flagship_ofrep_evaluate_flags.response.200.flags`; array\<any of\>, required) — One entry per flag in the app. A flag with an invalid config is reported as a failure entry.
  - any of the following:
    - `flagship_OfrepEvaluationSuccess`
      - `key` (`flagship_OfrepEvaluationSuccess.key`; string, required) — Key of the evaluated flag.
      - `reason` (`flagship_OfrepEvaluationSuccess.reason`; string, required) — Reason the evaluator selected this variation.
        - one of `"STATIC"`, `"TARGETING_MATCH"`, `"DEFAULT"`, `"DISABLED"`, `"SPLIT"`
      - `metadata` (`flagship_OfrepEvaluationSuccess.metadata`; map of any of, optional) — Key-value metadata associated with the flag. Returned only when the flag has metadata.
      - `value` (`flagship_OfrepEvaluationSuccess.value`; flagship\_JsonValue, optional)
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
      - `variant` (`flagship_OfrepEvaluationSuccess.variant`; string, optional) — Name of the variation that supplied the resolved value. Omitted when the flag is disabled.
    - `flagship_OfrepEvaluationFailure`
      - `errorCode` (`flagship_OfrepEvaluationFailure.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
        - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`
      - `errorDetails` (`flagship_OfrepEvaluationFailure.errorDetails`; string, optional) — Human-readable description of the failure.
      - `key` (`flagship_OfrepEvaluationFailure.key`; string, optional) — Key of the flag that failed. Omitted on request-level errors.
- `metadata` (`flagship_ofrep_evaluate_flags.response.200.metadata`; object, required)
  - `version` (`flagship_ofrep_evaluate_flags.response.200.metadata.version`; string, required) — Hash of the configuration used for this response.
    - pattern: `^[0-9a-f]{64}$`
- `eventStreams` (`flagship_ofrep_evaluate_flags.response.200.eventStreams`; array of object, optional) — Stream advertised when `Flagship-Event-Stream: sse` is requested and a ticket is available.
  - `inactivityDelaySec` (`flagship_ofrep_evaluate_flags.response.200.eventStreams.inactivityDelaySec`; integer, required)
    - minimum: `0`
  - `type` (`flagship_ofrep_evaluate_flags.response.200.eventStreams.type`; string, required)
    - one of `"sse"`
  - `url` (`flagship_ofrep_evaluate_flags.response.200.eventStreams.url`; string, required) — Single-use, ticket-authenticated SSE URL.
    - format: `uri`

### 304

Evaluated results have not changed.

Headers:

- `ETag` (`flagship_ofrep_evaluate_flags.response.304.header.ETag`; string, optional) — Strong entity tag over the evaluated results (not the config and context).

### 400

Malformed JSON, non-object body, invalid context, or invalid `flagConfigEtag`.

#### Example

```json
{
  "errorCode": "PROVIDER_NOT_READY",
  "errorDetails": "string",
  "key": "string"
}
```

- `errorCode` (`flagship_ofrep_evaluate_flags.response.400.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`
- `errorDetails` (`flagship_ofrep_evaluate_flags.response.400.errorDetails`; string, optional) — Human-readable description of the failure.
- `key` (`flagship_ofrep_evaluate_flags.response.400.key`; string, optional) — Key of the flag that failed. Omitted on request-level errors.

### 401

Unauthorized.

#### Example

```json
{
  "error": "string",
  "success": false
}
```

- `error` (`flagship_ofrep_evaluate_flags.response.401.error`; string, required)
- `success` (`flagship_ofrep_evaluate_flags.response.401.success`; boolean, required)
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

- `error` (`flagship_ofrep_evaluate_flags.response.403.error`; string, required)
- `success` (`flagship_ofrep_evaluate_flags.response.403.success`; boolean, required)
  - one of `false`

### 404

App not found.

#### Example

```json
{
  "errorCode": "PROVIDER_NOT_READY",
  "errorDetails": "string",
  "key": "string"
}
```

- `errorCode` (`flagship_ofrep_evaluate_flags.response.404.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`
- `errorDetails` (`flagship_ofrep_evaluate_flags.response.404.errorDetails`; string, optional) — Human-readable description of the failure.
- `key` (`flagship_ofrep_evaluate_flags.response.404.key`; string, optional) — Key of the flag that failed. Omitted on request-level errors.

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

- `errorCode` (`flagship_ofrep_evaluate_flags.response.413.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`
- `errorDetails` (`flagship_ofrep_evaluate_flags.response.413.errorDetails`; string, optional) — Human-readable description of the failure.
- `key` (`flagship_ofrep_evaluate_flags.response.413.key`; string, optional) — Key of the flag that failed. Omitted on request-level errors.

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

- `errorCode` (`flagship_ofrep_evaluate_flags.response.500.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`
- `errorDetails` (`flagship_ofrep_evaluate_flags.response.500.errorDetails`; string, optional) — Human-readable description of the failure.
- `key` (`flagship_ofrep_evaluate_flags.response.500.key`; string, optional) — Key of the flag that failed. Omitted on request-level errors.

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

- `errorCode` (`flagship_ofrep_evaluate_flags.response.503.errorCode`; string, required) — OpenFeature error code for the failed evaluation.
  - one of `"PROVIDER_NOT_READY"`, `"FLAG_NOT_FOUND"`, `"PARSE_ERROR"`, `"TYPE_MISMATCH"`, `"TARGETING_KEY_MISSING"`, `"INVALID_CONTEXT"`, `"GENERAL"`
- `errorDetails` (`flagship_ofrep_evaluate_flags.response.503.errorDetails`; string, optional) — Human-readable description of the failure.
- `key` (`flagship_ofrep_evaluate_flags.response.503.key`; string, optional) — Key of the flag that failed. Omitted on request-level errors.


Source: https://docs.cf-api-docs.workers.dev/api/flagship/apps/ofrep/methods/evaluate-all/index.md
