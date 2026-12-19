---
title: "Get a saved event query"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a saved event query

Path: API Reference › Cloudforce One › Threat Intel › Events › Queries

`GET /accounts/{account_id}/cloudforce-one/events/queries/{query_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/queries/{query_id}`

Returns a saved event query by its ID.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_EventQueryRead.path.account_id`; string, required) — Account ID.
- `query_id` (`get_EventQueryRead.path.query_id`; integer, required) — Event query ID

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events queries get <query-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/queries/$QUERY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const query = await client.cloudforceOne.threatEvents.queries.get(0, { account_id: 'account_id' });

console.log(query.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
query = client.cloudforce_one.threat_events.queries.get(
    query_id=0,
    account_id="account_id",
)
print(query.id)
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
  query, err := client.CloudforceOne.ThreatEvents.Queries.Get(
    context.TODO(),
    int64(0),
    cloudforce_one.ThreatEventQueryGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", query.ID)
}

```

## Responses

### 200

Returns the event query.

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

- `account_id` (`get_EventQueryRead.response.200.account_id`; integer, required) — Account ID
- `alert_enabled` (`get_EventQueryRead.response.200.alert_enabled`; boolean, required) — Send an hourly notification when new events match this saved view. Receive it by adding the view to a Threat Events saved query notification policy. Turning it on, or changing query_json while it is on, returns 400 with a `saved_view_alert_*` reason when the view cannot alert: the plan does not include alerts, a filter is unsupported or invalid, or there are too many filter conditions. Turning it on also fails when the account is at its limit of saved views with alerts on. Only the first problem found is reported.
- `alert_rollup_enabled` (`get_EventQueryRead.response.200.alert_rollup_enabled`; boolean, required, deprecated) — Deprecated: saved-query alerting and rules were removed. Always false.
- `created_at` (`get_EventQueryRead.response.200.created_at`; string, required) — Creation timestamp
- `id` (`get_EventQueryRead.response.200.id`; integer, required) — Unique identifier for the saved query
- `name` (`get_EventQueryRead.response.200.name`; string, required) — Name of the saved query
- `query_json` (`get_EventQueryRead.response.200.query_json`; string, required) — JSON string containing the query parameters
- `rule_enabled` (`get_EventQueryRead.response.200.rule_enabled`; boolean, required, deprecated) — Deprecated: saved-query alerting and rules were removed. Always false.
- `updated_at` (`get_EventQueryRead.response.200.updated_at`; string, required) — Last update timestamp
- `user_email` (`get_EventQueryRead.response.200.user_email`; string, required) — Email of the user who created the query
- `custom_threat_feed_id` (`get_EventQueryRead.response.200.custom_threat_feed_id`; integer, optional, nullable, deprecated) — Deprecated: saved-query alerting and rules were removed. Always null.
- `display_json` (`get_EventQueryRead.response.200.display_json`; string, optional, nullable) — Opaque JSON object string owned by the dashboard, holding display settings for the saved view such as added charts. It is not part of the query and does not affect alerts. Example: {"version":1,"charts":["top:ATTACKER","time:ATTACKER:APT%2028"]}. At most 16 KB (16,384 bytes). Null when unset.
- `rule_list_id` (`get_EventQueryRead.response.200.rule_list_id`; string, optional, deprecated) — Deprecated: saved-query alerting and rules were removed. Always null.
- `rule_scope` (`get_EventQueryRead.response.200.rule_scope`; string, optional, deprecated) — Deprecated: saved-query alerting and rules were removed. Always null.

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

- `errors` (`get_EventQueryRead.response.404.errors`; array of object, required)
  - `message` (`get_EventQueryRead.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_EventQueryRead.response.404.result`; object, required)
- `success` (`get_EventQueryRead.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/queries/methods/get/index.md
