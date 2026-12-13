---
title: "Get account audit logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get account audit logs

Path: API Reference › Audit Logs

`GET /accounts/{account_id}/audit_logs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/audit_logs`

Gets a list of audit logs for an account. Can be filtered by who made the change, on which zone, and the timeframe of the change.

Accepted token permissions (at least one required): `Audit Logs Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`audit-logs-get-account-audit-logs.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `id` (`audit-logs-get-account-audit-logs.query.id`; string, optional) — Finds a specific log by its ID.
  - example: `"f174be97-19b1-40d6-954d-70cd5fbd52db"`
- `export` (`audit-logs-get-account-audit-logs.query.export`; boolean, optional) — Indicates that this request is an export of logs in CSV format.
  - example: `true`
- `action.type` (`audit-logs-get-account-audit-logs.query.action.type`; string, optional) — Filters by the action type.
  - example: `"add"`
- `actor.ip` (`audit-logs-get-account-audit-logs.query.actor.ip`; string, optional) — Filters by the IP address of the request that made the change by specific IP address or valid CIDR Range.
  - example: `"17.168.228.63"`
- `actor.email` (`audit-logs-get-account-audit-logs.query.actor.email`; string, optional) — Filters by the email address of the actor that made the change.
  - format: `email` · example: `"alice@example.com"`
- `since` (`audit-logs-get-account-audit-logs.query.since`; one of, optional)
  - one of the following:
    - `string` — Limits the returned results to logs newer than the specified date. A `full-date` that conforms to RFC3339.
    - `string` — Limits the returned results to logs newer than the specified date. A `date-time` that conforms to RFC3339.
- `before` (`audit-logs-get-account-audit-logs.query.before`; one of, optional)
  - one of the following:
    - `string` — Limits the returned results to logs older than the specified date. A `full-date` that conforms to RFC3339.
    - `string` — Limits the returned results to logs older than the specified date. A `date-time` that conforms to RFC3339.
- `zone.name` (`audit-logs-get-account-audit-logs.query.zone.name`; string, optional) — Filters by the name of the zone associated to the change.
  - example: `"example.com"`
- `direction` (`audit-logs-get-account-audit-logs.query.direction`; string, optional) — Changes the direction of the chronological sorting.
  - one of `"desc"`, `"asc"` · default: `"desc"` · example: `"desc"`
- `per_page` (`audit-logs-get-account-audit-logs.query.per_page`; number, optional) — Sets the number of results to return per page.
  - maximum: `1000` · minimum: `1` · default: `100` · example: `25`
- `page` (`audit-logs-get-account-audit-logs.query.page`; number, optional) — Defines which page of results to return.
  - minimum: `1` · default: `1` · example: `50`
- `hide_user_logs` (`audit-logs-get-account-audit-logs.query.hide_user_logs`; boolean, optional) — Indicates whether or not to hide user level audit logs.
  - default: `false`

## Code samples

### cf CLI

```cf
cf audit-logs list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/audit_logs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const auditLog of client.auditLogs.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(auditLog.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.audit_logs.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/audit_logs"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.AuditLogs.List(context.TODO(), audit_logs.AuditLogListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Get account audit logs response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "action": {
        "result": true,
        "type": "change_setting"
      },
      "actor": {
        "email": "michelle@example.com",
        "id": "f6b5de0326bb5182b8a4840ee01ec774",
        "ip": "198.41.129.166",
        "type": "user"
      },
      "id": "d5b0f326-1232-4452-8858-1089bd7168ef",
      "interface": "API",
      "metadata": {
        "name": "security_level",
        "type": "firewall",
        "value": "high",
        "zone_name": "example.com"
      },
      "newValue": "low",
      "oldValue": "high",
      "owner": {
        "id": "023e105f4ecef8ad9ca31a8372d0c353"
      },
      "resource": {
        "id": "023e105f4ecef8ad9ca31a8372d0c353",
        "type": "zone"
      },
      "when": "2017-04-26T17:31:07Z"
    }
  ],
  "success": true
}
```

One of the following:

