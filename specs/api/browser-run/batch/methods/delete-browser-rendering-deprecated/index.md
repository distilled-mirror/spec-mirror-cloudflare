---
title: "Cancel a batch job."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Cancel a batch job.

> **Deprecated.**

Path: API Reference › Browser Run › Batch

`DELETE /accounts/{account_id}/browser-rendering/batch/{job_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/batch/{job_id}`

Cancels a running batch job and stops all queued tasks. Idempotent: cancelling an already-ended job returns 200 with its current status.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-delete_CancelBatch-browser-rendering-deprecated.path.account_id`; string, required) — Account ID.
- `job_id` (`brapi-delete_CancelBatch-browser-rendering-deprecated.path.job_id`; string, required) — The ID of the batch job to cancel.
  - minLength: `1`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/batch/$JOB_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Current state of the batch job after cancellation.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "id": "string",
    "status": "string"
  },
  "success": true
}
```

- `result` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.200.result`; object, required)
  - `id` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.200.result.id`; string, required) — Batch job ID.
  - `status` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.200.result.status`; string, required) — Current batch job status.
- `success` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.200.success`; boolean, required) — Response status.
- `errors` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.200.errors`; array of object, optional)
  - `code` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.200.errors.code`; number, required) — Error code.
  - `message` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.200.errors.message`; string, required) — Error message.

### 404

Batch job not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.404.success`; boolean, required) — Response status.
- `errors` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.404.errors`; array of object, optional)
  - `code` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.404.errors.code`; number, required) — Error code.
  - `message` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.404.errors.message`; string, required) — Error message.

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.500.errors`; array of object, optional)
  - `code` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-delete_CancelBatch-browser-rendering-deprecated.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/batch/methods/delete-browser-rendering-deprecated/index.md
