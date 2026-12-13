---
title: "List Metrics Exports"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Metrics Exports

Path: API Reference › Observability › Metrics Export

`GET /accounts/{account_id}/workers/observability/metricsexport`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/metricsexport`

List resources configured for Workers Observability metrics export.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`metricsExport.list.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf o11y metrics-export list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/metricsexport \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful request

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
      "message": "Successful request"
    }
  ],
  "result": [
    {
      "createdAt": "string",
      "destinations": [
        "string"
      ],
      "resourceId": "string",
      "resourceType": "workers",
      "updatedAt": "string"
    }
  ],
  "success": true
}
```

- `errors` (`metricsExport.list.response.200.errors`; array of object, required)
  - `message` (`metricsExport.list.response.200.errors.message`; string, required)
- `messages` (`metricsExport.list.response.200.messages`; array of object, required)
  - `message` (`metricsExport.list.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`metricsExport.list.response.200.result`; array of object, required)
  - `createdAt` (`metricsExport.list.response.200.result.createdAt`; string, required)
  - `destinations` (`metricsExport.list.response.200.result.destinations`; array of string, required)
    - minLength: `1`
  - `resourceId` (`metricsExport.list.response.200.result.resourceId`; string, required)
    - minLength: `1`
  - `resourceType` (`metricsExport.list.response.200.result.resourceType`; string, required)
    - one of `"workers"`, `"d1"`, `"r2"`, `"containers"`
  - `updatedAt` (`metricsExport.list.response.200.result.updatedAt`; string, required)
- `success` (`metricsExport.list.response.200.success`; boolean, required)
  - one of `true`

### 401

Unauthorized

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Unauthorized"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`metricsExport.list.response.401.errors`; array of object, required)
  - `message` (`metricsExport.list.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`metricsExport.list.response.401.errors.detail`; string, optional)
- `messages` (`metricsExport.list.response.401.messages`; array of object, required)
  - `message` (`metricsExport.list.response.401.messages.message`; string, required)
- `success` (`metricsExport.list.response.401.success`; boolean, required)
  - one of `false`

### 500

Internal error

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Internal error"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`metricsExport.list.response.500.errors`; array of object, required)
  - `message` (`metricsExport.list.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`metricsExport.list.response.500.errors.detail`; string, optional)
- `messages` (`metricsExport.list.response.500.messages`; array of object, required)
  - `message` (`metricsExport.list.response.500.messages.message`; string, required)
- `success` (`metricsExport.list.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/metrics-export/methods/list/index.md
