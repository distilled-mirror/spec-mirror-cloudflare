---
title: "Upsert Metrics Exports"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upsert Metrics Exports

Path: API Reference › Observability › Metrics Export

`POST /accounts/{account_id}/workers/observability/metricsexport`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/metricsexport`

Create or replace resources configured for Workers Observability metrics export.

Accepted token permissions (at least one required): `Observability Write`, `Workers Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`metricsExport.upsert.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `requester` (`metricsExport.upsert.requester`; object, required)
  - `requesterId` (`metricsExport.upsert.requester.requesterId`; string, required)
    - minLength: `1`
  - `requesterType` (`metricsExport.upsert.requester.requesterType`; string, required)
    - one of `"workers"`
- `resources` (`metricsExport.upsert.resources`; array of object, required)
  - `destinations` (`metricsExport.upsert.resources.destinations`; array of string, required)
    - minLength: `1`
  - `resourceId` (`metricsExport.upsert.resources.resourceId`; string, required)
    - minLength: `1`
  - `resourceType` (`metricsExport.upsert.resources.resourceType`; string, required)
    - one of `"workers"`, `"d1"`, `"r2"`, `"containers"`

## Example request

```json
{
  "requester": {
    "requesterId": "string",
    "requesterType": "workers"
  },
  "resources": [
    {
      "destinations": [
        "string"
      ],
      "resourceId": "string",
      "resourceType": "workers"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf o11y metrics-export upsert \
    --requester-requester-id <requester-requester-id> \
    --requester-requester-type <requester-requester-type> \
    --resources <resources>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/metricsexport \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"requester":{"requesterId":"<requesterId>","requesterType":"workers"},"resources":[{"destinations":["<value>"],"resourceId":"<resourceId>","resourceType":"workers"}]}'
```

## Responses

### 201

Resource created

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
      "message": "Resource created"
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

- `errors` (`metricsExport.upsert.response.201.errors`; array of object, required)
  - `message` (`metricsExport.upsert.response.201.errors.message`; string, required)
- `messages` (`metricsExport.upsert.response.201.messages`; array of object, required)
  - `message` (`metricsExport.upsert.response.201.messages.message`; string, required)
    - one of `"Resource created"`
- `result` (`metricsExport.upsert.response.201.result`; array of object, required)
  - `createdAt` (`metricsExport.upsert.response.201.result.createdAt`; string, required)
  - `destinations` (`metricsExport.upsert.response.201.result.destinations`; array of string, required)
    - minLength: `1`
  - `resourceId` (`metricsExport.upsert.response.201.result.resourceId`; string, required)
    - minLength: `1`
  - `resourceType` (`metricsExport.upsert.response.201.result.resourceType`; string, required)
    - one of `"workers"`, `"d1"`, `"r2"`, `"containers"`
  - `updatedAt` (`metricsExport.upsert.response.201.result.updatedAt`; string, required)
- `success` (`metricsExport.upsert.response.201.success`; boolean, required)
  - one of `true`

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Bad Request"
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

- `errors` (`metricsExport.upsert.response.400.errors`; array of object, required)
  - `message` (`metricsExport.upsert.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`metricsExport.upsert.response.400.errors.detail`; string, optional)
- `messages` (`metricsExport.upsert.response.400.messages`; array of object, required)
  - `message` (`metricsExport.upsert.response.400.messages.message`; string, required)
- `success` (`metricsExport.upsert.response.400.success`; boolean, required)
  - one of `false`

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

- `errors` (`metricsExport.upsert.response.401.errors`; array of object, required)
  - `message` (`metricsExport.upsert.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`metricsExport.upsert.response.401.errors.detail`; string, optional)
- `messages` (`metricsExport.upsert.response.401.messages`; array of object, required)
  - `message` (`metricsExport.upsert.response.401.messages.message`; string, required)
- `success` (`metricsExport.upsert.response.401.success`; boolean, required)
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

- `errors` (`metricsExport.upsert.response.500.errors`; array of object, required)
  - `message` (`metricsExport.upsert.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`metricsExport.upsert.response.500.errors.detail`; string, optional)
- `messages` (`metricsExport.upsert.response.500.messages`; array of object, required)
  - `message` (`metricsExport.upsert.response.500.messages.message`; string, required)
- `success` (`metricsExport.upsert.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/metrics-export/methods/upsert/index.md
