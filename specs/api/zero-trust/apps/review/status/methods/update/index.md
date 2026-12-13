---
title: "Update applications review statuses"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update applications review statuses

Path: API Reference › Zero Trust › Apps › Review › Status

`PUT /accounts/{account_id}/gateway/apps/review_status`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/apps/review_status`

Update the statuses of your applications.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-applications-review-status-update.path.account_id`; string, required) — Provide the identifier string.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `approved_apps` (`zero-trust-applications-review-status-update.approved_apps`; array of integer, required) — Contains the ids of the approved applications.
  - format: `int64`
- `in_review_apps` (`zero-trust-applications-review-status-update.in_review_apps`; array of integer, required) — Contains the ids of the applications in review.
  - format: `int64`
- `unapproved_apps` (`zero-trust-applications-review-status-update.unapproved_apps`; array of integer, required) — Contains the ids of the unapproved applications.
  - format: `int64`

## Example request

```json
{
  "approved_apps": [
    0
  ],
  "in_review_apps": [
    0
  ],
  "unapproved_apps": [
    0
  ]
}
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/apps/review_status \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"approved_apps":[0],"in_review_apps":[0],"unapproved_apps":[0]}'
```

## Responses

### 200

Update applications review status response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "approved_apps": [
      0
    ],
    "created_at": "2014-01-01T05:20:00.12345Z",
    "in_review_apps": [
      0
    ],
    "unapproved_apps": [
      0
    ],
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`zero-trust-applications-review-status-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-applications-review-status-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-applications-review-status-update.response.200.errors.message`; string, required)
- `messages` (`zero-trust-applications-review-status-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-applications-review-status-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-applications-review-status-update.response.200.messages.message`; string, required)
- `success` (`zero-trust-applications-review-status-update.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-applications-review-status-update.response.200.result`; object, optional)
  - `approved_apps` (`zero-trust-applications-review-status-update.response.200.result.approved_apps`; array of integer, optional) — Contains the ids of the approved applications.
    - format: `int64`
  - `created_at` (`zero-trust-applications-review-status-update.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `in_review_apps` (`zero-trust-applications-review-status-update.response.200.result.in_review_apps`; array of integer, optional) — Contains the ids of the applications in review.
    - format: `int64`
  - `unapproved_apps` (`zero-trust-applications-review-status-update.response.200.result.unapproved_apps`; array of integer, optional) — Contains the ids of the unapproved applications.
    - format: `int64`
  - `updated_at` (`zero-trust-applications-review-status-update.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Update applications review status failure response.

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

- `errors` (`zero-trust-applications-review-status-update.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-applications-review-status-update.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-applications-review-status-update.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-applications-review-status-update.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-applications-review-status-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-applications-review-status-update.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/apps/review/status/methods/update/index.md
