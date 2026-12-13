---
title: "Create Waiting Room Rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Waiting Room Rule

Path: API Reference › Waiting Rooms › Rules

`POST /zones/{zone_id}/waiting_rooms/{waiting_room_id}/rules`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/waiting_rooms/{waiting_room_id}/rules`

Only available for the Waiting Room Advanced subscription. Creates a rule for a waiting room.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `waiting_room_id` (`waiting-room-create-waiting-room-rule.path.waiting_room_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`
- `zone_id` (`waiting-room-create-waiting-room-rule.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `action` (`waiting-room-create-waiting-room-rule.action`; string, required) — The action to take when the expression matches.
  - one of `"bypass_waiting_room"` · example: `"bypass_waiting_room"`
- `expression` (`waiting-room-create-waiting-room-rule.expression`; string, required) — Criteria defining when there is a match for the current rule.
  - example: `"ip.src in {10.20.30.40}"`
- `description` (`waiting-room-create-waiting-room-rule.description`; string, optional) — The description of the rule.
  - default: `""` · example: `"allow all traffic from 10.20.30.40"`
- `enabled` (`waiting-room-create-waiting-room-rule.enabled`; boolean, optional) — When set to true, the rule is enabled.
  - default: `true` · example: `true`

## Example request

```json
{
  "action": "bypass_waiting_room",
  "description": "allow all traffic from 10.20.30.40",
  "enabled": true,
  "expression": "ip.src in {10.20.30.40}"
}
```

## Code samples

### cf CLI

```cf
cf waiting-rooms rules create <waiting-room-id> \
    --action <action> \
    --expression <expression>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/waiting_rooms/$WAITING_ROOM_ID/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action":"bypass_waiting_room","expression":"ip.src in {10.20.30.40}"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const waitingRoomRule of client.waitingRooms.rules.create(
  '699d98642c564d2e855e9661899b7252',
  {
    zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
    rules: { action: 'bypass_waiting_room', expression: 'ip.src in {10.20.30.40}' },
  },
)) {
  console.log(waitingRoomRule.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.waiting_rooms.rules.create(
    waiting_room_id="699d98642c564d2e855e9661899b7252",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    rules={
        "action": "bypass_waiting_room",
        "expression": "ip.src in {10.20.30.40}",
    },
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/waiting_rooms"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.WaitingRooms.Rules.New(
    context.TODO(),
    "699d98642c564d2e855e9661899b7252",
    waiting_rooms.RuleNewParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Rules: waiting_rooms.RuleNewParamsRules{
        Action: cloudflare.F(waiting_rooms.RuleNewParamsRulesActionBypassWaitingRoom),
        Expression: cloudflare.F("ip.src in {10.20.30.40}"),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Create Waiting Room Rule response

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
  "result": [
    {
      "action": "bypass_waiting_room",
      "description": "allow all traffic from 10.20.30.40",
      "enabled": true,
      "expression": "ip.src in {10.20.30.40}",
      "id": "25756b2dfe6e378a06b033b670413757",
      "last_updated": "2014-01-01T05:20:00.12345Z",
      "version": "1"
    }
  ]
}
```

- `errors` (`waiting-room-create-waiting-room-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waiting-room-create-waiting-room-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waiting-room-create-waiting-room-rule.response.200.errors.message`; string, required)
  - `documentation_url` (`waiting-room-create-waiting-room-rule.response.200.errors.documentation_url`; string, optional)
  - `source` (`waiting-room-create-waiting-room-rule.response.200.errors.source`; object, optional)
    - `pointer` (`waiting-room-create-waiting-room-rule.response.200.errors.source.pointer`; string, optional)
- `messages` (`waiting-room-create-waiting-room-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waiting-room-create-waiting-room-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waiting-room-create-waiting-room-rule.response.200.messages.message`; string, required)
  - `documentation_url` (`waiting-room-create-waiting-room-rule.response.200.messages.documentation_url`; string, optional)
  - `source` (`waiting-room-create-waiting-room-rule.response.200.messages.source`; object, optional)
    - `pointer` (`waiting-room-create-waiting-room-rule.response.200.messages.source.pointer`; string, optional)
- `success` (`waiting-room-create-waiting-room-rule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`waiting-room-create-waiting-room-rule.response.200.result_info`; object, optional)
  - `count` (`waiting-room-create-waiting-room-rule.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`waiting-room-create-waiting-room-rule.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`waiting-room-create-waiting-room-rule.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`waiting-room-create-waiting-room-rule.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`waiting-room-create-waiting-room-rule.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`waiting-room-create-waiting-room-rule.response.200.result`; array of object, optional)
  - `action` (`waiting-room-create-waiting-room-rule.response.200.result.action`; string, optional) — The action to take when the expression matches.
    - one of `"bypass_waiting_room"` · example: `"bypass_waiting_room"`
  - `description` (`waiting-room-create-waiting-room-rule.response.200.result.description`; string, optional) — The description of the rule.
    - default: `""` · example: `"allow all traffic from 10.20.30.40"`
  - `enabled` (`waiting-room-create-waiting-room-rule.response.200.result.enabled`; boolean, optional) — When set to true, the rule is enabled.
    - default: `true` · example: `true`
  - `expression` (`waiting-room-create-waiting-room-rule.response.200.result.expression`; string, optional) — Criteria defining when there is a match for the current rule.
    - example: `"ip.src in {10.20.30.40}"`
  - `id` (`waiting-room-create-waiting-room-rule.response.200.result.id`; string, optional) — The ID of the rule.
    - example: `"25756b2dfe6e378a06b033b670413757"`
  - `last_updated` (`waiting-room-create-waiting-room-rule.response.200.result.last_updated`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `version` (`waiting-room-create-waiting-room-rule.response.200.result.version`; string, optional) — The version of the rule.
    - example: `"1"`

### 4XX

Create Waiting Room Rule response failure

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": null
}
```

- `errors` (`waiting-room-create-waiting-room-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waiting-room-create-waiting-room-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`waiting-room-create-waiting-room-rule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`waiting-room-create-waiting-room-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`waiting-room-create-waiting-room-rule.response.4XX.result_info`; object, optional)
  - `count` (`waiting-room-create-waiting-room-rule.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`waiting-room-create-waiting-room-rule.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`waiting-room-create-waiting-room-rule.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`waiting-room-create-waiting-room-rule.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`waiting-room-create-waiting-room-rule.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/waiting-rooms/rules/methods/create/index.md
