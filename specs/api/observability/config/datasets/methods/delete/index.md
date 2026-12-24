---
title: "Delete dataset observability config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete dataset observability config

Path: API Reference › Observability › Config › Datasets

`DELETE /accounts/{account_id}/observability/config/datasets/{dataset}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/observability/config/datasets/{dataset}`

Remove one dataset's observability config, which turns it off for every resource.

Accepted token permissions (at least one required): `Observability Write`, `Workers Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`observability.config.datasets.delete.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dataset` (`observability.config.datasets.delete.path.dataset`; string, required) — The dataset name, as listed by the datasets endpoint.
  - maxLength: `64` · minLength: `1`

## Code samples

### cf CLI

```cf
cf o11y config datasets delete <dataset>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/observability/config/datasets/$DATASET \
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
  "result": {},
  "success": true
}
```

- `errors` (`observability.config.datasets.delete.response.200.errors`; array of object, required)
  - `message` (`observability.config.datasets.delete.response.200.errors.message`; string, required)
- `messages` (`observability.config.datasets.delete.response.200.messages`; array of object, required)
  - `message` (`observability.config.datasets.delete.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`observability.config.datasets.delete.response.200.result`; object, required, nullable)
- `success` (`observability.config.datasets.delete.response.200.success`; boolean, required)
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

- `errors` (`observability.config.datasets.delete.response.400.errors`; array of object, required)
  - `message` (`observability.config.datasets.delete.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`observability.config.datasets.delete.response.400.errors.detail`; string, optional)
- `messages` (`observability.config.datasets.delete.response.400.messages`; array of object, required)
  - `message` (`observability.config.datasets.delete.response.400.messages.message`; string, required)
- `success` (`observability.config.datasets.delete.response.400.success`; boolean, required)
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

- `errors` (`observability.config.datasets.delete.response.401.errors`; array of object, required)
  - `message` (`observability.config.datasets.delete.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`observability.config.datasets.delete.response.401.errors.detail`; string, optional)
- `messages` (`observability.config.datasets.delete.response.401.messages`; array of object, required)
  - `message` (`observability.config.datasets.delete.response.401.messages.message`; string, required)
- `success` (`observability.config.datasets.delete.response.401.success`; boolean, required)
  - one of `false`

### 403

Forbidden

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Forbidden"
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

- `errors` (`observability.config.datasets.delete.response.403.errors`; array of object, required)
  - `message` (`observability.config.datasets.delete.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`observability.config.datasets.delete.response.403.errors.detail`; string, optional)
- `messages` (`observability.config.datasets.delete.response.403.messages`; array of object, required)
  - `message` (`observability.config.datasets.delete.response.403.messages.message`; string, required)
- `success` (`observability.config.datasets.delete.response.403.success`; boolean, required)
  - one of `false`

### 404

Not found

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Not found"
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

- `errors` (`observability.config.datasets.delete.response.404.errors`; array of object, required)
  - `message` (`observability.config.datasets.delete.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`observability.config.datasets.delete.response.404.errors.detail`; string, optional)
- `messages` (`observability.config.datasets.delete.response.404.messages`; array of object, required)
  - `message` (`observability.config.datasets.delete.response.404.messages.message`; string, required)
- `success` (`observability.config.datasets.delete.response.404.success`; boolean, required)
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

- `errors` (`observability.config.datasets.delete.response.500.errors`; array of object, required)
  - `message` (`observability.config.datasets.delete.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`observability.config.datasets.delete.response.500.errors.detail`; string, optional)
- `messages` (`observability.config.datasets.delete.response.500.messages`; array of object, required)
  - `message` (`observability.config.datasets.delete.response.500.messages.message`; string, required)
- `success` (`observability.config.datasets.delete.response.500.success`; boolean, required)
  - one of `false`

### 503

Service unavailable

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Service unavailable"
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

- `errors` (`observability.config.datasets.delete.response.503.errors`; array of object, required)
  - `message` (`observability.config.datasets.delete.response.503.errors.message`; string, required)
    - one of `"Service unavailable"`
  - `detail` (`observability.config.datasets.delete.response.503.errors.detail`; string, optional)
- `messages` (`observability.config.datasets.delete.response.503.messages`; array of object, required)
  - `message` (`observability.config.datasets.delete.response.503.messages.message`; string, required)
- `success` (`observability.config.datasets.delete.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/config/datasets/methods/delete/index.md
