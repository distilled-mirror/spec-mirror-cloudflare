---
title: "Update event"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update event

Path: API Reference › Waiting Rooms › Events

`PUT /zones/{zone_id}/waiting_rooms/{waiting_room_id}/events/{event_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/waiting_rooms/{waiting_room_id}/events/{event_id}`

Updates a configured event for a waiting room.

Accepted token permissions (at least one required): `Waiting Rooms Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `event_id` (`waiting-room-update-event.path.event_id`; string, required)
  - example: `"25756b2dfe6e378a06b033b670413757"`
- `waiting_room_id` (`waiting-room-update-event.path.waiting_room_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`
- `zone_id` (`waiting-room-update-event.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `event_end_time` (`waiting-room-update-event.event_end_time`; string, required) — An ISO 8601 timestamp that marks the end of the event.
  - example: `"2021-09-28T17:00:00.000Z"`
- `event_start_time` (`waiting-room-update-event.event_start_time`; string, required) — An ISO 8601 timestamp that marks the start of the event. At this time, queued users will be processed with the event's configuration. The start time must be at least one minute before `event_end_time`.
  - example: `"2021-09-28T15:30:00.000Z"`
- `name` (`waiting-room-update-event.name`; string, required) — A unique name to identify the event. Only alphanumeric characters, hyphens and underscores are allowed.
  - example: `"production_webinar_event"`
- `custom_page_html` (`waiting-room-update-event.custom_page_html`; string, optional, nullable) — If set, the event will override the waiting room's `custom_page_html` property while it is active. If null, the event will inherit it.
  - example: `"{{#waitTimeKnown}} {{waitTime}} mins {{/waitTimeKnown}} {{^waitTimeKnown}} Event is prequeueing / Queue all enabled {{/waitTimeKnown}}"`
- `description` (`waiting-room-update-event.description`; string, optional) — A note that you can use to add more details about the event.
  - default: `""` · example: `"Production event - DO NOT MODIFY"`
- `disable_session_renewal` (`waiting-room-update-event.disable_session_renewal`; boolean, optional, nullable) — If set, the event will override the waiting room's `disable_session_renewal` property while it is active. If null, the event will inherit it.
- `new_users_per_minute` (`waiting-room-update-event.new_users_per_minute`; integer, optional, nullable) — If set, the event will override the waiting room's `new_users_per_minute` property while it is active. If null, the event will inherit it. This can only be set if the event's `total_active_users` property is also set.
  - maximum: `2147483647` · minimum: `200`
- `prequeue_start_time` (`waiting-room-update-event.prequeue_start_time`; string, optional, nullable) — An ISO 8601 timestamp that marks when to begin queueing all users before the event starts. The prequeue must start at least five minutes before `event_start_time`.
  - example: `"2021-09-28T15:00:00.000Z"`
- `queueing_method` (`waiting-room-update-event.queueing_method`; string, optional, nullable) — If set, the event will override the waiting room's `queueing_method` property while it is active. If null, the event will inherit it.
  - example: `"random"`
- `session_duration` (`waiting-room-update-event.session_duration`; integer, optional, nullable) — If set, the event will override the waiting room's `session_duration` property while it is active. If null, the event will inherit it.
  - maximum: `30` · minimum: `1`
- `shuffle_at_event_start` (`waiting-room-update-event.shuffle_at_event_start`; boolean, optional) — If enabled, users in the prequeue will be shuffled randomly at the `event_start_time`. Requires that `prequeue_start_time` is not null. This is useful for situations when many users will join the event prequeue at the same time and you want to shuffle them to ensure fairness. Naturally, it makes the most sense to enable this feature when the `queueing_method` during the event respects ordering such as **fifo**, or else the shuffling may be unnecessary.
  - default: `false`
- `suspended` (`waiting-room-update-event.suspended`; boolean, optional) — Suspends or allows an event. If set to `true`, the event is ignored and traffic will be handled based on the waiting room configuration.
  - default: `false`
- `total_active_users` (`waiting-room-update-event.total_active_users`; integer, optional, nullable) — If set, the event will override the waiting room's `total_active_users` property while it is active. If null, the event will inherit it. This can only be set if the event's `new_users_per_minute` property is also set.
  - maximum: `2147483647` · minimum: `200`
- `turnstile_action` (`waiting-room-update-event.turnstile_action`; string, optional, nullable) — If set, the event will override the waiting room's `turnstile_action` property while it is active. If null, the event will inherit it.
  - one of `"log"`, `"infinite_queue"`
- `turnstile_mode` (`waiting-room-update-event.turnstile_mode`; string, optional, nullable) — If set, the event will override the waiting room's `turnstile_mode` property while it is active. If null, the event will inherit it.
  - one of `"off"`, `"invisible"`, `"visible_non_interactive"`, `"visible_managed"`

