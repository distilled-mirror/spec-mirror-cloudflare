---
title: "Get resource change history from an account audit log entry (Version 2)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get resource change history from an account audit log entry (Version 2)

Path: API Reference › Accounts › Logs › Audit

`GET /accounts/{account_id}/logs/audit/{id}/history`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/logs/audit/{id}/history`

Returns the chronological change history for the resource identified by the given audit log entry.

The endpoint first locates the source audit log entry by `id` (using `action_time` to narrow the lookup window), derives identifying filters from that entry, and then returns matching audit logs within the `since`/`before` window.

The `result_info.history_status` field indicates the quality of the resource identification used:
- `exact`: Resource was identified by the resource URI.
- `approximate`: Resource was identified without the resource URI.
- `unavailable`: The source audit log entry did not contain enough information to identify the resource; an empty result is returned.

Accepted token permissions (at least one required): `Audit Logs Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`audit-logs-v2-get-account-audit-log-history.path.account_id`; string, required) — The unique ID that identifies the account.
  - example: `"a67e14daa5f8dceeb91fe5449ba496ef"`
- `id` (`audit-logs-v2-get-account-audit-log-history.path.id`; string, required) — The ID of the audit log to fetch resource history for.
  - format: `uuid` · example: `"f174be97-19b1-40d6-954d-70cd5fbd52db"`

## Query parameters

- `action_time` (`audit-logs-v2-get-account-audit-log-history.query.action_time`; string, required) — RFC3339 timestamp of the source audit log entry's action time. Used to narrow the source-entry lookup window. Provide the `action.time` value from the audit log identified by `id`.
  - format: `date-time` · example: `"2024-10-30T15:00:00Z"`
- `since` (`audit-logs-v2-get-account-audit-log-history.query.since`; string, required) — Limits the returned results to logs newer than the specified date. This can be a date string 2019-04-30 (interpreted in UTC) or an absolute timestamp that conforms to RFC3339.
  - format: `date` · example: `"2024-10-30"`
- `before` (`audit-logs-v2-get-account-audit-log-history.query.before`; string, required) — Limits the returned results to logs older than the specified date. This can be a date string 2019-04-30 (interpreted in UTC) or an absolute timestamp that conforms to RFC3339.
  - format: `date` · example: `"2024-10-31"`
- `direction` (`audit-logs-v2-get-account-audit-log-history.query.direction`; string, optional) — Sets sorting order.
  - one of `"desc"`, `"asc"` · default: `"desc"` · example: `"desc"`
- `limit` (`audit-logs-v2-get-account-audit-log-history.query.limit`; number, optional) — The number limits the objects to return. The cursor attribute may be used to iterate over the next batch of objects if there are more than the limit.
  - maximum: `1000` · minimum: `1` · default: `100` · example: `25`
- `cursor` (`audit-logs-v2-get-account-audit-log-history.query.cursor`; string, optional) — The cursor is an opaque token used to paginate through large sets of records. It indicates the position from which to continue when requesting the next set of records. A valid cursor value can be obtained from the cursor object in the result_info structure of a previous response.
  - example: `"Q1buH-__DQqqig7SVYXT-SsMOTGY2Z3Y80W-fGgva7yaDdmPKveucH5ddOcHsJRhNb-xUK8agZQqkJSMAENGO8NU6g=="`

## Code samples

### cf CLI

```cf
cf accounts logs audit history <id> \
    --action-time <action-time> \
    --since <since> \
    --before <before>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/logs/audit/$ID/history \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "action_time=$ACTION_TIME" \
    --url-query "since=$SINCE" \
    --url-query "before=$BEFORE"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.accounts.logs.audit.history('f174be97-19b1-40d6-954d-70cd5fbd52db', {
  account_id: 'a67e14daa5f8dceeb91fe5449ba496ef',
  action_time: '2024-10-30T15:00:00Z',
  before: '2024-10-31',
  since: '2024-10-30',
});

console.log(response);
```

### Python

```python
import os
from datetime import datetime, date
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.accounts.logs.audit.history(
    id="f174be97-19b1-40d6-954d-70cd5fbd52db",
    account_id="a67e14daa5f8dceeb91fe5449ba496ef",
    action_time=datetime.fromisoformat("2024-10-30T15:00:00"),
    before=date.fromisoformat("2024-10-31"),
    since=date.fromisoformat("2024-10-30"),
)
print(response)
```

### Go

