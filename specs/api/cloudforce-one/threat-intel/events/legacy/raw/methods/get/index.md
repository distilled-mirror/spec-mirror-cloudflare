---
title: "Get raw event data by raw ID (legacy)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get raw event data by raw ID (legacy)

Path: API Reference › Cloudforce One › Threat Intel › Events › Legacy › Raw

`GET /accounts/{account_id}/cloudforce-one/events/{event_id}/raw/{raw_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/{event_id}/raw/{raw_id}`

Legacy. Returns raw data stored under a `raw_id`, which new events don't use. Use `threat-intel events raw get` (`GET /events/datasets/{dataset_id}/events/{event_id}/raw`) instead.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_EventRawRead.path.account_id`; string, required) — Account ID.
- `event_id` (`get_EventRawRead.path.event_id`; string, required) — Event UUID.
- `raw_id` (`get_EventRawRead.path.raw_id`; string, required) — Raw Event UUID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events legacy raw get <raw-id> \
    --event-id <event-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/$EVENT_ID/raw/$RAW_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const raw = await client.cloudforceOne.threatEvents.raw.get('raw_id', {
  account_id: 'account_id',
  event_id: 'event_id',
});

console.log(raw.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
raw = client.cloudforce_one.threat_events.raw.get(
    raw_id="raw_id",
    account_id="account_id",
    event_id="event_id",
)
print(raw.id)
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
  raw, err := client.CloudforceOne.ThreatEvents.Raw.Get(
    context.TODO(),
    "event_id",
    "raw_id",
    cloudforce_one.ThreatEventRawGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", raw.ID)
}

```

## Responses

### 200

Returns the raw event.

#### Example

```json
{
  "accountId": 1234,
  "created": "1970-01-01T00:00:00Z",
  "data": {},
  "id": "1234",
  "source": "https://example.com",
  "tlp": "amber"
}
```

- `accountId` (`get_EventRawRead.response.200.accountId`; number, required)
  - example: `1234`
- `created` (`get_EventRawRead.response.200.created`; string, required)
  - example: `"1970-01-01T00:00:00Z"`
- `data` (`get_EventRawRead.response.200.data`; object, required)
- `id` (`get_EventRawRead.response.200.id`; string, required)
  - example: `"1234"`
- `source` (`get_EventRawRead.response.200.source`; string, required)
  - example: `"https://example.com"`
- `tlp` (`get_EventRawRead.response.200.tlp`; string, required)
  - example: `"amber"`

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

- `errors` (`get_EventRawRead.response.400.errors`; array of object, required)
  - `message` (`get_EventRawRead.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_EventRawRead.response.400.result`; object, required)
- `success` (`get_EventRawRead.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/legacy/raw/methods/get/index.md