## Example request

```json
{
  "custom_page_html": "{{#waitTimeKnown}} {{waitTime}} mins {{/waitTimeKnown}} {{^waitTimeKnown}} Event is prequeueing / Queue all enabled {{/waitTimeKnown}}",
  "description": "Production event - DO NOT MODIFY",
  "disable_session_renewal": true,
  "event_end_time": "2021-09-28T17:00:00.000Z",
  "event_start_time": "2021-09-28T15:30:00.000Z",
  "name": "production_webinar_event",
  "new_users_per_minute": 200,
  "prequeue_start_time": "2021-09-28T15:00:00.000Z",
  "queueing_method": "random",
  "session_duration": 1,
  "shuffle_at_event_start": false,
  "suspended": false,
  "total_active_users": 200,
  "turnstile_action": "log",
  "turnstile_mode": "off"
}
```

## Code samples

### cf CLI

```cf
cf waiting-rooms events update <event-id> \
    --waiting-room-id <waiting-room-id> \
    --event-end-time <event-end-time> \
    --event-start-time <event-start-time> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/waiting_rooms/$WAITING_ROOM_ID/events/$EVENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"event_end_time":"2021-09-28T17:00:00.000Z","event_start_time":"2021-09-28T15:30:00.000Z","name":"production_webinar_event"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const event = await client.waitingRooms.events.update('25756b2dfe6e378a06b033b670413757', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  waiting_room_id: '699d98642c564d2e855e9661899b7252',
  event_end_time: '2021-09-28T17:00:00Z',
  event_start_time: '2021-09-28T15:30:00Z',
  name: 'production_webinar_event',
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
event = client.waiting_rooms.events.update(
    event_id="25756b2dfe6e378a06b033b670413757",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    waiting_room_id="699d98642c564d2e855e9661899b7252",
    event_end_time="2021-09-28T17:00:00Z",
    event_start_time="2021-09-28T15:30:00Z",
    name="production_webinar_event",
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
  event, err := client.WaitingRooms.Events.Update(
    context.TODO(),
    "699d98642c564d2e855e9661899b7252",
    "25756b2dfe6e378a06b033b670413757",
    waiting_rooms.EventUpdateParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      EventQuery: waiting_rooms.EventQueryParam{
        EventEndTime: cloudflare.F("2021-09-28T17:00:00Z"),
        EventStartTime: cloudflare.F("2021-09-28T15:30:00Z"),
        Name: cloudflare.F("production_webinar_event"),
      },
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

Update event response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "created_on": "2014-01-01T05:20:00.12345Z",
    "custom_page_html": "{{#waitTimeKnown}} {{waitTime}} mins {{/waitTimeKnown}} {{^waitTimeKnown}} Event is prequeueing / Queue all enabled {{/waitTimeKnown}}",
    "description": "Production event - DO NOT MODIFY",
    "disable_session_renewal": true,
    "event_end_time": "2021-09-28T17:00:00.000Z",
    "event_start_time": "2021-09-28T15:30:00.000Z",
    "id": "25756b2dfe6e378a06b033b670413757",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "name": "production_webinar_event",
    "new_users_per_minute": 200,
    "prequeue_start_time": "2021-09-28T15:00:00.000Z",
    "queueing_method": "random",
    "session_duration": 1,
    "shuffle_at_event_start": false,
    "suspended": false,
    "total_active_users": 200,
    "turnstile_action": "log",
    "turnstile_mode": "off"
  },
  "success": true
}
```

- `errors` (`waiting-room-update-event.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waiting-room-update-event.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waiting-room-update-event.response.200.errors.message`; string, required)
  - `documentation_url` (`waiting-room-update-event.response.200.errors.documentation_url`; string, optional)
  - `source` (`waiting-room-update-event.response.200.errors.source`; object, optional)
    - `pointer` (`waiting-room-update-event.response.200.errors.source.pointer`; string, optional)
- `messages` (`waiting-room-update-event.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waiting-room-update-event.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waiting-room-update-event.response.200.messages.message`; string, required)
  - `documentation_url` (`waiting-room-update-event.response.200.messages.documentation_url`; string, optional)
  - `source` (`waiting-room-update-event.response.200.messages.source`; object, optional)
    - `pointer` (`waiting-room-update-event.response.200.messages.source.pointer`; string, optional)