```go
package main

import (
  "context"
  "fmt"
  "time"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/accounts"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Accounts.Logs.Audit.History(
    context.TODO(),
    "f174be97-19b1-40d6-954d-70cd5fbd52db",
    accounts.LogAuditHistoryParams{
      AccountID: cloudflare.F("a67e14daa5f8dceeb91fe5449ba496ef"),
      ActionTime: cloudflare.F(time.Now()),
      Before: cloudflare.F(time.Now()),
      Since: cloudflare.F(time.Now()),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Get account resource history successful response

#### Example

```json
{
  "errors": [],
  "result": [
    {
      "account": {
        "id": "4bb334f7c94c4a29a045f03944f072e5",
        "name": "Example Account"
      },
      "action": {
        "description": "Add Member",
        "result": "success",
        "time": "2024-04-26T17:31:07Z",
        "type": "create"
      },
      "actor": {
        "context": "dash",
        "email": "alice@example.com",
        "id": "f6b5de0326bb5182b8a4840ee01ec774",
        "ip_address": "198.41.129.166",
        "token_id": "string",
        "token_name": "string",
        "type": "user"
      },
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "raw": {
        "cf_ray_id": "8e9b1c60ef9e1c9a",
        "method": "POST",
        "status_code": 200,
        "uri": "/accounts/4bb334f7c94c4a29a045f03944f072e5/members",
        "user_agent": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Safari/605.1.15"
      },
      "resource": {
        "id": "string",
        "product": "members",
        "request": {},
        "response": {},
        "scope": "accounts",
        "type": "string"
      },
      "zone": {
        "id": "string",
        "name": "example.com"
      }
    }
  ],
  "result_info": {
    "count": 1,
    "cursor": "ASqdKd7dKgxh-aZ8bm0mZos1BtW4BdEqifCzNkEeGRzi_5SN_-362Y8sF-C1TRn60_6rd3z2dIajf9EAPyQ_NmIeAMkacmaJPXipqvP7PLU4t72wyqBeJfjmjdE=",
    "history_status": "exact"
  },
  "success": true
}
```

- `errors` (`audit-logs-v2-get-account-audit-log-history.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`audit-logs-v2-get-account-audit-log-history.response.200.errors.message`; string, required)
- `result` (`audit-logs-v2-get-account-audit-log-history.response.200.result`; array of object, required)
  - `account` (`audit-logs-v2-get-account-audit-log-history.response.200.result.account`; object, optional) — Contains account related information.
    - `id` (`audit-logs-v2-get-account-audit-log-history.response.200.result.account.id`; string, optional) — A unique identifier for the account.
      - example: `"4bb334f7c94c4a29a045f03944f072e5"`
    - `name` (`audit-logs-v2-get-account-audit-log-history.response.200.result.account.name`; string, optional) — A string that identifies the account name.
      - example: `"Example Account"`
  - `action` (`audit-logs-v2-get-account-audit-log-history.response.200.result.action`; object, optional) — Provides information about the action performed.
    - `description` (`audit-logs-v2-get-account-audit-log-history.response.200.result.action.description`; string, optional) — A short description of the action performed.
      - example: `"Add Member"`
    - `result` (`audit-logs-v2-get-account-audit-log-history.response.200.result.action.result`; string, optional) — The result of the action, indicating success or failure.
      - example: `"success"`
    - `time` (`audit-logs-v2-get-account-audit-log-history.response.200.result.action.time`; string, optional) — A timestamp indicating when the action was logged.
      - format: `date-time` · example: `"2024-04-26T17:31:07Z"`
    - `type` (`audit-logs-v2-get-account-audit-log-history.response.200.result.action.type`; string, optional) — A short string that describes the action that was performed.
      - example: `"create"`
  - `actor` (`audit-logs-v2-get-account-audit-log-history.response.200.result.actor`; object, optional) — Provides details about the actor who performed the action.
    - `context` (`audit-logs-v2-get-account-audit-log-history.response.200.result.actor.context`; string, optional) — The context in which the action was initiated. - `api`: The action was performed through the API. The specific credential type was not recorded. - `api_key`: The action was authenticated with a Cloudflare Global API Key. - `api_token`: The action was authenticated with an API token. - `dash`: The action was performed through the Cloudflare dashboard. - `oauth`: The action was authenticated with an OAuth token. - `origin_ca_key`: The action was authenticated with an Origin CA key.
      - one of `"api"`, `"api_key"`, `"api_token"`, `"dash"`, `"oauth"`, `"origin_ca_key"` · example: `"dash"`
    - `email` (`audit-logs-v2-get-account-audit-log-history.response.200.result.actor.email`; string, optional) — The email of the actor who performed the action.
      - format: `email` · example: `"alice@example.com"`
    - `id` (`audit-logs-v2-get-account-audit-log-history.response.200.result.actor.id`; string, optional) — The ID of the actor who performed the action. If a user performed the action, this will be their User ID.
      - example: `"f6b5de0326bb5182b8a4840ee01ec774"`
    - `ip_address` (`audit-logs-v2-get-account-audit-log-history.response.200.result.actor.ip_address`; string, optional) — The IP address of the request that performed the action.
      - example: `"198.41.129.166"`
    - `token_id` (`audit-logs-v2-get-account-audit-log-history.response.200.result.actor.token_id`; string, optional) — The API token ID when the actor context is an api_token or oauth.
    - `token_name` (`audit-logs-v2-get-account-audit-log-history.response.200.result.actor.token_name`; string, optional) — The API token name when the actor context is an api_token or oauth.
    - `type` (`audit-logs-v2-get-account-audit-log-history.response.200.result.actor.type`; string, optional) — The type of actor.
      - one of `"account"`, `"cloudflare_admin"`, `"delegated_service"`, `"system"`, `"user"` · example: `"user"`
  - `id` (`audit-logs-v2-get-account-audit-log-history.response.200.result.id`; string, optional) — A unique identifier for the audit log entry.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `raw` (`audit-logs-v2-get-account-audit-log-history.response.200.result.raw`; object, optional) — Provides raw information about the request and response.
    - `cf_ray_id` (`audit-logs-v2-get-account-audit-log-history.response.200.result.raw.cf_ray_id`; string, optional) — The Cloudflare Ray ID for the request.
      - example: `"8e9b1c60ef9e1c9a"`
    - `method` (`audit-logs-v2-get-account-audit-log-history.response.200.result.raw.method`; string, optional) — The HTTP method of the request.
      - example: `"POST"`
    - `status_code` (`audit-logs-v2-get-account-audit-log-history.response.200.result.raw.status_code`; integer, optional) — The HTTP response status code returned by the API.
      - example: `200`
    - `uri` (`audit-logs-v2-get-account-audit-log-history.response.200.result.raw.uri`; string, optional) — The URI of the request.
      - example: `"/accounts/4bb334f7c94c4a29a045f03944f072e5/members"`
    - `user_agent` (`audit-logs-v2-get-account-audit-log-history.response.200.result.raw.user_agent`; string, optional) — The client's user agent string sent with the request.
      - example: `"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) Safari/605.1.15"`
  - `resource` (`audit-logs-v2-get-account-audit-log-history.response.200.result.resource`; object, optional) — Provides details about the affected resource.
    - `id` (`audit-logs-v2-get-account-audit-log-history.response.200.result.resource.id`; string, optional) — The unique identifier for the affected resource.
    - `product` (`audit-logs-v2-get-account-audit-log-history.response.200.result.resource.product`; string, optional) — The Cloudflare product associated with the resource.
      - example: `"members"`
    - `request` (`audit-logs-v2-get-account-audit-log-history.response.200.result.resource.request`; object, optional)
    - `response` (`audit-logs-v2-get-account-audit-log-history.response.200.result.resource.response`; object, optional)
    - `scope` (`audit-logs-v2-get-account-audit-log-history.response.200.result.resource.scope`; object, optional) — The scope of the resource.
      - example: `"accounts"`
    - `type` (`audit-logs-v2-get-account-audit-log-history.response.200.result.resource.type`; string, optional) — The type of the resource.
  - `zone` (`audit-logs-v2-get-account-audit-log-history.response.200.result.zone`; object, optional) — Provides details about the zone affected by the action.
    - `id` (`audit-logs-v2-get-account-audit-log-history.response.200.result.zone.id`; string, optional) — A string that identifies the zone id.
    - `name` (`audit-logs-v2-get-account-audit-log-history.response.200.result.zone.name`; string, optional) — A string that identifies the zone name.
      - example: `"example.com"`
