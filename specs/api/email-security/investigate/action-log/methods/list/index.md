---
title: "List post-delivery actions for a message"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List post-delivery actions for a message

Path: API Reference › Email Security › Investigate › Action Log

`GET /accounts/{account_id}/email-security/investigate/{investigate_id}/action_log`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/investigate/{investigate_id}/action_log`

Returns the list of post-delivery actions (moves, quarantine releases, previews, etc.) that have been applied to a specific email message.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_get_message_action_log.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `investigate_id` (`email_security_get_message_action_log.path.investigate_id`; string, required) — Unique identifier for a message retrieved from investigation.
  - example: `"4Njp3P0STMz2c02Q-2024-01-05T10:00:00-12345678"`

## Query parameters

- `page` (`email_security_get_message_action_log.query.page`; integer, optional) — Current page within paginated list of results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`email_security_get_message_action_log.query.per_page`; integer, optional) — The number of results per page. Maximum value is 1000.
  - maximum: `1000` · minimum: `1` · default: `20` · example: `20`

## Code samples

### cf CLI

```cf
cf email-security investigate action-log list \
    --investigate-id <investigate-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/investigate/$INVESTIGATE_ID/action_log \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Action log for the email.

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
    "total_count": 2000
  },
  "result": [
    {
      "completed_at": "2019-08-24T14:15:22Z",
      "operation": "PREVIEW",
      "properties": {
        "folder": "string",
        "requested_by": "string",
        "requested_disposition": "string",
        "service": "string",
        "submission_id": "string",
        "submission_type": "string"
      },
      "started_at": "2019-08-24T14:15:22Z",
      "status": "string",
      "success": true
    }
  ]
}
```

- `errors` (`email_security_get_message_action_log.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_message_action_log.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_message_action_log.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_get_message_action_log.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_get_message_action_log.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_get_message_action_log.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_get_message_action_log.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_message_action_log.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_message_action_log.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_get_message_action_log.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_get_message_action_log.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_get_message_action_log.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_get_message_action_log.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_get_message_action_log.response.200.result`; array of object, required)
  - `operation` (`email_security_get_message_action_log.response.200.result.operation`; string, required)
    - one of `"PREVIEW"`, `"QUARANTINE_RELEASE"`, `"SUBMISSION"`, `"MOVE"`
  - `completed_at` (`email_security_get_message_action_log.response.200.result.completed_at`; string, optional, nullable) — Timestamp when the action completed.
    - format: `date-time`
  - `properties` (`email_security_get_message_action_log.response.200.result.properties`; object, optional, nullable)
    - `folder` (`email_security_get_message_action_log.response.200.result.properties.folder`; string, optional, nullable)
    - `requested_by` (`email_security_get_message_action_log.response.200.result.properties.requested_by`; string, optional, nullable)
    - `requested_disposition` (`email_security_get_message_action_log.response.200.result.properties.requested_disposition`; string, optional, nullable)
    - `service` (`email_security_get_message_action_log.response.200.result.properties.service`; string, optional, nullable)
    - `submission_id` (`email_security_get_message_action_log.response.200.result.properties.submission_id`; string, optional, nullable)
    - `submission_type` (`email_security_get_message_action_log.response.200.result.properties.submission_type`; string, optional, nullable)
  - `started_at` (`email_security_get_message_action_log.response.200.result.started_at`; string, optional, nullable) — Timestamp when the action was initiated.
    - format: `date-time`
  - `status` (`email_security_get_message_action_log.response.200.result.status`; string, optional, nullable)
  - `success` (`email_security_get_message_action_log.response.200.result.success`; boolean, optional, nullable)
- `result_info` (`email_security_get_message_action_log.response.200.result_info`; object, optional)
  - `count` (`email_security_get_message_action_log.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`email_security_get_message_action_log.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`email_security_get_message_action_log.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`email_security_get_message_action_log.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

Client error.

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

- `errors` (`email_security_get_message_action_log.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_get_message_action_log.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_get_message_action_log.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_get_message_action_log.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/investigate/action-log/methods/list/index.md
