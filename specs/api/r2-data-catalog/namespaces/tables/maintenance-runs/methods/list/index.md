---
title: "List table maintenance runs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List table maintenance runs

> **Deprecated.**

Path: API Reference › R2 Data Catalog › Namespaces › Tables › Maintenance Runs

`GET /accounts/{account_id}/r2-catalog/{bucket_name}/namespaces/{namespace}/tables/{table_name}/maintenance-runs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2-catalog/{bucket_name}/namespaces/{namespace}/tables/{table_name}/maintenance-runs`

Retrieves recent table maintenance runs for the current table.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`list-table-maintenance-runs.path.account_id`; string, required) — Use this to identify the account.
  - pattern: `^[a-fA-F0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
- `bucket_name` (`list-table-maintenance-runs.path.bucket_name`; string, required) — Specifies the R2 bucket name.
  - maxLength: `63` · minLength: `3` · pattern: `^[a-z0-9]([a-z0-9\-]*[a-z0-9])?$` · example: `"my-data-bucket"`
- `namespace` (`list-table-maintenance-runs.path.namespace`; string, required)
- `table_name` (`list-table-maintenance-runs.path.table_name`; string, required)

## Query parameters

- `page_size` (`list-table-maintenance-runs.query.page_size`; integer, optional)
  - maximum: `100` · minimum: `1`
- `page_token` (`list-table-maintenance-runs.query.page_token`; string, optional)

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2-catalog/$BUCKET_NAME/namespaces/$NAMESPACE/tables/$TABLE_NAME/maintenance-runs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Maintenance runs retrieved successfully.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true,
  "result": {
    "next_page_token": "string",
    "runs": [
      {
        "completed_at": "2019-08-24T14:15:22Z",
        "configuration_type": "compaction",
        "customer_message": "string",
        "duration_ms": 0,
        "operation_results": [
          {
            "duration_ms": 0,
            "error_code": 0,
            "metrics": {},
            "operation": "rewrite_manifests",
            "status": "succeeded"
          }
        ],
        "outcome": "string",
        "primary_error_code": 0,
        "request_id": "266ea41d-adf5-480b-af50-15b940c2b846",
        "run_id": 0,
        "started_at": "2019-08-24T14:15:22Z",
        "status": "running"
      }
    ]
  }
}
```

- `errors` (`list-table-maintenance-runs.response.200.errors`; array of object, required) — Contains errors if the API call was unsuccessful.
  - `code` (`list-table-maintenance-runs.response.200.errors.code`; integer, required) — Specifies the error code.
  - `message` (`list-table-maintenance-runs.response.200.errors.message`; string, required) — Describes the error.
- `messages` (`list-table-maintenance-runs.response.200.messages`; array of object, required) — Contains informational messages.
  - `code` (`list-table-maintenance-runs.response.200.messages.code`; integer, required) — Specifies the message code.
  - `message` (`list-table-maintenance-runs.response.200.messages.message`; string, required) — Contains the message text.
