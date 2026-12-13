---
title: "Zero Trust Gateway operation details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Zero Trust Gateway operation details

Path: API Reference › Zero Trust › Gateway › Operations

`GET /accounts/{account_id}/gateway/operations/{operation_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/operations/{operation_id}`

Fetch a single Zero Trust Gateway operation by its ID.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `operation_id` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.path.operation_id`; string, required) — Identify the API resource with a UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.path.account_id`; string, required) — Provide the identifier string.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/operations/$OPERATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Zero Trust Gateway operation details response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2014-01-01T05:20:00.12345Z",
    "data": {},
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "operation_type": "create_list",
    "processing_error": "string",
    "result": "string",
    "status": "pending",
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.result`; object, optional)
  - `created_at` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `data` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.result.data`; object, optional) — Provide metadata describing the resource the operation acts on. The fields present depend on the `operation_type`.
  - `id` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.result.id`; string, optional) — Identify the API resource with a UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `operation_type` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.result.operation_type`; string, optional) — The type of operation.
    - one of `"create_list"` · example: `"create_list"`
  - `processing_error` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.result.processing_error`; string, optional, nullable) — A human-readable error message if the operation failed. Only present when the operation status is `failed`.
  - `result` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.result.result`; string, optional, nullable) — The result of the operation. Only present when the operation has completed successfully.
  - `status` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.result.status`; string, optional) — The status of the operation.
    - one of `"pending"`, `"active"`, `"failed"`, `"complete"` · example: `"pending"`
  - `updated_at` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Zero Trust Gateway operation details response failure.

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

- `errors` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-operations-zero-trust-gateway-operation-details.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/operations/methods/get/index.md
