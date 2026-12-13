---
title: "List notification history"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List notification history

Path: API Reference › Zero Trust › DEX › Notifications

`GET /accounts/{account_id}/dex/notifications`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/notifications`

Lists notification sendouts created for an account within the 31-day history retention period.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`list-dex-notifications.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Query parameters

- `page` (`list-dex-notifications.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`list-dex-notifications.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `50` · minimum: `1` · default: `10`
- `search` (`list-dex-notifications.query.search`; string, optional) — Filters notifications by title or message.
- `from` (`list-dex-notifications.query.from`; string, optional) — Earliest notification creation time to include.
  - format: `date-time` · example: `"2023-10-11T00:00:00Z"`
- `to` (`list-dex-notifications.query.to`; string, optional) — Latest notification creation time to include.
  - format: `date-time` · example: `"2023-10-11T00:00:00Z"`
- `scope` (`list-dex-notifications.query.scope`; string, optional) — Filters notifications by recipient scope.
  - one of `"account"`, `"device"`
- `status` (`list-dex-notifications.query.status`; string, optional) — Filters notifications by dispatch status, not device delivery outcome.
  - one of `"pending"`, `"sent"`, `"failed"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/notifications \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Notification history response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": {
    "notifications": [
      {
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
    ]
  }
}
```

- `errors` (`list-dex-notifications.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`list-dex-notifications.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`list-dex-notifications.response.200.errors.message`; string, required)
  - `documentation_url` (`list-dex-notifications.response.200.errors.documentation_url`; string, optional)
  - `source` (`list-dex-notifications.response.200.errors.source`; object, optional)
    - `pointer` (`list-dex-notifications.response.200.errors.source.pointer`; string, optional)
- `messages` (`list-dex-notifications.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`list-dex-notifications.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`list-dex-notifications.response.200.messages.message`; string, required)
  - `documentation_url` (`list-dex-notifications.response.200.messages.documentation_url`; string, optional)
  - `source` (`list-dex-notifications.response.200.messages.source`; object, optional)
    - `pointer` (`list-dex-notifications.response.200.messages.source.pointer`; string, optional)
- `success` (`list-dex-notifications.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`list-dex-notifications.response.200.result_info`; object, optional)
  - `count` (`list-dex-notifications.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`list-dex-notifications.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`list-dex-notifications.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`list-dex-notifications.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`list-dex-notifications.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`list-dex-notifications.response.200.result`; object, optional)
  - `notifications` (`list-dex-notifications.response.200.result.notifications`; array of object, required) — Notification sendouts ordered from newest to oldest.
    - `created_at` (`list-dex-notifications.response.200.result.notifications.created_at`; string, required) — Time at which the notification sendout was created.
      - format: `date-time` · example: `"2023-10-11T00:00:00Z"`
    - `id` (`list-dex-notifications.response.200.result.notifications.id`; string, required) — Unique identifier for the notification sendout.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `message` (`list-dex-notifications.response.200.result.notifications.message`; string, required) — Plain-text notification message.
    - `scope` (`list-dex-notifications.response.200.result.notifications.scope`; string, required) — Whether the notification was sent account-wide or to selected device registrations.
      - one of `"account"`, `"device"`
    - `status` (`list-dex-notifications.response.200.result.notifications.status`; string, required) — Dispatch status indicating whether the notification was accepted for delivery, not a device delivery outcome.
      - one of `"pending"`, `"sent"`, `"failed"`
    - `title` (`list-dex-notifications.response.200.result.notifications.title`; string, required) — Plain-text notification title.
    - `outcome_counts` (`list-dex-notifications.response.200.result.notifications.outcome_counts`; object, optional) — Exact delivery outcome counts.
      - `delivered` (`list-dex-notifications.response.200.result.notifications.outcome_counts.delivered`; integer, required) — Number of delivered outcomes.
        - format: `int64` · minimum: `0`
      - `expired` (`list-dex-notifications.response.200.result.notifications.outcome_counts.expired`; integer, required) — Number of expired outcomes.
        - format: `int64` · minimum: `0`
      - `failed` (`list-dex-notifications.response.200.result.notifications.outcome_counts.failed`; integer, required) — Number of failed outcomes.
        - format: `int64` · minimum: `0`
    - `recipient_count` (`list-dex-notifications.response.200.result.notifications.recipient_count`; integer, optional) — Number of targeted device registrations. Omitted for account-wide notifications.
      - maximum: `100` · minimum: `1`
    - `support_url` (`list-dex-notifications.response.200.result.notifications.support_url`; string, optional) — URL supplied to recipients for additional information.

### 4XX

Notification history failure response.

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

- `errors` (`list-dex-notifications.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`list-dex-notifications.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`list-dex-notifications.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`list-dex-notifications.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/notifications/methods/list/index.md