- `success` (`list-table-maintenance-runs.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`
- `result` (`list-table-maintenance-runs.response.200.result`; object, optional)
  - `next_page_token` (`list-table-maintenance-runs.response.200.result.next_page_token`; string, required, nullable)
  - `runs` (`list-table-maintenance-runs.response.200.result.runs`; array of object, required)
    - `configuration_type` (`list-table-maintenance-runs.response.200.result.runs.configuration_type`; string, required)
      - one of `"compaction"`, `"snapshot_expiration"`
    - `operation_results` (`list-table-maintenance-runs.response.200.result.runs.operation_results`; array of object, required)
      - `duration_ms` (`list-table-maintenance-runs.response.200.result.runs.operation_results.duration_ms`; integer, required)
        - format: `int64`
      - `operation` (`list-table-maintenance-runs.response.200.result.runs.operation_results.operation`; string, required)
        - one of `"rewrite_manifests"`, `"compaction"`, `"snapshot_expiration"`
      - `status` (`list-table-maintenance-runs.response.200.result.runs.operation_results.status`; string, required)
        - one of `"succeeded"`, `"failed"`, `"skipped"`, `"not_run"`
      - `error_code` (`list-table-maintenance-runs.response.200.result.runs.operation_results.error_code`; integer, optional, nullable)
        - format: `int32`
      - `metrics` (`list-table-maintenance-runs.response.200.result.runs.operation_results.metrics`; object, optional, nullable)
    - `run_id` (`list-table-maintenance-runs.response.200.result.runs.run_id`; integer, required)
      - format: `int64`
    - `started_at` (`list-table-maintenance-runs.response.200.result.runs.started_at`; string, required)
      - format: `date-time`
    - `status` (`list-table-maintenance-runs.response.200.result.runs.status`; string, required)
      - one of `"running"`, `"succeeded"`, `"failed"`, `"interrupted"`, `"timed_out"`, `"cancelled"`
    - `completed_at` (`list-table-maintenance-runs.response.200.result.runs.completed_at`; string, optional, nullable)
      - format: `date-time`
    - `customer_message` (`list-table-maintenance-runs.response.200.result.runs.customer_message`; string, optional, nullable)
    - `duration_ms` (`list-table-maintenance-runs.response.200.result.runs.duration_ms`; integer, optional, nullable)
      - format: `int64`
    - `outcome` (`list-table-maintenance-runs.response.200.result.runs.outcome`; string, optional, nullable)
    - `primary_error_code` (`list-table-maintenance-runs.response.200.result.runs.primary_error_code`; integer, optional, nullable)
      - format: `int32`
    - `request_id` (`list-table-maintenance-runs.response.200.result.runs.request_id`; string, optional, nullable) — The request ID supplied when this run was queued via the manual queue endpoint, so customers can locate their manually-triggered run in this history listing. Absent for runs picked up by normal polling.
      - format: `uuid`

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`list-table-maintenance-runs.response.400.errors`; array of object, optional)
  - `code` (`list-table-maintenance-runs.response.400.errors.code`; integer, optional)
  - `message` (`list-table-maintenance-runs.response.400.errors.message`; string, optional)
- `messages` (`list-table-maintenance-runs.response.400.messages`; array of object, optional)
- `success` (`list-table-maintenance-runs.response.400.success`; boolean, optional)
  - one of `false`

### 401

Authentication failed.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`list-table-maintenance-runs.response.401.errors`; array of object, optional)
  - `code` (`list-table-maintenance-runs.response.401.errors.code`; integer, optional)
  - `message` (`list-table-maintenance-runs.response.401.errors.message`; string, optional)
- `messages` (`list-table-maintenance-runs.response.401.messages`; array of object, optional)
- `success` (`list-table-maintenance-runs.response.401.success`; boolean, optional)
  - one of `false`

### 403

Forbidden.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`list-table-maintenance-runs.response.403.errors`; array of object, optional)
  - `code` (`list-table-maintenance-runs.response.403.errors.code`; integer, optional)
  - `message` (`list-table-maintenance-runs.response.403.errors.message`; string, optional)
- `messages` (`list-table-maintenance-runs.response.403.messages`; array of object, optional)
- `success` (`list-table-maintenance-runs.response.403.success`; boolean, optional)
  - one of `false`

### 404

Table not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`list-table-maintenance-runs.response.404.errors`; array of object, optional)
  - `code` (`list-table-maintenance-runs.response.404.errors.code`; integer, optional)
  - `message` (`list-table-maintenance-runs.response.404.errors.message`; string, optional)
- `messages` (`list-table-maintenance-runs.response.404.messages`; array of object, optional)
- `success` (`list-table-maintenance-runs.response.404.success`; boolean, optional)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2-data-catalog/namespaces/tables/maintenance-runs/methods/list/index.md
