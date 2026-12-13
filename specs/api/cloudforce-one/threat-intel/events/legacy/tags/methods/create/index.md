---
title: "Add tags to an event (legacy)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add tags to an event (legacy)

Path: API Reference › Cloudforce One › Threat Intel › Events › Legacy › Tags

`POST /accounts/{account_id}/cloudforce-one/events/event_tag/{event_id}/create`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/event_tag/{event_id}/create`

Legacy. Use `threat-intel tags relationships create` (`POST /events/tags/{tag_uuid}/relationships`) instead.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_EventTagCreate.path.account_id`; string, required) — Account ID.
- `event_id` (`post_EventTagCreate.path.event_id`; string, required) — Event UUID.

## Request body

- `tags` (`post_EventTagCreate.tags`; array of string, required)

## Example request

```json
{
  "tags": [
    "botnet"
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events legacy tags create <event-id> \
    --tags <tags>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/event_tag/$EVENT_ID/create \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"tags":["botnet"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const eventTag = await client.cloudforceOne.threatEvents.eventTags.create('event_id', {
  account_id: 'account_id',
  tags: ['botnet'],
});

console.log(eventTag.success);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
event_tag = client.cloudforce_one.threat_events.event_tags.create(
    event_id="event_id",
    account_id="account_id",
    tags=["botnet"],
)
print(event_tag.success)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  eventTag, err := client.CloudforceOne.ThreatEvents.EventTags.New(
    context.TODO(),
    "event_id",
    cloudforce_one.ThreatEventEventTagNewParams{
      AccountID: cloudflare.F("account_id"),
      Tags: cloudflare.F([]string{"botnet"}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", eventTag.Success)
}

```

## Responses

### 200

Returns success if operation succeeded.

#### Example

```json
{
  "result": {
    "success": true
  },
  "success": true
}
```

- `result` (`post_EventTagCreate.response.200.result`; object, required)
  - `success` (`post_EventTagCreate.response.200.result.success`; boolean, required)
    - example: `true`
- `success` (`post_EventTagCreate.response.200.success`; boolean, required)
  - example: `true`

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`post_EventTagCreate.response.400.errors`; array of object, required)
  - `message` (`post_EventTagCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_EventTagCreate.response.400.result`; object, required)
- `success` (`post_EventTagCreate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/legacy/tags/methods/create/index.md