- `result_info` (`audit-logs-v2-get-account-audit-log-history.response.200.result_info`; object, required) — Provides information about the result of the request, including count, cursor, and identification quality.
  - `count` (`audit-logs-v2-get-account-audit-log-history.response.200.result_info.count`; integer, required) — The number of records returned in the response.
    - example: `1`
  - `history_status` (`audit-logs-v2-get-account-audit-log-history.response.200.result_info.history_status`; string, required) — Indicates the quality of the resource identification used to derive the history. - `exact`: Resource was identified by the resource URI. - `approximate`: Resource was identified without the resource URI. - `unavailable`: The source audit log entry did not contain enough information to identify the resource; result is empty.
    - one of `"exact"`, `"approximate"`, `"unavailable"` · example: `"exact"`
  - `cursor` (`audit-logs-v2-get-account-audit-log-history.response.200.result_info.cursor`; string, optional) — The cursor token used for pagination.
    - example: `"ASqdKd7dKgxh-aZ8bm0mZos1BtW4BdEqifCzNkEeGRzi_5SN_-362Y8sF-C1TRn60_6rd3z2dIajf9EAPyQ_NmIeAMkacmaJPXipqvP7PLU4t72wyqBeJfjmjdE="`
- `success` (`audit-logs-v2-get-account-audit-log-history.response.200.success`; boolean, required) — Indicates whether the API call was successful
  - one of `true` · example: `true`

