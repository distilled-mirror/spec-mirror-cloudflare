---
title: "Create a notification"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a notification

Path: API Reference › Zero Trust › DEX › Notifications

`POST /accounts/{account_id}/dex/notifications`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/notifications`

Creates an account-wide notification or a notification for selected device registrations.

Accepted token permissions (at least one required): `Cloudflare DEX Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`create-dex-notification.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Request body

_Required._

- `message` (`create-dex-notification.message`; string, required) — Plain-text notification message.
  - maxLength: `500` · minLength: `1`
- `title` (`create-dex-notification.title`; string, required) — Plain-text notification title.
  - maxLength: `100` · minLength: `1`
- `registration_ids` (`create-dex-notification.registration_ids`; array of string, optional) — Device registration IDs to notify. Omit to send an account-wide notification.
  - maxLength: `36`
- `support_url` (`create-dex-notification.support_url`; string, optional) — URL supplied to recipients for additional information. Required when registration_ids is set.

## Example request

```json
{
  "message": "string",
  "registration_ids": [
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  ],
  "support_url": "string",
  "title": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/notifications \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"message":"<message>","title":"<title>"}'
```

## Responses

### 201

Notification created.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2023-10-11T00:00:00Z",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "message": "string",
    "outcome_counts": {
      "delivered": 0,
      "expired": 0,
      "failed": 0
    },
    "recipient_count": 1,
    "scope": "account",
    "status": "pending",
    "support_url": "string",
    "title": "string"
  }
}
```

- `errors` (`create-dex-notification.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`create-dex-notification.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`create-dex-notification.response.201.errors.message`; string, required)
  - `documentation_url` (`create-dex-notification.response.201.errors.documentation_url`; string, optional)
  - `source` (`create-dex-notification.response.201.errors.source`; object, optional)
    - `pointer` (`create-dex-notification.response.201.errors.source.pointer`; string, optional)
- `messages` (`create-dex-notification.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`create-dex-notification.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`create-dex-notification.response.201.messages.message`; string, required)
  - `documentation_url` (`create-dex-notification.response.201.messages.documentation_url`; string, optional)
  - `source` (`create-dex-notification.response.201.messages.source`; object, optional)
    - `pointer` (`create-dex-notification.response.201.messages.source.pointer`; string, optional)
- `success` (`create-dex-notification.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`create-dex-notification.response.201.result`; object, optional)
  - `created_at` (`create-dex-notification.response.201.result.created_at`; string, required) — Time at which the notification sendout was created.
    - format: `date-time` · example: `"2023-10-11T00:00:00Z"`
  - `id` (`create-dex-notification.response.201.result.id`; string, required) — Unique identifier for the notification sendout.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `message` (`create-dex-notification.response.201.result.message`; string, required) — Plain-text notification message.
  - `scope` (`create-dex-notification.response.201.result.scope`; string, required) — Whether the notification was sent account-wide or to selected device registrations.
    - one of `"account"`, `"device"`
  - `status` (`create-dex-notification.response.201.result.status`; string, required) — Dispatch status indicating whether the notification was accepted for delivery, not a device delivery outcome.
    - one of `"pending"`, `"sent"`, `"failed"`
  - `title` (`create-dex-notification.response.201.result.title`; string, required) — Plain-text notification title.
  - `outcome_counts` (`create-dex-notification.response.201.result.outcome_counts`; object, optional) — Exact delivery outcome counts.
    - `delivered` (`create-dex-notification.response.201.result.outcome_counts.delivered`; integer, required) — Number of delivered outcomes.
      - format: `int64` · minimum: `0`
    - `expired` (`create-dex-notification.response.201.result.outcome_counts.expired`; integer, required) — Number of expired outcomes.
      - format: `int64` · minimum: `0`
    - `failed` (`create-dex-notification.response.201.result.outcome_counts.failed`; integer, required) — Number of failed outcomes.
      - format: `int64` · minimum: `0`
  - `recipient_count` (`create-dex-notification.response.201.result.recipient_count`; integer, optional) — Number of targeted device registrations. Omitted for account-wide notifications.
    - maximum: `100` · minimum: `1`
  - `support_url` (`create-dex-notification.response.201.result.support_url`; string, optional) — URL supplied to recipients for additional information.

### 4XX

Notification creation failure response.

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

- `errors` (`create-dex-notification.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`create-dex-notification.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`create-dex-notification.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`create-dex-notification.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/notifications/methods/create/index.md
