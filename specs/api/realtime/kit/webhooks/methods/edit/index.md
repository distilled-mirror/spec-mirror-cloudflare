---
title: "Edit a webhook"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit a webhook

Path: API Reference › Realtime › Kit › Webhooks

`PATCH /accounts/{account_id}/realtime/kit/{app_id}/webhooks/{webhook_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/webhooks/{webhook_id}`

Edits the webhook details for the given webhook ID.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`editWebhook.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`editWebhook.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `webhook_id` (`editWebhook.path.webhook_id`; string, required) — ID of the webhook
  - format: `uuid`

## Request body

_Required._

- `enabled` (`editWebhook.enabled`; boolean, optional) — Omit to keep the current value.
- `events` (`editWebhook.events`; array of string, optional) — Events that the webhook will get triggered by
  - one of `"meeting.started"`, `"meeting.ended"`, `"meeting.participantJoined"`, `"meeting.participantLeft"`, `"recording.statusUpdate"`, `"livestreaming.statusUpdate"`, `"meeting.chatSynced"`, `"meeting.transcript"`, `"meeting.summary"`
- `name` (`editWebhook.name`; string, optional) — Name of the webhook
- `url` (`editWebhook.url`; string, optional) — URL the webhook will send events to
  - format: `uri` · example: `"https://webhook.site/b23a5bbd-c7b0-4ced-a9e2-78ae7889897e"`

## Example requests

### default

```json
{}
```

## Code samples

### cf CLI

```cf
cf realtime kit webhooks edit <webhook-id> \
    --app-id <app-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/webhooks/$WEBHOOK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.webhooks.editWebhook(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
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
response = client.realtime_kit.webhooks.edit_webhook(
    webhook_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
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
  response, err := client.RealtimeKit.Webhooks.EditWebhook(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.WebhookEditWebhookParams{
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
  "data": {
    "created_at": "2023-07-15T07:08:26.634Z",
    "enabled": true,
    "events": [
      "meeting.started"
    ],
    "id": "b6e0fd13-d7f4-4122-9ad5-7994b35d24b8",
    "name": "My Webhook",
    "updated_at": "2023-07-15T07:08:26.634Z",
    "url": "https://example.com/webhook"
  },
  "success": true
}
```

- `data` (`editWebhook.response.200.data`; object, required)
  - `created_at` (`editWebhook.response.200.data.created_at`; string, required) — Timestamp when this webhook was created
    - format: `date-time` · example: `"2022-05-28T07:01:53.075Z"`
  - `enabled` (`editWebhook.response.200.data.enabled`; boolean, required) — Set to true if the webhook is active
  - `events` (`editWebhook.response.200.data.events`; array of string, required) — Events this webhook will send updates for
    - one of `"meeting.started"`, `"meeting.ended"`, `"meeting.participantJoined"`, `"meeting.participantLeft"`, `"meeting.chatSynced"`, `"recording.statusUpdate"`, `"livestreaming.statusUpdate"`, `"meeting.transcript"`, `"meeting.summary"` · example: `["meeting.started","meeting.ended","meeting.participantJoined","meeting.participantLeft","meeting.chatSynced","recording.statusUpdate","livestreaming.statusUpdate","meeting.transcript","meeting.summary"]`
  - `id` (`editWebhook.response.200.data.id`; string, required) — ID of the webhook
    - format: `uuid` · example: `"0d1f069d-43bb-489a-ad8c-7eb95592ba8e"`
  - `name` (`editWebhook.response.200.data.name`; string, required) — Name of the webhook
    - example: `"All events webhook"`
  - `updated_at` (`editWebhook.response.200.data.updated_at`; string, required) — Timestamp when this webhook was updated
    - format: `date-time` · example: `"2022-05-28T07:01:53.075Z"`
  - `url` (`editWebhook.response.200.data.url`; string, required) — URL the webhook will send events to
    - format: `uri` · example: `"https://webhook.site/b23a5bbd-c7b0-4ced-a9e2-78ae7889897e"`
- `success` (`editWebhook.response.200.success`; boolean, required)
  - example: `true`

### 400

Error - malformed request

#### Example

```json
{
  "error": {
    "code": 400,
    "message": "BAD_REQUEST: \"id\" must be a valid GUID"
  },
  "success": false
}
```

- `error` (`editWebhook.response.400.error`; object, required) — Object containing details of the error that occurred
  - `code` (`editWebhook.response.400.error.code`; number, required) — Error code
    - example: `404`
  - `message` (`editWebhook.response.400.error.message`; string, required) — Error message
    - example: `"Error: resource not found"`
- `success` (`editWebhook.response.400.success`; boolean, required) — Whether the operation succeeded or not
  - example: `false`

### 401

Invalid credentials

#### Example

```json
"{\n  \"message\": \"Unauthorized\"\n}\n"
```


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/webhooks/methods/edit/index.md
