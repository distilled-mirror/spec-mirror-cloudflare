---
title: "Get waiting room status"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get waiting room status

Path: API Reference › Waiting Rooms › Statuses

`GET /zones/{zone_id}/waiting_rooms/{waiting_room_id}/status`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/waiting_rooms/{waiting_room_id}/status`

Fetches the status of a configured waiting room. Response fields include:
1. `status`: String indicating the status of the waiting room. The possible status are:
	- **not_queueing** indicates that the configured thresholds have not been met and all users are going through to the origin.
	- **queueing** indicates that the thresholds have been met and some users are held in the waiting room.
	- **event_prequeueing** indicates that an event is active and is currently prequeueing users before it starts.
	- **suspended** indicates that the room is suspended.
2. `event_id`: String of the current event's `id` if an event is active, otherwise an empty string.
3. `estimated_queued_users`: Integer of the estimated number of users currently waiting in the queue.
4. `estimated_total_active_users`: Integer of the estimated number of users currently active on the origin.
5. `max_estimated_time_minutes`: Integer of the maximum estimated time currently presented to the users.

Accepted token permissions (at least one required): `Waiting Rooms Read`, `Waiting Rooms Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `waiting_room_id` (`waiting-room-get-waiting-room-status.path.waiting_room_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`
- `zone_id` (`waiting-room-get-waiting-room-status.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf waiting-rooms statuses get <waiting-room-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/waiting_rooms/$WAITING_ROOM_ID/status \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const status = await client.waitingRooms.statuses.get('699d98642c564d2e855e9661899b7252', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(status.event_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
status = client.waiting_rooms.statuses.get(
    waiting_room_id="699d98642c564d2e855e9661899b7252",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(status.event_id)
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
  status, err := client.WaitingRooms.Statuses.Get(
    context.TODO(),
    "699d98642c564d2e855e9661899b7252",
    waiting_rooms.StatusGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", status.EventID)
}

```

## Responses

### 200

Get waiting room status response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "estimated_queued_users": 0,
    "estimated_total_active_users": 0,
    "event_id": "25756b2dfe6e378a06b033b670413757",
    "max_estimated_time_minutes": 0,
    "status": "queueing"
  },
  "success": true
}
```

- `errors` (`waiting-room-get-waiting-room-status.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waiting-room-get-waiting-room-status.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waiting-room-get-waiting-room-status.response.200.errors.message`; string, required)
  - `documentation_url` (`waiting-room-get-waiting-room-status.response.200.errors.documentation_url`; string, optional)
  - `source` (`waiting-room-get-waiting-room-status.response.200.errors.source`; object, optional)
    - `pointer` (`waiting-room-get-waiting-room-status.response.200.errors.source.pointer`; string, optional)
- `messages` (`waiting-room-get-waiting-room-status.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waiting-room-get-waiting-room-status.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waiting-room-get-waiting-room-status.response.200.messages.message`; string, required)
  - `documentation_url` (`waiting-room-get-waiting-room-status.response.200.messages.documentation_url`; string, optional)
  - `source` (`waiting-room-get-waiting-room-status.response.200.messages.source`; object, optional)
    - `pointer` (`waiting-room-get-waiting-room-status.response.200.messages.source.pointer`; string, optional)
- `result` (`waiting-room-get-waiting-room-status.response.200.result`; object, required)
  - `estimated_queued_users` (`waiting-room-get-waiting-room-status.response.200.result.estimated_queued_users`; integer, optional)
  - `estimated_total_active_users` (`waiting-room-get-waiting-room-status.response.200.result.estimated_total_active_users`; integer, optional)
  - `event_id` (`waiting-room-get-waiting-room-status.response.200.result.event_id`; string, optional)
    - example: `"25756b2dfe6e378a06b033b670413757"`
  - `max_estimated_time_minutes` (`waiting-room-get-waiting-room-status.response.200.result.max_estimated_time_minutes`; integer, optional)
  - `status` (`waiting-room-get-waiting-room-status.response.200.result.status`; string, optional)
    - one of `"event_prequeueing"`, `"not_queueing"`, `"queueing"`, `"suspended"` · example: `"queueing"`
- `success` (`waiting-room-get-waiting-room-status.response.200.success`; boolean, required)

### 4XX

Get waiting room status response failure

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

- `errors` (`waiting-room-get-waiting-room-status.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waiting-room-get-waiting-room-status.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waiting-room-get-waiting-room-status.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waiting-room-get-waiting-room-status.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/waiting-rooms/statuses/methods/get/index.md