### 404

Audit log entry not found

#### Example

```json
{
  "errors": [],
  "result": {},
  "result_info": {
    "count": 1,
    "cursor": "ASqdKd7dKgxh-aZ8bm0mZos1BtW4BdEqifCzNkEeGRzi_5SN_-362Y8sF-C1TRn60_6rd3z2dIajf9EAPyQ_NmIeAMkacmaJPXipqvP7PLU4t72wyqBeJfjmjdE=",
    "history_status": "exact"
  },
  "success": false
}
```

- `errors` (`audit-logs-v2-get-account-audit-log-history.response.404.errors`; array of object, required)
  - example: `[]`
  - `message` (`audit-logs-v2-get-account-audit-log-history.response.404.errors.message`; string, required)
- `result_info` (`audit-logs-v2-get-account-audit-log-history.response.404.result_info`; object, required) — Provides information about the result of the request, including count, cursor, and identification quality.
  - `count` (`audit-logs-v2-get-account-audit-log-history.response.404.result_info.count`; integer, required) — The number of records returned in the response.
    - example: `1`
  - `history_status` (`audit-logs-v2-get-account-audit-log-history.response.404.result_info.history_status`; string, required) — Indicates the quality of the resource identification used to derive the history. - `exact`: Resource was identified by the resource URI. - `approximate`: Resource was identified without the resource URI. - `unavailable`: The source audit log entry did not contain enough information to identify the resource; result is empty.
    - one of `"exact"`, `"approximate"`, `"unavailable"` · example: `"exact"`
  - `cursor` (`audit-logs-v2-get-account-audit-log-history.response.404.result_info.cursor`; string, optional) — The cursor token used for pagination.
    - example: `"ASqdKd7dKgxh-aZ8bm0mZos1BtW4BdEqifCzNkEeGRzi_5SN_-362Y8sF-C1TRn60_6rd3z2dIajf9EAPyQ_NmIeAMkacmaJPXipqvP7PLU4t72wyqBeJfjmjdE="`
- `success` (`audit-logs-v2-get-account-audit-log-history.response.404.success`; boolean, required) — Indicates whether the API call was successful
  - one of `false` · example: `false`
- `result` (`audit-logs-v2-get-account-audit-log-history.response.404.result`; object, optional, nullable)

### 4XX

Get account resource history failed response

#### Example

```json
{
  "errors": [
    {
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": false
}
```

- `errors` (`audit-logs-v2-get-account-audit-log-history.response.4XX.errors`; array of object, required) — A list of error messages.
  - `message` (`audit-logs-v2-get-account-audit-log-history.response.4XX.errors.message`; string, required) — A text description of this message.
    - example: `"No route for the URI"`
- `success` (`audit-logs-v2-get-account-audit-log-history.response.4XX.success`; boolean, required) — Indicates whether the API call was failed
  - one of `false` · example: `false`
- `messages` (`audit-logs-v2-get-account-audit-log-history.response.4XX.messages`; array of object, optional)
  - example: `[]`
  - `message` (`audit-logs-v2-get-account-audit-log-history.response.4XX.messages.message`; string, optional)


Source: https://docs.cf-api-docs.workers.dev/api/accounts/logs/audit/methods/history/index.md
