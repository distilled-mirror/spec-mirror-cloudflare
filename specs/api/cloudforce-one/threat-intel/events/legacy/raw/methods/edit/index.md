---
title: "Update raw event data by raw ID (legacy)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update raw event data by raw ID (legacy)

Path: API Reference › Cloudforce One › Threat Intel › Events › Legacy › Raw

`PATCH /accounts/{account_id}/cloudforce-one/events/{event_id}/raw/{raw_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/{event_id}/raw/{raw_id}`

Legacy. Updates raw data stored under a `raw_id`, which new events don't use. There is no direct replacement.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_EventRawUpdate.path.account_id`; string, required) — Account ID.
- `event_id` (`patch_EventRawUpdate.path.event_id`; string, required) — Event UUID.
- `raw_id` (`patch_EventRawUpdate.path.raw_id`; string, required) — Raw Event UUID.

## Request body

- `data` (`patch_EventRawUpdate.data`; object, optional)
- `source` (`patch_EventRawUpdate.source`; string, optional)
  - example: `"example.com"`
- `tlp` (`patch_EventRawUpdate.tlp`; string, optional)
  - example: `"amber"`

## Example request

```json
{
  "data": {},
  "source": "example.com",
  "tlp": "amber"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events legacy raw edit <raw-id> \
    --event-id <event-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/$EVENT_ID/raw/$RAW_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"source":"example.com","tlp":"amber"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cloudforceOne.threatEvents.raw.edit('raw_id', {
  account_id: 'account_id',
  event_id: 'event_id',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cloudforce_one.threat_events.raw.edit(
    raw_id="raw_id",
    account_id="account_id",
    event_id="event_id",
)
print(response.id)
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
  response, err := client.CloudforceOne.ThreatEvents.Raw.Edit(
    context.TODO(),
    "event_id",
    "raw_id",
    cloudforce_one.ThreatEventRawEditParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Returns the uuid of the updated raw event and its data.

#### Example

```json
{
  "data": {},
  "id": "1234"
}
```

- `data` (`patch_EventRawUpdate.response.200.data`; object, required)
- `id` (`patch_EventRawUpdate.response.200.id`; string, required)
  - example: `"1234"`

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

- `errors` (`patch_EventRawUpdate.response.400.errors`; array of object, required)
  - `message` (`patch_EventRawUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_EventRawUpdate.response.400.result`; object, required)
- `success` (`patch_EventRawUpdate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/legacy/raw/methods/edit/index.md
