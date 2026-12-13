---
title: "Fetch all webhooks details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch all webhooks details

Path: API Reference › Realtime › Kit › Webhooks

`GET /accounts/{account_id}/realtime/kit/{app_id}/webhooks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/webhooks`

Returns details of all webhooks for an App.

Accepted token permissions (at least one required): `Realtime Read`, `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getAllWebhooks.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`getAllWebhooks.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`

## Code samples

### cf CLI

```cf
cf realtime kit webhooks list \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/webhooks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.webhooks.getWebhooks(
  '14a396e7-ca44-4937-bf1f-050a69118543',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(response.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.realtime_kit.webhooks.get_webhooks(
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.data)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/realtime_kit"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.RealtimeKit.Webhooks.GetWebhooks(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    realtime_kit.WebhookGetWebhooksParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Data)
}

```

## Responses

### 200

Operation successful

#### Example

```json
{
  "data": [
    {
      "created_at": "2022-05-28T07:01:53.075Z",
      "enabled": true,
      "events": [
        "meeting.started",
        "meeting.ended",
        "meeting.participantJoined",
        "meeting.participantLeft",
        "meeting.chatSynced",
        "recording.statusUpdate",
        "livestreaming.statusUpdate",
        "meeting.transcript",
        "meeting.summary"
      ],
      "id": "0d1f069d-43bb-489a-ad8c-7eb95592ba8e",
      "name": "All events webhook",
      "updated_at": "2022-05-28T07:01:53.075Z",
      "url": "https://webhook.site/b23a5bbd-c7b0-4ced-a9e2-78ae7889897e"
    }
  ],
  "success": true
}
```

- `data` (`getAllWebhooks.response.200.data`; array of object, required)
  - `created_at` (`getAllWebhooks.response.200.data.created_at`; string, required) — Timestamp when this webhook was created
    - format: `date-time` · example: `"2022-05-28T07:01:53.075Z"`
  - `enabled` (`getAllWebhooks.response.200.data.enabled`; boolean, required) — Set to true if the webhook is active
  - `events` (`getAllWebhooks.response.200.data.events`; array of string, required) — Events this webhook will send updates for
    - one of `"meeting.started"`, `"meeting.ended"`, `"meeting.participantJoined"`, `"meeting.participantLeft"`, `"meeting.chatSynced"`, `"recording.statusUpdate"`, `"livestreaming.statusUpdate"`, `"meeting.transcript"`, `"meeting.summary"` · example: `["meeting.started","meeting.ended","meeting.participantJoined","meeting.participantLeft","meeting.chatSynced","recording.statusUpdate","livestreaming.statusUpdate","meeting.transcript","meeting.summary"]`
  - `id` (`getAllWebhooks.response.200.data.id`; string, required) — ID of the webhook
    - format: `uuid` · example: `"0d1f069d-43bb-489a-ad8c-7eb95592ba8e"`
  - `name` (`getAllWebhooks.response.200.data.name`; string, required) — Name of the webhook
    - example: `"All events webhook"`
  - `updated_at` (`getAllWebhooks.response.200.data.updated_at`; string, required) — Timestamp when this webhook was updated
    - format: `date-time` · example: `"2022-05-28T07:01:53.075Z"`
  - `url` (`getAllWebhooks.response.200.data.url`; string, required) — URL the webhook will send events to
    - format: `uri` · example: `"https://webhook.site/b23a5bbd-c7b0-4ced-a9e2-78ae7889897e"`
- `success` (`getAllWebhooks.response.200.success`; boolean, required)
  - example: `true`

### 401

Invalid credentials

#### Example

```json
"{\n  message: \"Unauthorized\"\n}\n"
```


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/webhooks/methods/list/index.md
