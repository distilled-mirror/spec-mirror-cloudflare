---
title: "Update a saved event query"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a saved event query

Path: API Reference › Cloudforce One › Threat Intel › Events › Queries

`PATCH /accounts/{account_id}/cloudforce-one/events/queries/{query_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/queries/{query_id}`

Updates the given fields of a saved event query.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_EventQueryUpdate.path.account_id`; string, required) — Account ID.
- `query_id` (`patch_EventQueryUpdate.path.query_id`; integer, required) — Event query ID

## Query parameters

- `dry_run` (`patch_EventQueryUpdate.query.dry_run`; boolean, optional) — Validate the request, including whether the saved view can have alerts, without saving anything. Returns the view as it would be saved (id 0 on create), or the same error the request would return. Does not check name uniqueness.

## Request body

- `alert_enabled` (`patch_EventQueryUpdate.alert_enabled`; boolean, optional) — Send an hourly notification when new events match this saved view. Receive it by adding the view to a Threat Events saved query notification policy. Turning it on, or changing query_json while it is on, returns 400 with a `saved_view_alert_*` reason when the view cannot alert: the plan does not include alerts, a filter is unsupported or invalid, or there are too many filter conditions. Turning it on also fails when the account is at its limit of saved views with alerts on. Only the first problem found is reported.
- `alert_rollup_enabled` (`patch_EventQueryUpdate.alert_rollup_enabled`; boolean, optional, deprecated) — Deprecated and ignored: saved-query alerting and rules were removed.
- `display_json` (`patch_EventQueryUpdate.display_json`; string, optional, nullable) — Opaque JSON object string owned by the dashboard, holding display settings for the saved view such as added charts. It is not part of the query and does not affect alerts. Example: {"version":1,"charts":["top:ATTACKER","time:ATTACKER:APT%2028"]}. At most 16 KB (16,384 bytes). Omit to leave unchanged; null clears it.
- `name` (`patch_EventQueryUpdate.name`; string, optional) — Unique name for the saved query
- `query_json` (`patch_EventQueryUpdate.query_json`; string, optional) — JSON string containing the query parameters
- `rule_enabled` (`patch_EventQueryUpdate.rule_enabled`; boolean, optional, deprecated) — Deprecated and ignored: saved-query alerting and rules were removed.
- `rule_scope` (`patch_EventQueryUpdate.rule_scope`; string, optional, deprecated) — Deprecated and ignored: saved-query alerting and rules were removed.

## Example request

```json
{
  "alert_enabled": true,
  "alert_rollup_enabled": true,
  "display_json": "string",
  "name": "string",
  "query_json": "string",
  "rule_enabled": true,
  "rule_scope": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events queries edit <query-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/queries/$QUERY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cloudforceOne.threatEvents.queries.edit(0, {
  account_id: 'account_id',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cloudforce_one.threat_events.queries.edit(
    query_id=0,
    account_id="account_id",
)
print(response.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.CloudforceOne.ThreatEvents.Queries.Edit(
    context.TODO(),
    int64(0),
    cloudforce_one.ThreatEventQueryEditParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Returns the updated event query; with dry_run, the event query as it would be saved.

#### Example

```json
{
  "account_id": 0,
  "alert_enabled": true,
  "alert_rollup_enabled": true,
  "created_at": "string",
  "custom_threat_feed_id": 0,
  "display_json": "string",
  "id": 0,
  "name": "string",
  "query_json": "string",
  "rule_enabled": true,
  "rule_list_id": "string",
  "rule_scope": "string",
  "updated_at": "string",
  "user_email": "string"
}
```

- `account_id` (`patch_EventQueryUpdate.response.200.account_id`; integer, required) — Account ID
- `alert_enabled` (`patch_EventQueryUpdate.response.200.alert_enabled`; boolean, required) — Send an hourly notification when new events match this saved view. Receive it by adding the view to a Threat Events saved query notification policy. Turning it on, or changing query_json while it is on, returns 400 with a `saved_view_alert_*` reason when the view cannot alert: the plan does not include alerts, a filter is unsupported or invalid, or there are too many filter conditions. Turning it on also fails when the account is at its limit of saved views with alerts on. Only the first problem found is reported.
- `alert_rollup_enabled` (`patch_EventQueryUpdate.response.200.alert_rollup_enabled`; boolean, required, deprecated) — Deprecated: saved-query alerting and rules were removed. Always false.
- `created_at` (`patch_EventQueryUpdate.response.200.created_at`; string, required) — Creation timestamp
- `id` (`patch_EventQueryUpdate.response.200.id`; integer, required) — Unique identifier for the saved query
- `name` (`patch_EventQueryUpdate.response.200.name`; string, required) — Name of the saved query
- `query_json` (`patch_EventQueryUpdate.response.200.query_json`; string, required) — JSON string containing the query parameters
- `rule_enabled` (`patch_EventQueryUpdate.response.200.rule_enabled`; boolean, required, deprecated) — Deprecated: saved-query alerting and rules were removed. Always false.
- `updated_at` (`patch_EventQueryUpdate.response.200.updated_at`; string, required) — Last update timestamp
- `user_email` (`patch_EventQueryUpdate.response.200.user_email`; string, required) — Email of the user who created the query
- `custom_threat_feed_id` (`patch_EventQueryUpdate.response.200.custom_threat_feed_id`; integer, optional, nullable, deprecated) — Deprecated: saved-query alerting and rules were removed. Always null.
- `display_json` (`patch_EventQueryUpdate.response.200.display_json`; string, optional, nullable) — Opaque JSON object string owned by the dashboard, holding display settings for the saved view such as added charts. It is not part of the query and does not affect alerts. Example: {"version":1,"charts":["top:ATTACKER","time:ATTACKER:APT%2028"]}. At most 16 KB (16,384 bytes). Null when unset.
- `rule_list_id` (`patch_EventQueryUpdate.response.200.rule_list_id`; string, optional, deprecated) — Deprecated: saved-query alerting and rules were removed. Always null.
- `rule_scope` (`patch_EventQueryUpdate.response.200.rule_scope`; string, optional, deprecated) — Deprecated: saved-query alerting and rules were removed. Always null.

### 400

Invalid request, or the saved view cannot have alerts.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "expected": "string",
      "filter_key": "string",
      "filter_limit": 0,
      "message": "string",
      "path": [
        "string"
      ],
      "reason": "saved_view_alert_plan_not_eligible",
      "saved_view_alert_count": 0,
      "saved_view_alert_limit": 0
    }
  ],
  "messages": [
    {
      "code": 0,
      "expected": "string",
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`patch_EventQueryUpdate.response.400.errors`; array of object, required)
  - `message` (`patch_EventQueryUpdate.response.400.errors.message`; string, required)
  - `code` (`patch_EventQueryUpdate.response.400.errors.code`; number, optional)
  - `expected` (`patch_EventQueryUpdate.response.400.errors.expected`; string, optional)
  - `filter_key` (`patch_EventQueryUpdate.response.400.errors.filter_key`; string, optional) — The saved view filter key that alerts cannot use.
  - `filter_limit` (`patch_EventQueryUpdate.response.400.errors.filter_limit`; integer, optional) — The most filter conditions an alert supports.
    - minimum: `0`
  - `path` (`patch_EventQueryUpdate.response.400.errors.path`; array of string, optional)
  - `reason` (`patch_EventQueryUpdate.response.400.errors.reason`; string, optional)
    - one of `"saved_view_alert_plan_not_eligible"`, `"saved_view_alert_invalid_query"`, `"saved_view_alert_invalid_filter"`, `"saved_view_alert_unsupported_filter"`, `"saved_view_alert_too_many_filters"`, `"saved_view_alert_limit"`
  - `saved_view_alert_count` (`patch_EventQueryUpdate.response.400.errors.saved_view_alert_count`; integer, optional) — The account's current count of saved views with alerts on.
    - minimum: `0`
  - `saved_view_alert_limit` (`patch_EventQueryUpdate.response.400.errors.saved_view_alert_limit`; integer, optional) — The most saved views with alerts on that the account can have.
    - minimum: `0`
- `messages` (`patch_EventQueryUpdate.response.400.messages`; array of object, required)
  - `message` (`patch_EventQueryUpdate.response.400.messages.message`; string, required)
  - `code` (`patch_EventQueryUpdate.response.400.messages.code`; number, optional)
  - `expected` (`patch_EventQueryUpdate.response.400.messages.expected`; string, optional)
  - `path` (`patch_EventQueryUpdate.response.400.messages.path`; array of string, optional)
- `result` (`patch_EventQueryUpdate.response.400.result`; object, required)
- `success` (`patch_EventQueryUpdate.response.400.success`; boolean, required)
  - one of `false`

### 404

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`patch_EventQueryUpdate.response.404.errors`; array of object, required)
  - `message` (`patch_EventQueryUpdate.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_EventQueryUpdate.response.404.result`; object, required)
- `success` (`patch_EventQueryUpdate.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/queries/methods/edit/index.md
