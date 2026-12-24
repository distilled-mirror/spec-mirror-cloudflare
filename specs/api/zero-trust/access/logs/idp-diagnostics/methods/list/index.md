---
title: "List Access identity provider diagnostic sessions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Access identity provider diagnostic sessions

Path: API Reference › Zero Trust › Access › Logs › Idp Diagnostics

`GET /accounts/{account_id}/access/logs/idp_diagnostics`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/logs/idp_diagnostics`

Lists captured authentication attempts from the last 30 days, newest first.
Requires permission to list identity providers in this account. Results include
only providers the caller can read. All supplied filters must match.
The public endpoint does not support protocol filtering or return the protocol.
It rejects the `until` parameter.

Accepted token permissions (at least one required): `Access: Audit Logs Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-logs-list-idp-diagnostics.path.account_id`; string, required) — Identifier of the account whose sessions to list.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `idp_id` (`access-logs-list-idp-diagnostics.query.idp_id`; string, optional) — Filter by a single identity provider UUID. Specify at most once.
  - format: `uuid`
- `ray_id` (`access-logs-list-idp-diagnostics.query.ray_id`; string, optional) — Filter by the Cloudflare Ray ID. Specify at most once.
  - minLength: `1`
- `user_email` (`access-logs-list-idp-diagnostics.query.user_email`; string, optional) — Filter by the user's email address.
- `env` (`access-logs-list-idp-diagnostics.query.env`; string, optional) — Filter by the authentication environment.
  - one of `"test"`, `"prod"`
- `outcome` (`access-logs-list-idp-diagnostics.query.outcome`; string, optional) — Filter by the authentication outcome.
  - one of `"success"`, `"failed"`, `"degraded"`
- `since` (`access-logs-list-idp-diagnostics.query.since`; one of, optional) — Lower time bound in Unix seconds or RFC 3339 format. Cannot extend the 30-day window.
  - one of the following: `integer`, `string`
- `page` (`access-logs-list-idp-diagnostics.query.page`; integer, optional) — Page number of results.
  - default: `1`
- `per_page` (`access-logs-list-idp-diagnostics.query.per_page`; integer, optional) — Number of sessions per page.
  - maximum: `100` · minimum: `1` · default: `20`

## Code samples

### cf CLI

```cf
cf zero-trust access logs idp-diagnostics list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/logs/idp_diagnostics \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Matching sessions with page, per_page, count, total_count and total_pages in result_info.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "attempt_id": "7a838dca-3ea8-4a7c-8133-ba2c86aeb22d",
      "environment": "test",
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "idp_id": "03d5d6f7-e2a3-4a79-8306-b71262b7b42e",
      "idp_name": "string",
      "logged_at": "2019-08-24T14:15:22Z",
      "outcome": "success",
      "payload": {},
      "ray_id": "string",
      "user_email": "string",
      "user_name": "string"
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0,
    "total_pages": 0
  }
}
```

- `errors` (`access-logs-list-idp-diagnostics.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-logs-list-idp-diagnostics.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-logs-list-idp-diagnostics.response.200.errors.message`; string, required)
  - `documentation_url` (`access-logs-list-idp-diagnostics.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-logs-list-idp-diagnostics.response.200.errors.source`; object, optional)
    - `pointer` (`access-logs-list-idp-diagnostics.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-logs-list-idp-diagnostics.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-logs-list-idp-diagnostics.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-logs-list-idp-diagnostics.response.200.messages.message`; string, required)
  - `documentation_url` (`access-logs-list-idp-diagnostics.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-logs-list-idp-diagnostics.response.200.messages.source`; object, optional)
    - `pointer` (`access-logs-list-idp-diagnostics.response.200.messages.source.pointer`; string, optional)
- `success` (`access-logs-list-idp-diagnostics.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-logs-list-idp-diagnostics.response.200.result`; array of object, optional) — Matching diagnostic sessions on this page.
  - `attempt_id` (`access-logs-list-idp-diagnostics.response.200.result.attempt_id`; string, required) — Identifier for the authentication attempt. Matches the session `id`.
    - format: `uuid`
  - `environment` (`access-logs-list-idp-diagnostics.response.200.result.environment`; string, required) — Whether the authentication attempt occurred in test or production.
    - one of `"test"`, `"prod"`
  - `id` (`access-logs-list-idp-diagnostics.response.200.result.id`; string, required) — Unique identifier of the diagnostic session within the account.
    - format: `uuid`
  - `idp_id` (`access-logs-list-idp-diagnostics.response.200.result.idp_id`; string, required) — UUID of the identity provider used for the attempt.
    - format: `uuid`
  - `idp_name` (`access-logs-list-idp-diagnostics.response.200.result.idp_name`; string, required) — Name of the identity provider.
  - `logged_at` (`access-logs-list-idp-diagnostics.response.200.result.logged_at`; string, required) — Time the authentication attempt was logged.
    - format: `date-time`
  - `outcome` (`access-logs-list-idp-diagnostics.response.200.result.outcome`; string, required) — Result of the authentication attempt.
    - one of `"success"`, `"failed"`, `"degraded"`
  - `payload` (`access-logs-list-idp-diagnostics.response.200.result.payload`; object, required) — Diagnostic details vary by provider. At every nesting depth, values of fields matching client_secret, access_token, id_token, raw_token, refresh_token, ssn, password, secret, credential or private_key after name normalization are replaced with `[REDACTED]`.
  - `ray_id` (`access-logs-list-idp-diagnostics.response.200.result.ray_id`; string, optional) — Cloudflare Ray ID associated with the authentication attempt.
  - `user_email` (`access-logs-list-idp-diagnostics.response.200.result.user_email`; string, optional) — Email address of the user attempting to sign in, when available.
  - `user_name` (`access-logs-list-idp-diagnostics.response.200.result.user_name`; string, optional) — Name of the user attempting to sign in, when available.
- `result_info` (`access-logs-list-idp-diagnostics.response.200.result_info`; object, optional) — Pagination details for the filtered sessions.
  - `count` (`access-logs-list-idp-diagnostics.response.200.result_info.count`; integer, optional) — Number of sessions on this page.
  - `page` (`access-logs-list-idp-diagnostics.response.200.result_info.page`; integer, optional) — Current page number, starting at 1.
  - `per_page` (`access-logs-list-idp-diagnostics.response.200.result_info.per_page`; integer, optional) — Maximum number of sessions per page.
  - `total_count` (`access-logs-list-idp-diagnostics.response.200.result_info.total_count`; integer, optional) — Number of matching sessions across all pages.
  - `total_pages` (`access-logs-list-idp-diagnostics.response.200.result_info.total_pages`; integer, optional) — Number of pages of matching sessions.

### 4XX

Invalid query parameters or insufficient permissions.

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

- `errors` (`access-logs-list-idp-diagnostics.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-logs-list-idp-diagnostics.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-logs-list-idp-diagnostics.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-logs-list-idp-diagnostics.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/logs/idp-diagnostics/methods/list/index.md
