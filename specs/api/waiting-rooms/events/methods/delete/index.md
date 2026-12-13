---
title: "Delete event"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete event

Path: API Reference › Waiting Rooms › Events

`DELETE /zones/{zone_id}/waiting_rooms/{waiting_room_id}/events/{event_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/waiting_rooms/{waiting_room_id}/events/{event_id}`

Deletes an event for a waiting room.

Accepted token permissions (at least one required): `Waiting Rooms Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `event_id` (`waiting-room-delete-event.path.event_id`; string, required)
  - example: `"25756b2dfe6e378a06b033b670413757"`
- `waiting_room_id` (`waiting-room-delete-event.path.waiting_room_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`
- `zone_id` (`waiting-room-delete-event.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf waiting-rooms events delete <event-id> \
    --waiting-room-id <waiting-room-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/waiting_rooms/$WAITING_ROOM_ID/events/$EVENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const event = await client.waitingRooms.events.delete('25756b2dfe6e378a06b033b670413757', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  waiting_room_id: '699d98642c564d2e855e9661899b7252',
});

console.log(event.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
event = client.waiting_rooms.events.delete(
    event_id="25756b2dfe6e378a06b033b670413757",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    waiting_room_id="699d98642c564d2e855e9661899b7252",
)
print(event.id)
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
  event, err := client.WaitingRooms.Events.Delete(
    context.TODO(),
    "699d98642c564d2e855e9661899b7252",
    "25756b2dfe6e378a06b033b670413757",
    waiting_rooms.EventDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", event.ID)
}

```

### Terraform

```terraform
resource "cloudflare_waiting_room_event" "example_waiting_room_event" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  waiting_room_id = "699d98642c564d2e855e9661899b7252"
  event_end_time = "2021-09-28T17:00:00Z"
  event_start_time = "2021-09-28T15:30:00Z"
  name = "production_webinar_event"
  custom_page_html = "{{#waitTimeKnown}} {{waitTime}} mins {{/waitTimeKnown}} {{^waitTimeKnown}} Event is prequeueing / Queue all enabled {{/waitTimeKnown}}"
  description = "Production event - DO NOT MODIFY"
  disable_session_renewal = true
  new_users_per_minute = 200
  prequeue_start_time = "2021-09-28T15:00:00Z"
  queueing_method = "random"
  session_duration = 1
  shuffle_at_event_start = true
  suspended = true
  total_active_users = 200
  turnstile_action = "log"
  turnstile_mode = "off"
}

# Import an existing cloudflare_waiting_room_event:
# terraform import cloudflare_waiting_room_event.example '<zone_id>/<waiting_room_id>/<event_id>'
```

## Responses

### 200

Delete event response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "25756b2dfe6e378a06b033b670413757"
  },
  "success": true
}
```

- `errors` (`waiting-room-delete-event.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waiting-room-delete-event.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waiting-room-delete-event.response.200.errors.message`; string, required)
  - `documentation_url` (`waiting-room-delete-event.response.200.errors.documentation_url`; string, optional)
  - `source` (`waiting-room-delete-event.response.200.errors.source`; object, optional)
    - `pointer` (`waiting-room-delete-event.response.200.errors.source.pointer`; string, optional)
- `messages` (`waiting-room-delete-event.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waiting-room-delete-event.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waiting-room-delete-event.response.200.messages.message`; string, required)
  - `documentation_url` (`waiting-room-delete-event.response.200.messages.documentation_url`; string, optional)
  - `source` (`waiting-room-delete-event.response.200.messages.source`; object, optional)
    - `pointer` (`waiting-room-delete-event.response.200.messages.source.pointer`; string, optional)
- `result` (`waiting-room-delete-event.response.200.result`; object, required)
  - `id` (`waiting-room-delete-event.response.200.result.id`; string, optional)
    - example: `"25756b2dfe6e378a06b033b670413757"`
- `success` (`waiting-room-delete-event.response.200.success`; boolean, required)

### 4XX

Delete event response failure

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

- `errors` (`waiting-room-delete-event.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waiting-room-delete-event.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waiting-room-delete-event.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waiting-room-delete-event.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/waiting-rooms/events/methods/delete/index.md
