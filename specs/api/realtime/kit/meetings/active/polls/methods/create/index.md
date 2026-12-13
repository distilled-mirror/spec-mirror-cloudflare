---
title: "Create a poll"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a poll

Path: API Reference › Realtime › Kit › Meetings › Active › Polls

`POST /accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/active-session/poll`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/{app_id}/meetings/{meeting_id}/active-session/poll`

Creates a new poll in an active session for the given meeting ID.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`CreatePoll.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`CreatePoll.path.app_id`; string, required) — The app identifier tag.
  - example: `"14a396e7-ca44-4937-bf1f-050a69118543"`
- `meeting_id` (`CreatePoll.path.meeting_id`; string, required) — ID of the meeting

## Request body

_Required._

Request body for creating a new poll

- `options` (`CreatePoll.options`; array of string, required) — Different options for the question
- `question` (`CreatePoll.question`; string, required) — Question of the poll
- `anonymous` (`CreatePoll.anonymous`; boolean, optional) — if voters on a poll are anonymous
- `hide_votes` (`CreatePoll.hide_votes`; boolean, optional) — if votes on an option are visible before a person votes

## Example request

```json
{
  "anonymous": true,
  "hide_votes": true,
  "options": [
    "string"
  ],
  "question": "string"
}
```

## Code samples

### cf CLI

```cf
cf realtime kit meetings active polls create <meeting-id> \
    --app-id <app-id> \
    --options <options> \
    --question <question>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/$APP_ID/meetings/$MEETING_ID/active-session/poll \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"options":["<value>"],"question":"<question>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.activeSession.createPoll('meeting_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  app_id: '14a396e7-ca44-4937-bf1f-050a69118543',
  options: ['string'],
  question: 'question',
});

console.log(response.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.realtime_kit.active_session.create_poll(
    meeting_id="meeting_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    app_id="14a396e7-ca44-4937-bf1f-050a69118543",
    options=["string"],
    question="question",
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
  response, err := client.RealtimeKit.ActiveSession.NewPoll(
    context.TODO(),
    "14a396e7-ca44-4937-bf1f-050a69118543",
    "meeting_id",
    realtime_kit.ActiveSessionNewPollParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Options: cloudflare.F([]string{"string"}),
      Question: cloudflare.F("question"),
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

response for creating a poll

#### Example

```json
{
  "data": {
    "action": "string",
    "poll": {
      "anonymous": true,
      "created_by": "string",
      "hide_votes": true,
      "id": "string",
      "options": [
        {
          "count": 0,
          "text": "string",
          "votes": [
            {
              "id": "string",
              "name": "string"
            }
          ]
        }
      ],
      "question": "string",
      "voted": [
        "string"
      ]
    }
  },
  "success": true
}
```

- `data` (`CreatePoll.response.201.data`; object, optional)
  - `action` (`CreatePoll.response.201.data.action`; string, optional)
  - `poll` (`CreatePoll.response.201.data.poll`; object, optional)
    - `id` (`CreatePoll.response.201.data.poll.id`; string, required) — ID of the poll
    - `options` (`CreatePoll.response.201.data.poll.options`; array of object, required) — Answer options
      - `count` (`CreatePoll.response.201.data.poll.options.count`; number, required)
      - `text` (`CreatePoll.response.201.data.poll.options.text`; string, required) — Text of the answer option
      - `votes` (`CreatePoll.response.201.data.poll.options.votes`; array of object, required)
        - `id` (`CreatePoll.response.201.data.poll.options.votes.id`; string, required)
        - `name` (`CreatePoll.response.201.data.poll.options.votes.name`; string, required)
    - `question` (`CreatePoll.response.201.data.poll.question`; string, required) — Question asked by the poll
    - `anonymous` (`CreatePoll.response.201.data.poll.anonymous`; boolean, optional)
    - `created_by` (`CreatePoll.response.201.data.poll.created_by`; string, optional)
    - `hide_votes` (`CreatePoll.response.201.data.poll.hide_votes`; boolean, optional)
    - `voted` (`CreatePoll.response.201.data.poll.voted`; array of string, optional)
- `success` (`CreatePoll.response.201.success`; boolean, optional)

### 400

Bad Request


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/meetings/active/polls/methods/create/index.md
