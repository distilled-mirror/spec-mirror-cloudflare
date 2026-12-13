---
title: "Update zone-level Waiting Room settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update zone-level Waiting Room settings

Path: API Reference › Waiting Rooms › Settings

`PUT /zones/{zone_id}/waiting_rooms/settings`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/waiting_rooms/settings`

Replace zone-level Waiting Room settings.

Accepted token permissions (at least one required): `Waiting Rooms Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`waiting-room-update-zone-settings.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `search_engine_crawler_bypass` (`waiting-room-update-zone-settings.search_engine_crawler_bypass`; boolean, optional) — Whether to allow verified search engine crawlers to bypass all waiting rooms on this zone. Verified search engine crawlers will not be tracked or counted by the waiting room system, and will not appear in waiting room analytics.
  - default: `false` · example: `true`

## Example request

```json
{
  "search_engine_crawler_bypass": true
}
```

## Code samples

### cf CLI

```cf
cf waiting-rooms settings update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/waiting_rooms/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"search_engine_crawler_bypass":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const setting = await client.waitingRooms.settings.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(setting.search_engine_crawler_bypass);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
setting = client.waiting_rooms.settings.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(setting.search_engine_crawler_bypass)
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
  setting, err := client.WaitingRooms.Settings.Update(context.TODO(), waiting_rooms.SettingUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", setting.SearchEngineCrawlerBypass)
}

```

### Terraform

```terraform
resource "cloudflare_waiting_room_settings" "example_waiting_room_settings" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  search_engine_crawler_bypass = true
}

# Import an existing cloudflare_waiting_room_settings:
# terraform import cloudflare_waiting_room_settings.example '<zone_id>'
```

## Responses

### 200

The updated zone-level Waiting Room settings

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "search_engine_crawler_bypass": true
  },
  "success": true
}
```

- `errors` (`waiting-room-update-zone-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waiting-room-update-zone-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waiting-room-update-zone-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`waiting-room-update-zone-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`waiting-room-update-zone-settings.response.200.errors.source`; object, optional)
    - `pointer` (`waiting-room-update-zone-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`waiting-room-update-zone-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waiting-room-update-zone-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waiting-room-update-zone-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`waiting-room-update-zone-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`waiting-room-update-zone-settings.response.200.messages.source`; object, optional)
    - `pointer` (`waiting-room-update-zone-settings.response.200.messages.source.pointer`; string, optional)
- `result` (`waiting-room-update-zone-settings.response.200.result`; object, required)
  - `search_engine_crawler_bypass` (`waiting-room-update-zone-settings.response.200.result.search_engine_crawler_bypass`; boolean, required) — Whether to allow verified search engine crawlers to bypass all waiting rooms on this zone. Verified search engine crawlers will not be tracked or counted by the waiting room system, and will not appear in waiting room analytics.
    - default: `false` · example: `true`
- `success` (`waiting-room-update-zone-settings.response.200.success`; boolean, required)

### 4XX

The zone-level Waiting Room settings response failure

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

- `errors` (`waiting-room-update-zone-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waiting-room-update-zone-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waiting-room-update-zone-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waiting-room-update-zone-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/waiting-rooms/settings/methods/update/index.md
