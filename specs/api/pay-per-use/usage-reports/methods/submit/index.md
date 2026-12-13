---
title: "Submit a participant usage report"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Submit a participant usage report

Path: API Reference › Pay Per Use › Usage Reports

`POST /accounts/{account_id}/pay-per-use/usage-reports`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pay-per-use/usage-reports`

Validates and submits a usage report for an active Pay Per Use participant. The complete report is rejected if any item is invalid.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`pay-per-use.submitUsageReport.path.account_id`; string, required) — Account identifier for the participant

## Request body (application/jsonl)

_Required._

Type: `string`

## Example request

```json
"string"
```

## Code samples

### cf CLI

```cf
cf pay-per-use usage-reports submit
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pay-per-use/usage-reports \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/jsonl' \
    --data-binary @request-body
```

## Responses

### 200

An identical usage report was already stored successfully

#### Example

```json
{
  "result": {
    "entry_count": 1,
    "sha256": "string",
    "submission_id": 1
  },
  "success": true
}
```

- `result` (`pay-per-use.submitUsageReport.response.200.result`; object, required)
  - `entry_count` (`pay-per-use.submitUsageReport.response.200.result.entry_count`; integer, required)
    - minimum: `1`
  - `sha256` (`pay-per-use.submitUsageReport.response.200.result.sha256`; string, required) — SHA-256 checksum of the exact submitted request body
    - pattern: `^[0-9a-f]{64}$`
  - `submission_id` (`pay-per-use.submitUsageReport.response.200.result.submission_id`; integer, required) — Monotonically increasing submission ID scoped to the participant account
    - format: `int64` · minimum: `1`
- `success` (`pay-per-use.submitUsageReport.response.200.success`; boolean, required)

### 201

Usage report stored successfully

#### Example

```json
{
  "result": {
    "entry_count": 1,
    "sha256": "string",
    "submission_id": 1
  },
  "success": true
}
```

- `result` (`pay-per-use.submitUsageReport.response.201.result`; object, required)
  - `entry_count` (`pay-per-use.submitUsageReport.response.201.result.entry_count`; integer, required)
    - minimum: `1`
  - `sha256` (`pay-per-use.submitUsageReport.response.201.result.sha256`; string, required) — SHA-256 checksum of the exact submitted request body
    - pattern: `^[0-9a-f]{64}$`
  - `submission_id` (`pay-per-use.submitUsageReport.response.201.result.submission_id`; integer, required) — Monotonically increasing submission ID scoped to the participant account
    - format: `int64` · minimum: `1`
- `success` (`pay-per-use.submitUsageReport.response.201.success`; boolean, required)

### 400

Malformed JSON request

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-use.submitUsageReport.response.400.errors`; array of object, optional)
  - `code` (`pay-per-use.submitUsageReport.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.submitUsageReport.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.submitUsageReport.response.400.errors.error`; string, optional)
  - `source` (`pay-per-use.submitUsageReport.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-use.submitUsageReport.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.submitUsageReport.response.400.result`; object, optional, nullable)
- `success` (`pay-per-use.submitUsageReport.response.400.success`; boolean, optional)

### 401

Invalid or insufficiently scoped API token

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-use.submitUsageReport.response.401.errors`; array of object, optional)
  - `code` (`pay-per-use.submitUsageReport.response.401.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.submitUsageReport.response.401.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.submitUsageReport.response.401.errors.error`; string, optional)
  - `source` (`pay-per-use.submitUsageReport.response.401.errors.source`; object, optional)
    - `pointer` (`pay-per-use.submitUsageReport.response.401.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.submitUsageReport.response.401.result`; object, optional, nullable)
- `success` (`pay-per-use.submitUsageReport.response.401.success`; boolean, optional)

### 403

Account is not eligible to submit participant usage reports

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-use.submitUsageReport.response.403.errors`; array of object, optional)
  - `code` (`pay-per-use.submitUsageReport.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.submitUsageReport.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.submitUsageReport.response.403.errors.error`; string, optional)
  - `source` (`pay-per-use.submitUsageReport.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-use.submitUsageReport.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.submitUsageReport.response.403.result`; object, optional, nullable)
