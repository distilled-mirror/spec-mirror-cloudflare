---
title: "Get flag definitions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get flag definitions

Path: API Reference › Flagship › Apps › Definitions

`GET /accounts/{account_id}/flagship/apps/{app_id}/definitions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/flagship/apps/{app_id}/definitions`

Returns an app's evaluation-only flag definitions for SDKs that evaluate locally. Send the returned `ETag` in `If-None-Match` to avoid downloading unchanged definitions.

Accepted token permissions (at least one required): `Flagship Read`, `Flagship Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`flagship_get_definitions.path.account_id`; string, required) — Cloudflare account ID that owns the Flagship app.
- `app_id` (`flagship_get_definitions.path.app_id`; string, required) — Flagship app ID returned when the app was created.

## Header parameters

- `If-None-Match` (`flagship_get_definitions.header.If-None-Match`; string, optional) — Previously returned ETag, or `*`.

## Code samples

### cf CLI

```cf
cf flagship apps definitions get <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/flagship/apps/$APP_ID/definitions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Evaluation-only flag definitions.

#### Example

```json
{
  "flags": {
    "property1": {
      "default_variation": "string",
      "enabled": true,
      "key": "string",
      "metadata": {
        "property1": true,
        "property2": true
      },
      "rules": [
        {
          "conditions": [
            {
              "attribute": "string",
              "operator": "equals",
              "value": "string"
            }
          ],
          "rollout": {
            "attribute": "string",
            "percentage": 100
          },
          "serve_variation": "string"
        }
      ],
      "variations": {
        "property1": "string",
        "property2": "string"
      }
    },
    "property2": {
      "default_variation": "string",
      "enabled": true,
      "key": "string",
      "metadata": {
        "property1": true,
        "property2": true
      },
      "rules": [
        {
          "conditions": [
            {
              "attribute": "string",
              "operator": "equals",
              "value": "string"
            }
          ],
          "rollout": {
            "attribute": "string",
            "percentage": 100
          },
          "serve_variation": "string"
        }
      ],
      "variations": {
        "property1": "string",
        "property2": "string"
      }
    }
  }
}
```

- `flags` (`flagship_get_definitions.response.200.flags`; map of object, required)

### 304

Definitions have not changed.

### 401

Unauthorized.

#### Example

```json
{
  "error": "string",
  "success": false
}
```

- `error` (`flagship_get_definitions.response.401.error`; string, required)
- `success` (`flagship_get_definitions.response.401.success`; boolean, required)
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

- `error` (`flagship_get_definitions.response.403.error`; string, required)
- `success` (`flagship_get_definitions.response.403.success`; boolean, required)
  - one of `false`

### 404

App not found.

#### Example

```json
{
  "error": "string",
  "success": false
}
```

- `error` (`flagship_get_definitions.response.404.error`; string, required)
- `success` (`flagship_get_definitions.response.404.success`; boolean, required)
  - one of `false`

### 500

Definitions error.

#### Example

```json
{
  "error": "string",
  "success": false
}
```

- `error` (`flagship_get_definitions.response.500.error`; string, required)
- `success` (`flagship_get_definitions.response.500.success`; boolean, required)
  - one of `false`

### 503

Flag store temporarily unavailable.

#### Example

```json
{
  "error": "string",
  "success": false
}
```

- `error` (`flagship_get_definitions.response.503.error`; string, required)
- `success` (`flagship_get_definitions.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/flagship/apps/definitions/methods/get/index.md
