---
title: "Add a webhook"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add a webhook

Path: API Reference › Realtime › Kit › Webhooks

`POST /accounts/{account_id}/realtime/kit/{app_id}/webhooks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/webhooks`

Adds a new webhook to an App.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`addWebhook.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`addWebhook.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`

## Request body

_Required._

- `events` (`addWebhook.events`; array of string, required) — Events that this webhook will get triggered by
  - one of `"meeting.started"`, `"meeting.ended"`, `"meeting.participantJoined"`, `"meeting.participantLeft"`, `"meeting.chatSynced"`, `"recording.statusUpdate"`, `"livestreaming.statusUpdate"`, `"meeting.transcript"`, `"meeting.summary"` · example: `["meeting.started","meeting.ended","meeting.participantJoined","meeting.participantLeft","meeting.chatSynced","recording.statusUpdate","livestreaming.statusUpdate","meeting.transcript","meeting.summary"]`
- `name` (`addWebhook.name`; string, required) — Name of the webhook
  - example: `"All events webhook"`
- `url` (`addWebhook.url`; string, required) — URL this webhook will send events to
  - format: `uri` · example: `"https://webhook.site/b23a5bbd-c7b0-4ced-a9e2-78ae7889897e"`
- `enabled` (`addWebhook.enabled`; boolean, optional) — Set whether or not the webhook should be active when created
  - default: `true`

## Example request

```json
{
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
  "name": "All events webhook",
  "url": "https://webhook.site/b23a5bbd-c7b0-4ced-a9e2-78ae7889897e"
}
```

## Code samples

### cf CLI

```cf
cf realtime kit webhooks create <app-id> \
    --events <events> \
    --name <name> \
    --url <url>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/webhooks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"events":["meeting.started","meeting.ended","meeting.participantJoined","meeting.participantLeft","meeting.chatSynced","recording.statusUpdate","livestreaming.statusUpdate","meeting.transcript","meeting.summary"],"name":"All events webhook","url":"https://webhook.site/b23a5bbd-c7b0-4ced-a9e2-78ae7889897e"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.webhooks.createWebhook(
  '14a396e7-ca44-4937-bf1f-050a69118543',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    events: [
      'meeting.started',
      'meeting.ended',
      'meeting.participantJoined',
      'meeting.participantLeft',
      'meeting.chatSynced',
      'recording.statusUpdate',
      'livestreaming.statusUpdate',
      'meeting.transcript',
      'meeting.summary',
    ],
    name: 'All events webhook',
    url: 'https://webhook.site/b23a5bbd-c7b0-4ced-a9e2-78ae7889897e',
  },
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
response = client.realtime_kit.webhooks.create_webhook(
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    events=["meeting.started", "meeting.ended", "meeting.participantJoined", "meeting.participantLeft", "meeting.chatSynced", "recording.statusUpdate", "livestreaming.statusUpdate", "meeting.transcript", "meeting.summary"],
    name="All events webhook",
    url="https://webhook.site/b23a5bbd-c7b0-4ced-a9e2-78ae7889897e",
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
  response, err := client.RealtimeKit.Webhooks.NewWebhook(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    realtime_kit.WebhookNewWebhookParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Events: cloudflare.F([]realtime_kit.WebhookNewWebhookParamsEvent{realtime_kit.WebhookNewWebhookParamsEventMeetingStarted, realtime_kit.WebhookNewWebhookParamsEventMeetingEnded, realtime_kit.WebhookNewWebhookParamsEventMeetingParticipantJoined, realtime_kit.WebhookNewWebhookParamsEventMeetingParticipantLeft, realtime_kit.WebhookNewWebhookParamsEventMeetingChatSynced, realtime_kit.WebhookNewWebhookParamsEventRecordingStatusUpdate, realtime_kit.WebhookNewWebhookParamsEventLivestreamingStatusUpdate, realtime_kit.WebhookNewWebhookParamsEventMeetingTranscript, realtime_kit.WebhookNewWebhookParamsEventMeetingSummary}),
      Name: cloudflare.F("All events webhook"),
      URL: cloudflare.F("https://webhook.site/b23a5bbd-c7b0-4ced-a9e2-78ae7889897e"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Data)
}

```

## Responses

### 201

Webhook registered successfully

#### Example

```json
{
  "data": {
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
  },
  "success": true
}
```

- `data` (`addWebhook.response.201.data`; object, required)
  - `created_at` (`addWebhook.response.201.data.created_at`; string, required) — Timestamp when this webhook was created
    - format: `date-time` · example: `"2022-05-28T07:01:53.075Z"`
  - `enabled` (`addWebhook.response.201.data.enabled`; boolean, required) — Set to true if the webhook is active
  - `events` (`addWebhook.response.201.data.events`; array of string, required) — Events this webhook will send updates for
    - one of `"meeting.started"`, `"meeting.ended"`, `"meeting.participantJoined"`, `"meeting.participantLeft"`, `"meeting.chatSynced"`, `"recording.statusUpdate"`, `"livestreaming.statusUpdate"`, `"meeting.transcript"`, `"meeting.summary"` · example: `["meeting.started","meeting.ended","meeting.participantJoined","meeting.participantLeft","meeting.chatSynced","recording.statusUpdate","livestreaming.statusUpdate","meeting.transcript","meeting.summary"]`
  - `id` (`addWebhook.response.201.data.id`; string, required) — ID of the webhook
    - format: `uuid` · example: `"0d1f069d-43bb-489a-ad8c-7eb95592ba8e"`
  - `name` (`addWebhook.response.201.data.name`; string, required) — Name of the webhook
    - example: `"All events webhook"`
  - `updated_at` (`addWebhook.response.201.data.updated_at`; string, required) — Timestamp when this webhook was updated
    - format: `date-time` · example: `"2022-05-28T07:01:53.075Z"`
  - `url` (`addWebhook.response.201.data.url`; string, required) — URL the webhook will send events to
    - format: `uri` · example: `"https://webhook.site/b23a5bbd-c7b0-4ced-a9e2-78ae7889897e"`
- `success` (`addWebhook.response.201.success`; boolean, required)
  - example: `true`

### 400

Error - malformed request

#### Example

```json
{
  "error": {
    "code": 400,
    "message": "BAD_REQUEST: \"name\" is required"
  },
  "success": false
}
```

- `error` (`addWebhook.response.400.error`; object, required) — Object containing details of the error that occurred
  - `code` (`addWebhook.response.400.error.code`; number, required) — Error code
    - example: `404`
  - `message` (`addWebhook.response.400.error.message`; string, required) — Error message
    - example: `"Error: resource not found"`
- `success` (`addWebhook.response.400.success`; boolean, required) — Whether the operation succeeded or not
  - example: `false`

### 401

Invalid credentials

#### Example

```json
"{\n  message: \"Unauthorized\"\n}\n"
```


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/webhooks/methods/create/index.md
