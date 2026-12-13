---
title: "Create Zero Trust list from CSV"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Zero Trust list from CSV

Path: API Reference › Zero Trust › Gateway › Lists

`POST /accounts/{account_id}/gateway/lists/upload`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/lists/upload`

Create a new Zero Trust list by uploading a CSV file. The file must be `text/csv` or `text/plain` and cannot exceed 2 MB. The operation is processed asynchronously. Use the returned operation ID to poll for status.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-lists-create-zero-trust-list-from-csv.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body (multipart/form-data)

_Required._

- `file` (`zero-trust-lists-create-zero-trust-list-from-csv.file`; string, required) — The CSV file containing list items. Must be `text/csv` or `text/plain` and cannot exceed 2 MB.
  - format: `binary`

## Example request

```text
{
  "file": "<file>"
}
```

## Responses

### 200

Create Zero Trust list from CSV response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2014-01-01T05:20:00.12345Z",
    "data": {
      "description": "The serial numbers for administrators",
      "list_type": "SERIAL",
      "name": "Admin Serial Numbers"
    },
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "operation_type": "create_list",
    "processing_error": "string",
    "result": "string",
    "status": "pending",
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.errors.message`; string, required)
- `messages` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.messages.message`; string, required)
- `success` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.result`; object, optional)
  - `created_at` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `data` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.result.data`; object, optional)
    - `description` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.result.data.description`; string, optional) — Provide the list description.
      - example: `"The serial numbers for administrators"`
    - `list_type` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.result.data.list_type`; string, optional) — Specify the list type.
      - one of `"SERIAL"`, `"URL"`, `"DOMAIN"`, `"EMAIL"`, `"IP"`, `"CATEGORY"`, `"LOCATION"`, `"DEVICE"`, `"AAGUID"` · example: `"SERIAL"`
    - `name` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.result.data.name`; string, optional) — Specify the list name.
      - example: `"Admin Serial Numbers"`
  - `id` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.result.id`; string, optional) — Identify the API resource with a UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `operation_type` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.result.operation_type`; string, optional) — The type of operation.
    - one of `"create_list"` · example: `"create_list"`
  - `processing_error` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.result.processing_error`; string, optional, nullable) — A human-readable error message if the operation failed. Only present when the operation status is `failed`.
  - `result` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.result.result`; string, optional, nullable) — The result of the operation. Only present when the operation has completed successfully.
  - `status` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.result.status`; string, optional) — The status of the operation.
    - one of `"pending"`, `"active"`, `"failed"`, `"complete"` · example: `"pending"`
  - `updated_at` (`zero-trust-lists-create-zero-trust-list-from-csv.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Create Zero Trust list from CSV response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`zero-trust-lists-create-zero-trust-list-from-csv.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-lists-create-zero-trust-list-from-csv.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-lists-create-zero-trust-list-from-csv.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-lists-create-zero-trust-list-from-csv.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-lists-create-zero-trust-list-from-csv.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-lists-create-zero-trust-list-from-csv.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/lists/methods/upload/index.md
