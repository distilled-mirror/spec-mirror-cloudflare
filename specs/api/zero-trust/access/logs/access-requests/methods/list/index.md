---
title: "Get Access authentication logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Access authentication logs

Path: API Reference › Zero Trust › Access › Logs › Access Requests

`GET /accounts/{account_id}/access/logs/access_requests`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/logs/access_requests`

Gets a list of Access authentication audit logs for an account.

Accepted token permissions (at least one required): `Access: Audit Logs Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-authentication-logs-get-access-authentication-logs.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `limit` (`access-authentication-logs-get-access-authentication-logs.query.limit`; integer, optional) — The maximum number of log entries to retrieve.
  - default: `25` · example: `25`
- `direction` (`access-authentication-logs-get-access-authentication-logs.query.direction`; string, optional) — The chronological sorting order for the logs.
  - one of `"desc"`, `"asc"` · default: `"desc"` · example: `"desc"`
- `since` (`access-authentication-logs-get-access-authentication-logs.query.since`; string, optional) — The earliest event timestamp to query.
  - format: `date-time` · example: `"2020-07-01T05:20:00Z"`
- `until` (`access-authentication-logs-get-access-authentication-logs.query.until`; string, optional) — The latest event timestamp to query.
  - format: `date-time` · example: `"2020-10-01T05:20:00Z"`
- `page` (`access-authentication-logs-get-access-authentication-logs.query.page`; integer, optional) — Page number of results.
  - default: `1`
- `per_page` (`access-authentication-logs-get-access-authentication-logs.query.per_page`; integer, optional) — Number of results per page.
  - minimum: `1` · default: `25`
- `email` (`access-authentication-logs-get-access-authentication-logs.query.email`; string, optional) — Filter by user email. Match mode is controlled by `emailOp` (preferred) or the legacy `email_exact` flag. - Default (no `emailOp`, `email_exact=false` or unset): substring match — `email=@example.com` returns all events with that domain. - Exact match: set `emailOp=eq` (preferred) or `email_exact=true` — e.g. `email=user@example.com&email_exact=true` returns only that user. - Explicit substring match: set `emailOp=contains` (without `email_exact=true`). When both are set, `email_exact=true` takes precedence and the match is exact. - Exclusion: set `emailOp=neq`. With `email_exact=true` this is an exact-value exclusion; without it, a fuzzy substring exclusion.
  - format: `email` · example: `"user@example.com"`
- `email_exact` (`access-authentication-logs-get-access-authentication-logs.query.email_exact`; boolean, optional) — When true, `email` is matched exactly instead of substring matching.
  - default: `false` · example: `true`
- `user_id` (`access-authentication-logs-get-access-authentication-logs.query.user_id`; string, optional, deprecated) — Deprecated. Accepted for backward compatibility but no longer applied as a filter. Use `email` instead.
  - format: `uuid` · example: `"f757c5c3-c1b2-50f7-9126-150a099b6f7e"`
- `allowedOp` (`access-authentication-logs-get-access-authentication-logs.query.allowedOp`; string, optional) — Operator for the `allowed` filter.
  - one of `"eq"`, `"neq"` · default: `"eq"`
- `country_codeOp` (`access-authentication-logs-get-access-authentication-logs.query.country_codeOp`; string, optional) — Operator for the `country_code` filter.
  - one of `"eq"`, `"neq"` · default: `"eq"`
- `app_typeOp` (`access-authentication-logs-get-access-authentication-logs.query.app_typeOp`; string, optional) — Operator for the `app_type` filter.
  - one of `"eq"`, `"neq"` · default: `"eq"`
- `app_uidOp` (`access-authentication-logs-get-access-authentication-logs.query.app_uidOp`; string, optional) — Operator for the `app_uid` filter.
  - one of `"eq"`, `"neq"` · default: `"eq"`
- `ray_idOp` (`access-authentication-logs-get-access-authentication-logs.query.ray_idOp`; string, optional) — Operator for the `ray_id` filter.
  - one of `"eq"`, `"neq"` · default: `"eq"`
- `emailOp` (`access-authentication-logs-get-access-authentication-logs.query.emailOp`; string, optional) — Operator for the `email` filter. `contains` performs a substring (case-sensitive) match. When `email_exact=true` is also set, `email_exact` takes precedence and `contains` is ignored.
  - one of `"eq"`, `"neq"`, `"contains"` · default: `"eq"`
- `idpOp` (`access-authentication-logs-get-access-authentication-logs.query.idpOp`; string, optional) — Operator for the `idp` filter.
  - one of `"eq"`, `"neq"` · default: `"eq"`