- `result` (`waiting-room-update-event.response.200.result`; object, required)
  - `created_on` (`waiting-room-update-event.response.200.result.created_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `custom_page_html` (`waiting-room-update-event.response.200.result.custom_page_html`; string, optional, nullable) — If set, the event will override the waiting room's `custom_page_html` property while it is active. If null, the event will inherit it.
    - example: `"{{#waitTimeKnown}} {{waitTime}} mins {{/waitTimeKnown}} {{^waitTimeKnown}} Event is prequeueing / Queue all enabled {{/waitTimeKnown}}"`
  - `description` (`waiting-room-update-event.response.200.result.description`; string, optional) — A note that you can use to add more details about the event.
    - default: `""` · example: `"Production event - DO NOT MODIFY"`
  - `disable_session_renewal` (`waiting-room-update-event.response.200.result.disable_session_renewal`; boolean, optional, nullable) — If set, the event will override the waiting room's `disable_session_renewal` property while it is active. If null, the event will inherit it.
  - `event_end_time` (`waiting-room-update-event.response.200.result.event_end_time`; string, optional) — An ISO 8601 timestamp that marks the end of the event.
    - example: `"2021-09-28T17:00:00.000Z"`
  - `event_start_time` (`waiting-room-update-event.response.200.result.event_start_time`; string, optional) — An ISO 8601 timestamp that marks the start of the event. At this time, queued users will be processed with the event's configuration. The start time must be at least one minute before `event_end_time`.
    - example: `"2021-09-28T15:30:00.000Z"`
  - `id` (`waiting-room-update-event.response.200.result.id`; string, optional)
    - example: `"25756b2dfe6e378a06b033b670413757"`
  - `modified_on` (`waiting-room-update-event.response.200.result.modified_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`waiting-room-update-event.response.200.result.name`; string, optional) — A unique name to identify the event. Only alphanumeric characters, hyphens and underscores are allowed.
    - example: `"production_webinar_event"`
  - `new_users_per_minute` (`waiting-room-update-event.response.200.result.new_users_per_minute`; integer, optional, nullable) — If set, the event will override the waiting room's `new_users_per_minute` property while it is active. If null, the event will inherit it. This can only be set if the event's `total_active_users` property is also set.
    - maximum: `2147483647` · minimum: `200`
  - `prequeue_start_time` (`waiting-room-update-event.response.200.result.prequeue_start_time`; string, optional, nullable) — An ISO 8601 timestamp that marks when to begin queueing all users before the event starts. The prequeue must start at least five minutes before `event_start_time`.
    - example: `"2021-09-28T15:00:00.000Z"`
  - `queueing_method` (`waiting-room-update-event.response.200.result.queueing_method`; string, optional, nullable) — If set, the event will override the waiting room's `queueing_method` property while it is active. If null, the event will inherit it.
    - example: `"random"`
  - `session_duration` (`waiting-room-update-event.response.200.result.session_duration`; integer, optional, nullable) — If set, the event will override the waiting room's `session_duration` property while it is active. If null, the event will inherit it.
    - maximum: `30` · minimum: `1`
  - `shuffle_at_event_start` (`waiting-room-update-event.response.200.result.shuffle_at_event_start`; boolean, optional) — If enabled, users in the prequeue will be shuffled randomly at the `event_start_time`. Requires that `prequeue_start_time` is not null. This is useful for situations when many users will join the event prequeue at the same time and you want to shuffle them to ensure fairness. Naturally, it makes the most sense to enable this feature when the `queueing_method` during the event respects ordering such as **fifo**, or else the shuffling may be unnecessary.
    - default: `false`
  - `suspended` (`waiting-room-update-event.response.200.result.suspended`; boolean, optional) — Suspends or allows an event. If set to `true`, the event is ignored and traffic will be handled based on the waiting room configuration.
    - default: `false`
  - `total_active_users` (`waiting-room-update-event.response.200.result.total_active_users`; integer, optional, nullable) — If set, the event will override the waiting room's `total_active_users` property while it is active. If null, the event will inherit it. This can only be set if the event's `new_users_per_minute` property is also set.
    - maximum: `2147483647` · minimum: `200`
  - `turnstile_action` (`waiting-room-update-event.response.200.result.turnstile_action`; string, optional, nullable) — If set, the event will override the waiting room's `turnstile_action` property while it is active. If null, the event will inherit it.
    - one of `"log"`, `"infinite_queue"`
  - `turnstile_mode` (`waiting-room-update-event.response.200.result.turnstile_mode`; string, optional, nullable) — If set, the event will override the waiting room's `turnstile_mode` property while it is active. If null, the event will inherit it.
    - one of `"off"`, `"invisible"`, `"visible_non_interactive"`, `"visible_managed"`
- `success` (`waiting-room-update-event.response.200.success`; boolean, required)

### 4XX

Update event response failure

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

- `errors` (`waiting-room-update-event.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waiting-room-update-event.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waiting-room-update-event.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waiting-room-update-event.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/waiting-rooms/events/methods/update/index.md
