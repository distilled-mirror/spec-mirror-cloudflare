---
title: "Get sending limits"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get sending limits

Path: API Reference › Email Sending › Limits

`GET /accounts/{account_id}/email/sending/limits`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email/sending/limits`

Returns the current daily sending quota for the account and, when a quota is resolved, the account's current usage against it. Quota is null when not yet available; usage is null when there is no resolved quota or usage is temporarily unavailable.

Accepted token permissions (at least one required): `Email Sending Write`, `Email Sending Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email-sending-get-sending-limits.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf email-sending limits get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email/sending/limits \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get sending limits response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "quota": {
      "unit": "day",
      "value": 1000
    },
    "recipient_mode": "verified_only",
    "usage": {
      "over_quota": false,
      "resets_at": "2026-07-08T00:00:00Z",
      "sent": 42
    }
  }
}
```

- `errors` (`email-sending-get-sending-limits.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-get-sending-limits.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-get-sending-limits.response.200.errors.message`; string, required)
  - `documentation_url` (`email-sending-get-sending-limits.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-sending-get-sending-limits.response.200.errors.source`; object, optional)
    - `pointer` (`email-sending-get-sending-limits.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-sending-get-sending-limits.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-get-sending-limits.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-get-sending-limits.response.200.messages.message`; string, required)
  - `documentation_url` (`email-sending-get-sending-limits.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-sending-get-sending-limits.response.200.messages.source`; object, optional)
    - `pointer` (`email-sending-get-sending-limits.response.200.messages.source.pointer`; string, optional)
- `success` (`email-sending-get-sending-limits.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email-sending-get-sending-limits.response.200.result`; object, optional)
  - `quota` (`email-sending-get-sending-limits.response.200.result.quota`; object, optional, nullable) — The resolved daily sending quota for the account. Null when the quota is not yet available.
    - `unit` (`email-sending-get-sending-limits.response.200.result.quota.unit`; string, optional) — The time period for the quota.
      - one of `"day"`, `"hour"` · example: `"day"`
    - `value` (`email-sending-get-sending-limits.response.200.result.quota.value`; integer, optional) — The quota limit.
      - example: `1000`
  - `recipient_mode` (`email-sending-get-sending-limits.response.200.result.recipient_mode`; string, optional) — Which recipients the account can send to, derived from the account's Email Sending entitlement. arbitrary: any recipient. verified_only: only the account's verified destination addresses.
    - one of `"arbitrary"`, `"verified_only"` · example: `"verified_only"`
  - `usage` (`email-sending-get-sending-limits.response.200.result.usage`; object, optional, nullable) — The account's current daily sending usage. Null when there is no resolved quota or usage is temporarily unavailable.
    - `over_quota` (`email-sending-get-sending-limits.response.200.result.usage.over_quota`; boolean, optional) — Whether the account has exceeded its daily sending quota.
      - example: `false`
    - `resets_at` (`email-sending-get-sending-limits.response.200.result.usage.resets_at`; string, optional, nullable) — When the current daily quota window resets. Null when there is no active window.
      - format: `date-time` · example: `"2026-07-08T00:00:00Z"`
    - `sent` (`email-sending-get-sending-limits.response.200.result.usage.sent`; integer, optional) — Emails sent against the daily quota in the current window.
      - example: `42`

### 403

Authentication error or missing email sending read permission.


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/limits/methods/get/index.md