- `success` (`pay-per-use.submitUsageReport.response.403.success`; boolean, optional)

### 413

Request exceeds the 100 MiB body limit or a JSONL entry exceeds the 32 KiB entry limit

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-use.submitUsageReport.response.413.errors`; array of object, optional)
  - `code` (`pay-per-use.submitUsageReport.response.413.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.submitUsageReport.response.413.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.submitUsageReport.response.413.errors.error`; string, optional)
  - `source` (`pay-per-use.submitUsageReport.response.413.errors.source`; object, optional)
    - `pointer` (`pay-per-use.submitUsageReport.response.413.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.submitUsageReport.response.413.result`; object, optional, nullable)
- `success` (`pay-per-use.submitUsageReport.response.413.success`; boolean, optional)

### 415

Content-Type is not application/jsonl

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-use.submitUsageReport.response.415.errors`; array of object, optional)
  - `code` (`pay-per-use.submitUsageReport.response.415.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.submitUsageReport.response.415.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.submitUsageReport.response.415.errors.error`; string, optional)
  - `source` (`pay-per-use.submitUsageReport.response.415.errors.source`; object, optional)
    - `pointer` (`pay-per-use.submitUsageReport.response.415.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.submitUsageReport.response.415.result`; object, optional, nullable)
- `success` (`pay-per-use.submitUsageReport.response.415.success`; boolean, optional)

### 422

One or more usage report items failed validation

#### Example

```json
{
  "result": {
    "entry_count": 0,
    "error": {
      "code": "string",
      "field": "string",
      "line": 1,
      "message": "string"
    }
  },
  "success": true
}
```

- `result` (`pay-per-use.submitUsageReport.response.422.result`; object, required)
  - `entry_count` (`pay-per-use.submitUsageReport.response.422.result.entry_count`; integer, required)
    - minimum: `0`
  - `error` (`pay-per-use.submitUsageReport.response.422.result.error`; object, required)
    - `code` (`pay-per-use.submitUsageReport.response.422.result.error.code`; string, required)
    - `message` (`pay-per-use.submitUsageReport.response.422.result.error.message`; string, required)
    - `field` (`pay-per-use.submitUsageReport.response.422.result.error.field`; string, optional)
    - `line` (`pay-per-use.submitUsageReport.response.422.result.error.line`; integer, optional)
      - minimum: `1`
- `success` (`pay-per-use.submitUsageReport.response.422.success`; boolean, required)

### 429

Too many concurrent usage report submissions

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-use.submitUsageReport.response.429.errors`; array of object, optional)
  - `code` (`pay-per-use.submitUsageReport.response.429.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.submitUsageReport.response.429.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.submitUsageReport.response.429.errors.error`; string, optional)
  - `source` (`pay-per-use.submitUsageReport.response.429.errors.source`; object, optional)
    - `pointer` (`pay-per-use.submitUsageReport.response.429.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.submitUsageReport.response.429.result`; object, optional, nullable)
- `success` (`pay-per-use.submitUsageReport.response.429.success`; boolean, optional)

### 500

Report storage or metadata finalization failed

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-use.submitUsageReport.response.500.errors`; array of object, optional)
  - `code` (`pay-per-use.submitUsageReport.response.500.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-use.submitUsageReport.response.500.errors.documentation_url`; string, optional)
  - `error` (`pay-per-use.submitUsageReport.response.500.errors.error`; string, optional)
  - `source` (`pay-per-use.submitUsageReport.response.500.errors.source`; object, optional)
    - `pointer` (`pay-per-use.submitUsageReport.response.500.errors.source.pointer`; string, optional)
- `result` (`pay-per-use.submitUsageReport.response.500.result`; object, optional, nullable)
- `success` (`pay-per-use.submitUsageReport.response.500.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/usage-reports/methods/submit/index.md
