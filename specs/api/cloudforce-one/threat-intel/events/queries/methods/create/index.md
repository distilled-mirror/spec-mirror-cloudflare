---
title: "Create a saved event query"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a saved event query

Path: API Reference › Cloudforce One › Threat Intel › Events › Queries

`POST /accounts/{account_id}/cloudforce-one/events/queries/create`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/queries/create`

Saves an event query under a unique `name`. `query_json` holds the query parameters as a JSON string.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_EventQueryCreate.path.account_id`; string, required) — Account ID.

## Request body

- `name` (`post_EventQueryCreate.name`; string, required) — Unique name for the saved query
- `query_json` (`post_EventQueryCreate.query_json`; string, required) — JSON string containing the query parameters
- `alert_enabled` (`post_EventQueryCreate.alert_enabled`; boolean, optional) — Send an hourly notification when new events match this saved view. Receive it by adding the view to a Threat Events saved query notification policy.
  - default: `false`
- `alert_rollup_enabled` (`post_EventQueryCreate.alert_rollup_enabled`; boolean, optional, deprecated) — Deprecated and ignored: saved-query alerting and rules were removed.
  - default: `false`
- `display_json` (`post_EventQueryCreate.display_json`; string, optional, nullable) — Opaque JSON object string owned by the dashboard, holding display settings for the saved view such as added charts. It is not part of the query and does not affect alerts. Example: {"version":1,"charts":["top:ATTACKER","time:ATTACKER:APT%2028"]}. At most 16 KB (16,384 bytes).
- `rule_enabled` (`post_EventQueryCreate.rule_enabled`; boolean, optional, deprecated) — Deprecated and ignored: saved-query alerting and rules were removed.
  - default: `false`
- `rule_scope` (`post_EventQueryCreate.rule_scope`; string, optional, deprecated) — Deprecated and ignored: saved-query alerting and rules were removed.

## Example request

```json
{
  "alert_enabled": false,
  "alert_rollup_enabled": false,
  "display_json": "string",
  "name": "string",
  "query_json": "string",
  "rule_enabled": false,
  "rule_scope": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events queries create \
    --name <name> \
    --query-json <query-json>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/queries/create \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>","query_json":"<query_json>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const query = await client.cloudforceOne.threatEvents.queries.create({
  account_id: 'account_id',
  name: 'name',
  query_json: 'query_json',
});

console.log(query.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
query = client.cloudforce_one.threat_events.queries.create(
    account_id="account_id",
    name="name",
    query_json="query_json",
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
  query, err := client.CloudforceOne.ThreatEvents.Queries.New(context.TODO(), cloudforce_one.ThreatEventQueryNewParams{
    AccountID: cloudflare.F("account_id"),
    Name: cloudflare.F("name"),
    QueryJson: cloudflare.F("query_json"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", query.ID)
}

```

## Responses

### 200

Returns the created event query.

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

- `account_id` (`post_EventQueryCreate.response.200.account_id`; integer, required) — Account ID
- `alert_enabled` (`post_EventQueryCreate.response.200.alert_enabled`; boolean, required) — Send an hourly notification when new events match this saved view. Receive it by adding the view to a Threat Events saved query notification policy.
- `alert_rollup_enabled` (`post_EventQueryCreate.response.200.alert_rollup_enabled`; boolean, required, deprecated) — Deprecated: saved-query alerting and rules were removed. Always false.
- `created_at` (`post_EventQueryCreate.response.200.created_at`; string, required) — Creation timestamp
- `id` (`post_EventQueryCreate.response.200.id`; integer, required) — Unique identifier for the saved query
- `name` (`post_EventQueryCreate.response.200.name`; string, required) — Name of the saved query
- `query_json` (`post_EventQueryCreate.response.200.query_json`; string, required) — JSON string containing the query parameters
- `rule_enabled` (`post_EventQueryCreate.response.200.rule_enabled`; boolean, required, deprecated) — Deprecated: saved-query alerting and rules were removed. Always false.
- `updated_at` (`post_EventQueryCreate.response.200.updated_at`; string, required) — Last update timestamp
- `user_email` (`post_EventQueryCreate.response.200.user_email`; string, required) — Email of the user who created the query
- `custom_threat_feed_id` (`post_EventQueryCreate.response.200.custom_threat_feed_id`; integer, optional, nullable, deprecated) — Deprecated: saved-query alerting and rules were removed. Always null.
- `display_json` (`post_EventQueryCreate.response.200.display_json`; string, optional, nullable) — Opaque JSON object string owned by the dashboard, holding display settings for the saved view such as added charts. It is not part of the query and does not affect alerts. Example: {"version":1,"charts":["top:ATTACKER","time:ATTACKER:APT%2028"]}. At most 16 KB (16,384 bytes). Null when unset.
- `rule_list_id` (`post_EventQueryCreate.response.200.rule_list_id`; string, optional, deprecated) — Deprecated: saved-query alerting and rules were removed. Always null.
- `rule_scope` (`post_EventQueryCreate.response.200.rule_scope`; string, optional, deprecated) — Deprecated: saved-query alerting and rules were removed. Always null.

### 400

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

- `errors` (`post_EventQueryCreate.response.400.errors`; array of object, required)
  - `message` (`post_EventQueryCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_EventQueryCreate.response.400.result`; object, required)
- `success` (`post_EventQueryCreate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/queries/methods/create/index.md
