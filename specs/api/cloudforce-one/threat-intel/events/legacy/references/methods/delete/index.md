---
title: "Remove event references (legacy)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Remove event references (legacy)

Path: API Reference › Cloudforce One › Threat Intel › Events › Legacy › References

`DELETE /accounts/{account_id}/cloudforce-one/events/relate/{event_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/relate/{event_id}`

Legacy. Removes references created with `threat-intel events legacy references create`. Use `threat-intel events relationships` for new event links.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_EventReferenceDelete.path.account_id`; string, required) — Account ID.
- `event_id` (`delete_EventReferenceDelete.path.event_id`; string, required) — Event UUID.

## Request body

- `events` (`delete_EventReferenceDelete.events`; array of string, required)

## Example request

```json
{
  "events": [
    "88888888-4444-4444-4444-121212121212"
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events legacy references delete <event-id> \
    --events <events>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/relate/$EVENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"events":["88888888-4444-4444-4444-121212121212"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const relate = await client.cloudforceOne.threatEvents.relate.delete('event_id', {
  account_id: 'account_id',
});

console.log(relate.success);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
relate = client.cloudforce_one.threat_events.relate.delete(
    event_id="event_id",
    account_id="account_id",
)
print(relate.success)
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
  relate, err := client.CloudforceOne.ThreatEvents.Relate.Delete(
    context.TODO(),
    "event_id",
    cloudforce_one.ThreatEventRelateDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", relate.Success)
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

- `result` (`delete_EventReferenceDelete.response.200.result`; object, required)
  - `success` (`delete_EventReferenceDelete.response.200.result.success`; boolean, required)
    - example: `true`
- `success` (`delete_EventReferenceDelete.response.200.success`; boolean, required)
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

- `errors` (`delete_EventReferenceDelete.response.400.errors`; array of object, required)
  - `message` (`delete_EventReferenceDelete.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_EventReferenceDelete.response.400.result`; object, required)
- `success` (`delete_EventReferenceDelete.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/legacy/references/methods/delete/index.md
