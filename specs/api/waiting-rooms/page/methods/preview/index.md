---
title: "Create a custom waiting room page preview"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a custom waiting room page preview

Path: API Reference › Waiting Rooms › Page

`POST /zones/{zone_id}/waiting_rooms/preview`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/waiting_rooms/preview`

Creates a waiting room page preview. Upload a custom waiting room page for preview. You will receive a preview URL in the form `http://waitingrooms.dev/preview/<uuid>`. You can use the following query parameters to change the state of the preview:
1. `force_queue`: Boolean indicating if all users will be queued in the waiting room and no one will be let into the origin website (also known as queueAll).
2. `queue_is_full`: Boolean indicating if the waiting room's queue is currently full and not accepting new users at the moment.
3. `queueing_method`: The queueing method currently used by the waiting room.
	- **fifo** indicates a FIFO queue.
	- **random** indicates a Random queue.
	- **passthrough** indicates a Passthrough queue. Keep in mind that the waiting room page will only be displayed if `force_queue=true` or `event=prequeueing` — for other cases the request will pass through to the origin. For our preview, this will be a fake origin website returning \"Welcome\". 
	- **reject** indicates a Reject queue.
4. `event`: Used to preview a waiting room event.
	- **none** indicates no event is occurring.
	- **prequeueing** indicates that an event is prequeueing (between `prequeue_start_time` and `event_start_time`).
	- **started** indicates that an event has started (between `event_start_time` and `event_end_time`).
5. `shuffle_at_event_start`: Boolean indicating if the event will shuffle users in the prequeue when it starts. This can only be set to **true** if an event is active (`event` is not **none**).

For example, you can make a request to `http://waitingrooms.dev/preview/<uuid>?force_queue=false&queue_is_full=false&queueing_method=random&event=started&shuffle_at_event_start=true`
6. `waitTime`: Non-zero, positive integer indicating the estimated wait time in minutes. The default value is 10 minutes.

For example, you can make a request to `http://waitingrooms.dev/preview/<uuid>?waitTime=50` to configure the estimated wait time as 50 minutes.

Accepted token permissions (at least one required): `Waiting Rooms Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`waiting-room-create-a-custom-waiting-room-page-preview.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `custom_html` (`waiting-room-create-a-custom-waiting-room-page-preview.custom_html`; string, required) — Only available for the Waiting Room Advanced subscription. This is a template html file that will be rendered at the edge. If no custom_page_html is provided, the default waiting room will be used. The template is based on mustache ( https://mustache.github.io/ ). There are several variables that are evaluated by the Cloudflare edge: 1. {{`waitTimeKnown`}} Acts like a boolean value that indicates the behavior to take when wait time is not available, for instance when queue_all is **true**. 2. {{`waitTimeFormatted`}} Estimated wait time for the user. For example, five minutes. Alternatively, you can use: 3. {{`waitTime`}} Number of minutes of estimated wait for a user. 4. {{`waitTimeHours`}} Number of hours of estimated wait for a user (`Math.floor(waitTime/60)`). 5. {{`waitTimeHourMinutes`}} Number of minutes above the `waitTimeHours` value (`waitTime%60`). 6. {{`queueIsFull`}} Changes to **true** when no more people can be added to the queue. To view the full list of variables, look at the `cfWaitingRoom` object described under the `json_response_enabled` property in other Waiting Room API calls.
  - default: `""` · example: `"{{#waitTimeKnown}} {{waitTime}} mins {{/waitTimeKnown}} {{^waitTimeKnown}} Queue all enabled {{/waitTimeKnown}}"`

## Example request

```json
{
  "custom_html": "{{#waitTimeKnown}} {{waitTime}} mins {{/waitTimeKnown}} {{^waitTimeKnown}} Queue all enabled {{/waitTimeKnown}}"
}
```

## Code samples

### cf CLI

```cf
cf waiting-rooms page preview \
    --custom-html <custom-html>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/waiting_rooms/preview \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"custom_html":"{{#waitTimeKnown}} {{waitTime}} mins {{/waitTimeKnown}} {{^waitTimeKnown}} Queue all enabled {{/waitTimeKnown}}"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.waitingRooms.page.preview({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  custom_html:
    '{{#waitTimeKnown}} {{waitTime}} mins {{/waitTimeKnown}} {{^waitTimeKnown}} Queue all enabled {{/waitTimeKnown}}',
});

console.log(response.preview_url);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.waiting_rooms.page.preview(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    custom_html="{{#waitTimeKnown}} {{waitTime}} mins {{/waitTimeKnown}} {{^waitTimeKnown}} Queue all enabled {{/waitTimeKnown}}",
)
print(response.preview_url)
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
  response, err := client.WaitingRooms.Page.Preview(context.TODO(), waiting_rooms.PagePreviewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    CustomHTML: cloudflare.F("{{#waitTimeKnown}} {{waitTime}} mins {{/waitTimeKnown}} {{^waitTimeKnown}} Queue all enabled {{/waitTimeKnown}}"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.PreviewURL)
}

```

## Responses

### 200

Create a custom waiting room page preview response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "preview_url": "http://waitingrooms.dev/preview/35af8c12-6d68-4608-babb-b53435a5ddfb"
  },
  "success": true
}
```

- `errors` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.errors.message`; string, required)
  - `documentation_url` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.errors.documentation_url`; string, optional)
  - `source` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.errors.source`; object, optional)
    - `pointer` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.errors.source.pointer`; string, optional)
- `messages` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.messages.message`; string, required)
  - `documentation_url` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.messages.documentation_url`; string, optional)
  - `source` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.messages.source`; object, optional)
    - `pointer` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.messages.source.pointer`; string, optional)
- `result` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.result`; object, required)
  - `preview_url` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.result.preview_url`; string, optional) — URL where the custom waiting room page can temporarily be previewed.
    - example: `"http://waitingrooms.dev/preview/35af8c12-6d68-4608-babb-b53435a5ddfb"`
- `success` (`waiting-room-create-a-custom-waiting-room-page-preview.response.200.success`; boolean, required)

### 4XX

Create a custom waiting room page preview response failure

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

- `errors` (`waiting-room-create-a-custom-waiting-room-page-preview.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waiting-room-create-a-custom-waiting-room-page-preview.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waiting-room-create-a-custom-waiting-room-page-preview.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waiting-room-create-a-custom-waiting-room-page-preview.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/waiting-rooms/page/methods/preview/index.md