- `non_identityOp` (`access-authentication-logs-get-access-authentication-logs.query.non_identityOp`; string, optional) — Operator for the `non_identity` filter.
  - one of `"eq"`, `"neq"` · default: `"eq"`
- `user_idOp` (`access-authentication-logs-get-access-authentication-logs.query.user_idOp`; string, optional, deprecated) — Deprecated. Accepted for backward compatibility but no longer applied as a filter (the `user_id` parameter is itself deprecated).
  - one of `"eq"`, `"neq"` · default: `"eq"`
- `fields` (`access-authentication-logs-get-access-authentication-logs.query.fields`; string, optional) — Comma-separated list of fields to include in the response. When omitted, all fields are returned.
  - example: `"action,allowed,app_name,country,created_at,ray_id,user_email"`

## Code samples

### cf CLI

```cf
cf zero-trust access logs access-requests list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/logs/access_requests \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const accessRequests = await client.zeroTrust.access.logs.accessRequests.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(accessRequests);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
access_requests = client.zero_trust.access.logs.access_requests.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(access_requests)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  accessRequests, err := client.ZeroTrust.Access.Logs.AccessRequests.List(context.TODO(), zero_trust.AccessLogAccessRequestListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", accessRequests)
}

```

## Responses

### 200

Get Access authentication logs response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "action": "login",
      "allowed": false,
      "app_domain": "test.example.com/admin",
      "app_uid": "df7e2w5f-02b7-4d9d-af26-8d1988fca630",
      "connection": "saml",
      "created_at": "2014-01-01T05:20:00.12345Z",
      "ip_address": "198.41.129.166",
      "ray_id": "187d944c61940c77",
      "user_email": "user@example.com"
    }
  ]
}
```

- `errors` (`access-authentication-logs-get-access-authentication-logs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-authentication-logs-get-access-authentication-logs.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-authentication-logs-get-access-authentication-logs.response.200.errors.message`; string, required)
  - `documentation_url` (`access-authentication-logs-get-access-authentication-logs.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-authentication-logs-get-access-authentication-logs.response.200.errors.source`; object, optional)
    - `pointer` (`access-authentication-logs-get-access-authentication-logs.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-authentication-logs-get-access-authentication-logs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-authentication-logs-get-access-authentication-logs.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-authentication-logs-get-access-authentication-logs.response.200.messages.message`; string, required)
  - `documentation_url` (`access-authentication-logs-get-access-authentication-logs.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-authentication-logs-get-access-authentication-logs.response.200.messages.source`; object, optional)
    - `pointer` (`access-authentication-logs-get-access-authentication-logs.response.200.messages.source.pointer`; string, optional)
- `success` (`access-authentication-logs-get-access-authentication-logs.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-authentication-logs-get-access-authentication-logs.response.200.result`; array of object, optional)
  - `action` (`access-authentication-logs-get-access-authentication-logs.response.200.result.action`; string, optional) — The event that occurred, such as a login attempt.
    - example: `"login"`
  - `allowed` (`access-authentication-logs-get-access-authentication-logs.response.200.result.allowed`; boolean, optional) — The result of the authentication event.
    - default: `false`
  - `app_domain` (`access-authentication-logs-get-access-authentication-logs.response.200.result.app_domain`; string, optional) — The URL of the Access application.
    - example: `"test.example.com/admin"`
  - `app_uid` (`access-authentication-logs-get-access-authentication-logs.response.200.result.app_uid`; string, optional) — The unique identifier for the Access application.
    - example: `"df7e2w5f-02b7-4d9d-af26-8d1988fca630"`
  - `connection` (`access-authentication-logs-get-access-authentication-logs.response.200.result.connection`; string, optional) — The IdP used to authenticate.
    - example: `"saml"`
  - `created_at` (`access-authentication-logs-get-access-authentication-logs.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `ip_address` (`access-authentication-logs-get-access-authentication-logs.response.200.result.ip_address`; string, optional) — The IP address of the authenticating user.
    - example: `"198.41.129.166"`
  - `ray_id` (`access-authentication-logs-get-access-authentication-logs.response.200.result.ray_id`; string, optional) — The unique identifier for the request to Cloudflare.
    - maxLength: `16` · example: `"187d944c61940c77"`
  - `user_email` (`access-authentication-logs-get-access-authentication-logs.response.200.result.user_email`; string, optional) — The email address of the authenticating user.
    - format: `email` · example: `"user@example.com"`

### 4XX

Get Access authentication logs response failure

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

- `errors` (`access-authentication-logs-get-access-authentication-logs.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-authentication-logs-get-access-authentication-logs.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-authentication-logs-get-access-authentication-logs.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-authentication-logs-get-access-authentication-logs.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/logs/access-requests/methods/list/index.md
