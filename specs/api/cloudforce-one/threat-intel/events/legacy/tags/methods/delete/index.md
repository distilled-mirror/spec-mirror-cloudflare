---
title: "Remove tags from an event (legacy)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Remove tags from an event (legacy)

Path: API Reference › Cloudforce One › Threat Intel › Events › Legacy › Tags

`DELETE /accounts/{account_id}/cloudforce-one/events/event_tag/{event_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/event_tag/{event_id}`

Legacy. Use `threat-intel tags relationships delete` (`DELETE /events/tags/{tag_uuid}/relationships/{rel_uuid}`) instead.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_EventTagDelete.path.account_id`; string, required) — Account ID.
- `event_id` (`delete_EventTagDelete.path.event_id`; string, required) — Event UUID.

## Request body

- `tags` (`delete_EventTagDelete.tags`; array of string, required)

## Example request

```json
{
  "tags": [
    "malware"
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events legacy tags delete <event-id> \
    --tags <tags>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/event_tag/$EVENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"tags":["malware"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const eventTag = await client.cloudforceOne.threatEvents.eventTags.delete('event_id', {
  account_id: 'account_id',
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
event_tag = client.cloudforce_one.threat_events.event_tags.delete(
    event_id="event_id",
    account_id="account_id",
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
  eventTag, err := client.CloudforceOne.ThreatEvents.EventTags.Delete(
    context.TODO(),
    "event_id",
    cloudforce_one.ThreatEventEventTagDeleteParams{
      AccountID: cloudflare.F("account_id"),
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

- `result` (`delete_EventTagDelete.response.200.result`; object, required)
  - `success` (`delete_EventTagDelete.response.200.result.success`; boolean, required)
    - example: `true`
- `success` (`delete_EventTagDelete.response.200.success`; boolean, required)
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

- `errors` (`delete_EventTagDelete.response.400.errors`; array of object, required)
  - `message` (`delete_EventTagDelete.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_EventTagDelete.response.400.result`; object, required)
- `success` (`delete_EventTagDelete.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/legacy/tags/methods/delete/index.md
