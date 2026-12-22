---
title: "Activate account wallets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Activate account wallets

Path: API Reference › Wallets › Activation

`POST /accounts/{account_id}/wallets/activation`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/wallets/activation`

Records acceptance of the wallets terms of service and enables wallets for the account. Only accounts approved for Monetization Gateway can activate wallets; any other account is forbidden.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`wallets-create-activation.path.account_id`; string, required) — The unique ID of the account.
  - pattern: `^[0-9a-f]{32}$` · example: `"abf9b32d38c5f572afde3336ec0ce302"`

## Request body

_Required._

- `accepted_terms_of_service` (`wallets-create-activation.accepted_terms_of_service`; boolean, required) — Confirms acceptance of the wallets terms of service.
  - one of `true`

## Example request

```json
{
  "accepted_terms_of_service": true
}
```

## Code samples

### cf CLI

```cf
cf wallets activation create \
    --accepted-terms-of-service
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/wallets/activation \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"accepted_terms_of_service":true}'
```

## Responses

### 200

Wallets are enabled for the account.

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
    "enabled": true
  }
}
```

- `errors` (`wallets-create-activation.response.200.errors`; array of object, required)
  - `code` (`wallets-create-activation.response.200.errors.code`; integer, optional)
  - `message` (`wallets-create-activation.response.200.errors.message`; string, optional)
- `messages` (`wallets-create-activation.response.200.messages`; array of object, required)
  - `code` (`wallets-create-activation.response.200.messages.code`; integer, optional)
  - `message` (`wallets-create-activation.response.200.messages.message`; string, optional)
- `success` (`wallets-create-activation.response.200.success`; boolean, required)
  - one of `true`
- `result` (`wallets-create-activation.response.200.result`; object, required)
  - `enabled` (`wallets-create-activation.response.200.result.enabled`; boolean, required) — Wallets are enabled for the account.
    - one of `true`

### 403

The account is not approved for Monetization Gateway (code 10001).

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
  "result": null,
  "success": false
}
```

- `errors` (`wallets-create-activation.response.403.errors`; array of object, required)
  - `code` (`wallets-create-activation.response.403.errors.code`; integer, optional)
  - `message` (`wallets-create-activation.response.403.errors.message`; string, optional)
- `messages` (`wallets-create-activation.response.403.messages`; array of object, required)
  - `code` (`wallets-create-activation.response.403.messages.code`; integer, optional)
  - `message` (`wallets-create-activation.response.403.messages.message`; string, optional)
- `result` (`wallets-create-activation.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`wallets-create-activation.response.403.success`; boolean, required)
  - one of `false`

### 503

The wallets entitlement could not be determined or granted (code 10022). Retry after the `Retry-After` interval.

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
  "result": null,
  "success": false
}
```

Headers:

- `Retry-After` (`wallets-create-activation.response.503.header.Retry-After`; integer, optional) — Seconds to wait before retrying.

Body:

- `errors` (`wallets-create-activation.response.503.errors`; array of object, required)
  - `code` (`wallets-create-activation.response.503.errors.code`; integer, optional)
  - `message` (`wallets-create-activation.response.503.errors.message`; string, optional)
- `messages` (`wallets-create-activation.response.503.messages`; array of object, required)
  - `code` (`wallets-create-activation.response.503.messages.code`; integer, optional)
  - `message` (`wallets-create-activation.response.503.messages.message`; string, optional)
- `result` (`wallets-create-activation.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`wallets-create-activation.response.503.success`; boolean, required)
  - one of `false`

### 4XX

Failure response.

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
  "result": null,
  "success": false
}
```

- `errors` (`wallets-create-activation.response.4XX.errors`; array of object, required)
  - `code` (`wallets-create-activation.response.4XX.errors.code`; integer, optional)
  - `message` (`wallets-create-activation.response.4XX.errors.message`; string, optional)
- `messages` (`wallets-create-activation.response.4XX.messages`; array of object, required)
  - `code` (`wallets-create-activation.response.4XX.messages.code`; integer, optional)
  - `message` (`wallets-create-activation.response.4XX.messages.message`; string, optional)
- `result` (`wallets-create-activation.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`wallets-create-activation.response.4XX.success`; boolean, required)
  - one of `false`

### 5XX

Payments-edge or Entitlements API dependency failure.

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
  "result": null,
  "success": false
}
```

- `errors` (`wallets-create-activation.response.5XX.errors`; array of object, required)
  - `code` (`wallets-create-activation.response.5XX.errors.code`; integer, optional)
  - `message` (`wallets-create-activation.response.5XX.errors.message`; string, optional)
- `messages` (`wallets-create-activation.response.5XX.messages`; array of object, required)
  - `code` (`wallets-create-activation.response.5XX.messages.code`; integer, optional)
  - `message` (`wallets-create-activation.response.5XX.messages.message`; string, optional)
- `result` (`wallets-create-activation.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`wallets-create-activation.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/wallets/activation/methods/create/index.md