- `object`
  - `errors` (`audit-logs-get-account-audit-logs.response.200.1.errors`; array of object, optional)
    - example: `[]`
    - `code` (`audit-logs-get-account-audit-logs.response.200.1.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`audit-logs-get-account-audit-logs.response.200.1.errors.message`; string, required)
  - `messages` (`audit-logs-get-account-audit-logs.response.200.1.messages`; array of object, optional)
    - example: `[]`
    - `code` (`audit-logs-get-account-audit-logs.response.200.1.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`audit-logs-get-account-audit-logs.response.200.1.messages.message`; string, required)
  - `result` (`audit-logs-get-account-audit-logs.response.200.1.result`; array of object, optional)
    - `action` (`audit-logs-get-account-audit-logs.response.200.1.result.action`; object, optional)
      - `result` (`audit-logs-get-account-audit-logs.response.200.1.result.action.result`; boolean, optional) — A boolean that indicates if the action attempted was successful.
        - example: `true`
      - `type` (`audit-logs-get-account-audit-logs.response.200.1.result.action.type`; string, optional) — A short string that describes the action that was performed.
        - example: `"change_setting"`
    - `actor` (`audit-logs-get-account-audit-logs.response.200.1.result.actor`; object, optional)
      - `email` (`audit-logs-get-account-audit-logs.response.200.1.result.actor.email`; string, optional) — The email of the user that performed the action.
        - format: `email` · example: `"michelle@example.com"`
      - `id` (`audit-logs-get-account-audit-logs.response.200.1.result.actor.id`; string, optional) — The ID of the actor that performed the action. If a user performed the action, this will be their User ID.
        - example: `"f6b5de0326bb5182b8a4840ee01ec774"`
      - `ip` (`audit-logs-get-account-audit-logs.response.200.1.result.actor.ip`; string, optional) — The IP address of the request that performed the action.
        - example: `"198.41.129.166"`
      - `type` (`audit-logs-get-account-audit-logs.response.200.1.result.actor.type`; string, optional) — The type of actor, whether a User, Cloudflare Admin, or an Automated System.
        - one of `"user"`, `"admin"`, `"Cloudflare"` · example: `"user"`
    - `id` (`audit-logs-get-account-audit-logs.response.200.1.result.id`; string, optional) — A string that uniquely identifies the audit log.
      - example: `"d5b0f326-1232-4452-8858-1089bd7168ef"`
    - `interface` (`audit-logs-get-account-audit-logs.response.200.1.result.interface`; string, optional) — The source of the event.
      - example: `"API"`
    - `metadata` (`audit-logs-get-account-audit-logs.response.200.1.result.metadata`; object, optional) — An object which can lend more context to the action being logged. This is a flexible value and varies between different actions.
      - example: `{"name":"security_level","type":"firewall","value":"high","zone_name":"example.com"}`
    - `newValue` (`audit-logs-get-account-audit-logs.response.200.1.result.newValue`; string, optional) — The new value of the resource that was modified.
      - example: `"low"`
    - `oldValue` (`audit-logs-get-account-audit-logs.response.200.1.result.oldValue`; string, optional) — The value of the resource before it was modified.
      - example: `"high"`
    - `owner` (`audit-logs-get-account-audit-logs.response.200.1.result.owner`; object, optional)
      - `id` (`audit-logs-get-account-audit-logs.response.200.1.result.owner.id`; string, optional) — Identifier
        - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource` (`audit-logs-get-account-audit-logs.response.200.1.result.resource`; object, optional)
      - `id` (`audit-logs-get-account-audit-logs.response.200.1.result.resource.id`; string, optional) — An identifier for the resource that was affected by the action.
        - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
      - `type` (`audit-logs-get-account-audit-logs.response.200.1.result.resource.type`; string, optional) — A short string that describes the resource that was affected by the action.
        - example: `"zone"`
    - `when` (`audit-logs-get-account-audit-logs.response.200.1.result.when`; string, optional) — A UTC RFC3339 timestamp that specifies when the action being logged occured.
      - format: `date-time` · example: `"2017-04-26T17:31:07Z"`
  - `success` (`audit-logs-get-account-audit-logs.response.200.1.success`; boolean, optional)
    - example: `true`
- `aaa_api-response-common`
  - `errors` (`aaa_api-response-common.errors`; array of object, required)
    - example: `[]`
    - `code` (`aaa_api-response-common.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`aaa_api-response-common.errors.message`; string, required)
  - `messages` (`aaa_api-response-common.messages`; array of object, required)
    - example: `[]`
    - `code` (`aaa_api-response-common.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`aaa_api-response-common.messages.message`; string, required)
  - `success` (`aaa_api-response-common.success`; boolean, required) — Whether the API call was successful
    - one of `true` · example: `true`

### 4XX

Get account audit logs response failure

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
  "result": [
    {
      "action": {
        "result": true,
        "type": "change_setting"
      },
      "actor": {
        "email": "michelle@example.com",
        "id": "f6b5de0326bb5182b8a4840ee01ec774",
        "ip": "198.41.129.166",
        "type": "user"
      },
      "id": "d5b0f326-1232-4452-8858-1089bd7168ef",
      "interface": "API",
      "metadata": {
        "name": "security_level",
        "type": "firewall",
        "value": "high",
        "zone_name": "example.com"
      },
      "newValue": "low",
      "oldValue": "high",
      "owner": {
        "id": "023e105f4ecef8ad9ca31a8372d0c353"
      },
      "resource": {
        "id": "023e105f4ecef8ad9ca31a8372d0c353",
        "type": "zone"
      },
      "when": "2017-04-26T17:31:07Z"
    }
  ],
  "success": false
}
```

- `errors` (`audit-logs-get-account-audit-logs.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`audit-logs-get-account-audit-logs.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`audit-logs-get-account-audit-logs.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`audit-logs-get-account-audit-logs.response.4XX.messages.message`; string, required)
- `success` (`audit-logs-get-account-audit-logs.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`

And one of the following:

- `object`
  - `errors` (`audit-logs-get-account-audit-logs.response.4XX.1.errors`; array of object, optional)
    - example: `[]`
    - `code` (`audit-logs-get-account-audit-logs.response.4XX.1.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`audit-logs-get-account-audit-logs.response.4XX.1.errors.message`; string, required)
  - `messages` (`audit-logs-get-account-audit-logs.response.4XX.1.messages`; array of object, optional)
    - example: `[]`
    - `code` (`audit-logs-get-account-audit-logs.response.4XX.1.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`audit-logs-get-account-audit-logs.response.4XX.1.messages.message`; string, required)
  - `result` (`audit-logs-get-account-audit-logs.response.4XX.1.result`; array of object, optional)
    - `action` (`audit-logs-get-account-audit-logs.response.4XX.1.result.action`; object, optional)
      - `result` (`audit-logs-get-account-audit-logs.response.4XX.1.result.action.result`; boolean, optional) — A boolean that indicates if the action attempted was successful.
        - example: `true`
      - `type` (`audit-logs-get-account-audit-logs.response.4XX.1.result.action.type`; string, optional) — A short string that describes the action that was performed.
        - example: `"change_setting"`
    - `actor` (`audit-logs-get-account-audit-logs.response.4XX.1.result.actor`; object, optional)
      - `email` (`audit-logs-get-account-audit-logs.response.4XX.1.result.actor.email`; string, optional) — The email of the user that performed the action.
        - format: `email` · example: `"michelle@example.com"`
      - `id` (`audit-logs-get-account-audit-logs.response.4XX.1.result.actor.id`; string, optional) — The ID of the actor that performed the action. If a user performed the action, this will be their User ID.
        - example: `"f6b5de0326bb5182b8a4840ee01ec774"`
      - `ip` (`audit-logs-get-account-audit-logs.response.4XX.1.result.actor.ip`; string, optional) — The IP address of the request that performed the action.
        - example: `"198.41.129.166"`
      - `type` (`audit-logs-get-account-audit-logs.response.4XX.1.result.actor.type`; string, optional) — The type of actor, whether a User, Cloudflare Admin, or an Automated System.
        - one of `"user"`, `"admin"`, `"Cloudflare"` · example: `"user"`
    - `id` (`audit-logs-get-account-audit-logs.response.4XX.1.result.id`; string, optional) — A string that uniquely identifies the audit log.
      - example: `"d5b0f326-1232-4452-8858-1089bd7168ef"`
    - `interface` (`audit-logs-get-account-audit-logs.response.4XX.1.result.interface`; string, optional) — The source of the event.
      - example: `"API"`
    - `metadata` (`audit-logs-get-account-audit-logs.response.4XX.1.result.metadata`; object, optional) — An object which can lend more context to the action being logged. This is a flexible value and varies between different actions.
      - example: `{"name":"security_level","type":"firewall","value":"high","zone_name":"example.com"}`
    - `newValue` (`audit-logs-get-account-audit-logs.response.4XX.1.result.newValue`; string, optional) — The new value of the resource that was modified.
      - example: `"low"`
    - `oldValue` (`audit-logs-get-account-audit-logs.response.4XX.1.result.oldValue`; string, optional) — The value of the resource before it was modified.
      - example: `"high"`
    - `owner` (`audit-logs-get-account-audit-logs.response.4XX.1.result.owner`; object, optional)
      - `id` (`audit-logs-get-account-audit-logs.response.4XX.1.result.owner.id`; string, optional) — Identifier
        - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource` (`audit-logs-get-account-audit-logs.response.4XX.1.result.resource`; object, optional)
      - `id` (`audit-logs-get-account-audit-logs.response.4XX.1.result.resource.id`; string, optional) — An identifier for the resource that was affected by the action.
        - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
      - `type` (`audit-logs-get-account-audit-logs.response.4XX.1.result.resource.type`; string, optional) — A short string that describes the resource that was affected by the action.
        - example: `"zone"`
    - `when` (`audit-logs-get-account-audit-logs.response.4XX.1.result.when`; string, optional) — A UTC RFC3339 timestamp that specifies when the action being logged occured.
      - format: `date-time` · example: `"2017-04-26T17:31:07Z"`
  - `success` (`audit-logs-get-account-audit-logs.response.4XX.1.success`; boolean, optional)
    - example: `true`
- `aaa_api-response-common`
  - `errors` (`aaa_api-response-common.errors`; array of object, required)
    - example: `[]`
    - `code` (`aaa_api-response-common.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`aaa_api-response-common.errors.message`; string, required)
  - `messages` (`aaa_api-response-common.messages`; array of object, required)
    - example: `[]`
    - `code` (`aaa_api-response-common.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`aaa_api-response-common.messages.message`; string, required)
  - `success` (`aaa_api-response-common.success`; boolean, required) — Whether the API call was successful
    - one of `true` · example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/audit-logs/methods/list/index.md
