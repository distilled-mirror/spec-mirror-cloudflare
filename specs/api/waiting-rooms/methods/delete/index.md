---
title: "Delete waiting room"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete waiting room

Path: API Reference › Waiting Rooms

`DELETE /zones/{zone_id}/waiting_rooms/{waiting_room_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/waiting_rooms/{waiting_room_id}`

Deletes a waiting room.

Accepted token permissions (at least one required): `Waiting Rooms Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `waiting_room_id` (`waiting-room-delete-waiting-room.path.waiting_room_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`
- `zone_id` (`waiting-room-delete-waiting-room.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf waiting-rooms delete <waiting-room-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/waiting_rooms/$WAITING_ROOM_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const waitingRoom = await client.waitingRooms.delete('699d98642c564d2e855e9661899b7252', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(waitingRoom.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
waiting_room = client.waiting_rooms.delete(
    waiting_room_id="699d98642c564d2e855e9661899b7252",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(waiting_room.id)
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
  waitingRoom, err := client.WaitingRooms.Delete(
    context.TODO(),
    "699d98642c564d2e855e9661899b7252",
    waiting_rooms.WaitingRoomDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", waitingRoom.ID)
}

```

### Terraform

```terraform
resource "cloudflare_waiting_room" "example_waiting_room" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  host = "shop.example.com"
  name = "production_webinar"
  new_users_per_minute = 200
  total_active_users = 200
  additional_routes = [{
    host = "shop2.example.com"
    path = "/shop2/checkout"
  }]
  cookie_attributes = {
    samesite = "auto"
    secure = "auto"
  }
  cookie_suffix = "abcd"
  custom_page_html = "{{#waitTimeKnown}} {{waitTime}} mins {{/waitTimeKnown}} {{^waitTimeKnown}} Queue all enabled {{/waitTimeKnown}}"
  default_template_language = "es-ES"
  description = "Production - DO NOT MODIFY"
  disable_session_renewal = false
  enabled_origin_commands = ["revoke"]
  json_response_enabled = false
  path = "/shop/checkout"
  queue_all = true
  queueing_method = "fifo"
  queueing_status_code = 202
  session_duration = 1
  suspended = true
  turnstile_action = "log"
  turnstile_mode = "off"
}

# Import an existing cloudflare_waiting_room:
# terraform import cloudflare_waiting_room.example '<zone_id>/<waiting_room_id>'
```

## Responses

### 200

Delete waiting room response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "699d98642c564d2e855e9661899b7252"
  },
  "success": true
}
```

- `errors` (`waiting-room-delete-waiting-room.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waiting-room-delete-waiting-room.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waiting-room-delete-waiting-room.response.200.errors.message`; string, required)
  - `documentation_url` (`waiting-room-delete-waiting-room.response.200.errors.documentation_url`; string, optional)
  - `source` (`waiting-room-delete-waiting-room.response.200.errors.source`; object, optional)
    - `pointer` (`waiting-room-delete-waiting-room.response.200.errors.source.pointer`; string, optional)
- `messages` (`waiting-room-delete-waiting-room.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waiting-room-delete-waiting-room.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waiting-room-delete-waiting-room.response.200.messages.message`; string, required)
  - `documentation_url` (`waiting-room-delete-waiting-room.response.200.messages.documentation_url`; string, optional)
  - `source` (`waiting-room-delete-waiting-room.response.200.messages.source`; object, optional)
    - `pointer` (`waiting-room-delete-waiting-room.response.200.messages.source.pointer`; string, optional)
- `result` (`waiting-room-delete-waiting-room.response.200.result`; object, required)
  - `id` (`waiting-room-delete-waiting-room.response.200.result.id`; string, optional)
    - example: `"699d98642c564d2e855e9661899b7252"`
- `success` (`waiting-room-delete-waiting-room.response.200.success`; boolean, required)

### 4XX

Delete waiting room response failure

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

- `errors` (`waiting-room-delete-waiting-room.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waiting-room-delete-waiting-room.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waiting-room-delete-waiting-room.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waiting-room-delete-waiting-room.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/waiting-rooms/methods/delete/index.md
