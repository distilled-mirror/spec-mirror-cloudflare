---
title: "Check account or zone monetization eligibility"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Check account or zone monetization eligibility

Path: API Reference › Monetization › Account Eligibility

`POST /{account_or_zone}/{account_or_zone_id}/monetization`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/monetization`

Checks the account or zone for Monetization Gateway eligibility and returns its pending, approved, or rejected decision.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`monetization-check-account-eligibility.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`monetization-check-account-eligibility.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - pattern: `^[0-9a-f]{32}$` · example: `"abf9b32d38c5f572afde3336ec0ce302"`

## Request body

_Required._

- `acceptedTermsOfService` (`monetization-check-account-eligibility.acceptedTermsOfService`; boolean, required) — Confirms acceptance of the Monetization Gateway terms of service.
  - one of `true`

## Example request

```json
{
  "acceptedTermsOfService": true
}
```

## Code samples

### cf CLI

```cf
cf monetization account-eligibility check \
    --accepted-terms-of-service
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/monetization \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"acceptedTermsOfService":true}'
```

## Responses

### 200

account or zone eligibility decision.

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
    "reasons": [
      "string"
    ],
    "status": "pending"
  }
}
```

- `errors` (`monetization-check-account-eligibility.response.200.errors`; array of object, required)
  - `code` (`monetization-check-account-eligibility.response.200.errors.code`; integer, optional)
  - `message` (`monetization-check-account-eligibility.response.200.errors.message`; string, optional)
- `messages` (`monetization-check-account-eligibility.response.200.messages`; array of object, required)
  - `code` (`monetization-check-account-eligibility.response.200.messages.code`; integer, optional)
  - `message` (`monetization-check-account-eligibility.response.200.messages.message`; string, optional)
- `success` (`monetization-check-account-eligibility.response.200.success`; boolean, required)
  - one of `true`
- `result` (`monetization-check-account-eligibility.response.200.result`; object, required)
  - `status` (`monetization-check-account-eligibility.response.200.result.status`; string, required) — Current monetization eligibility decision.
    - one of `"pending"`, `"approved"`, `"rejected"`
  - `reasons` (`monetization-check-account-eligibility.response.200.result.reasons`; array of string, optional) — Public, human-readable reasons for a rejected decision, when available.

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

- `errors` (`monetization-check-account-eligibility.response.4XX.errors`; array of object, required)
  - `code` (`monetization-check-account-eligibility.response.4XX.errors.code`; integer, optional)
  - `message` (`monetization-check-account-eligibility.response.4XX.errors.message`; string, optional)
- `messages` (`monetization-check-account-eligibility.response.4XX.messages`; array of object, required)
  - `code` (`monetization-check-account-eligibility.response.4XX.messages.code`; integer, optional)
  - `message` (`monetization-check-account-eligibility.response.4XX.messages.message`; string, optional)
- `result` (`monetization-check-account-eligibility.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`monetization-check-account-eligibility.response.4XX.success`; boolean, required)
  - one of `false`

### 5XX

Payments-edge dependency failure.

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

- `errors` (`monetization-check-account-eligibility.response.5XX.errors`; array of object, required)
  - `code` (`monetization-check-account-eligibility.response.5XX.errors.code`; integer, optional)
  - `message` (`monetization-check-account-eligibility.response.5XX.errors.message`; string, optional)
- `messages` (`monetization-check-account-eligibility.response.5XX.messages`; array of object, required)
  - `code` (`monetization-check-account-eligibility.response.5XX.messages.code`; integer, optional)
  - `message` (`monetization-check-account-eligibility.response.5XX.messages.message`; string, optional)
- `result` (`monetization-check-account-eligibility.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`monetization-check-account-eligibility.response.5XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/monetization/account-eligibility/methods/check/index.md
