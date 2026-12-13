---
title: "Get an event"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an event

Path: API Reference › Cloudforce One › Threat Intel › Events

`GET /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/events/{event_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/events/{event_id}`

Returns an event from a dataset by its UUID.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_EventRead.path.account_id`; string, required) — Account ID.
- `dataset_id` (`get_EventRead.path.dataset_id`; string, required) — Dataset ID.
- `event_id` (`get_EventRead.path.event_id`; string, required) — Event UUID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events get <event-id> \
    --dataset-id <dataset-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/events/$EVENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const event = await client.cloudforceOne.threatEvents.datasets.events.get('event_id', {
  account_id: 'account_id',
  dataset_id: 'dataset_id',
});

console.log(event.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
event = client.cloudforce_one.threat_events.datasets.events.get(
    event_id="event_id",
    account_id="account_id",
    dataset_id="dataset_id",
)
print(event.uuid)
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
  event, err := client.CloudforceOne.ThreatEvents.Datasets.Events.Get(
    context.TODO(),
    "dataset_id",
    "event_id",
    cloudforce_one.ThreatEventDatasetEventGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", event.UUID)
}

```

## Responses

### 200

Returns the event.

#### Example

```json
{
  "attacker": "Flying Yeti",
  "attackerCountry": "CN",
  "attackerCountryAlpha3": "CHN",
  "category": "Domain Resolution",
  "datasetId": "dataset-example-id",
  "date": "2022-04-01T00:00:00Z",
  "event": "An attacker registered the domain domain.com",
  "hasChildren": true,
  "indicator": "domain.com",
  "indicatorType": "domain",
  "indicatorTypeId": 5,
  "insight": "string",
  "killChain": 0,
  "mitreAttack": [
    " "
  ],
  "mitreCapec": [
    " "
  ],
  "numReferenced": 0,
  "numReferences": 0,
  "rawId": "453gw34w3",
  "referenced": [
    " "
  ],
  "referencedIds": [
    0
  ],
  "references": [
    " "
  ],
  "referencesIds": [
    0
  ],
  "releasabilityId": "string",
  "tags": [
    "malware"
  ],
  "targetCountry": "US",
  "targetCountryAlpha3": "USA",
  "targetIndustry": "Agriculture",
  "tlp": "amber",
  "uuid": "12345678-1234-1234-1234-1234567890ab"
}
```

- `attacker` (`get_EventRead.response.200.attacker`; string, required)
  - example: `"Flying Yeti"`
- `attackerCountry` (`get_EventRead.response.200.attackerCountry`; string, required)
  - example: `"CN"`
- `attackerCountryAlpha3` (`get_EventRead.response.200.attackerCountryAlpha3`; string, required)
  - example: `"CHN"`
- `category` (`get_EventRead.response.200.category`; string, required)
  - example: `"Domain Resolution"`
- `datasetId` (`get_EventRead.response.200.datasetId`; string, required)
  - example: `"dataset-example-id"`
- `date` (`get_EventRead.response.200.date`; string, required)
  - example: `"2022-04-01T00:00:00Z"`
- `event` (`get_EventRead.response.200.event`; string, required)
  - example: `"An attacker registered the domain domain.com"`
- `hasChildren` (`get_EventRead.response.200.hasChildren`; boolean, required)
- `indicator` (`get_EventRead.response.200.indicator`; string, required)
  - example: `"domain.com"`
- `indicatorType` (`get_EventRead.response.200.indicatorType`; string, required)
  - example: `"domain"`
- `indicatorTypeId` (`get_EventRead.response.200.indicatorTypeId`; number, required)
  - example: `5`
- `killChain` (`get_EventRead.response.200.killChain`; number, required)
- `mitreAttack` (`get_EventRead.response.200.mitreAttack`; array of string, required)
- `mitreCapec` (`get_EventRead.response.200.mitreCapec`; array of string, required)
- `numReferenced` (`get_EventRead.response.200.numReferenced`; number, required)
- `numReferences` (`get_EventRead.response.200.numReferences`; number, required)
- `rawId` (`get_EventRead.response.200.rawId`; string, required)
  - example: `"453gw34w3"`
- `referenced` (`get_EventRead.response.200.referenced`; array of string, required)
- `referencedIds` (`get_EventRead.response.200.referencedIds`; array of number, required)
- `references` (`get_EventRead.response.200.references`; array of string, required)
- `referencesIds` (`get_EventRead.response.200.referencesIds`; array of number, required)
- `tags` (`get_EventRead.response.200.tags`; array of string, required)
- `targetCountry` (`get_EventRead.response.200.targetCountry`; string, required)
  - example: `"US"`
- `targetCountryAlpha3` (`get_EventRead.response.200.targetCountryAlpha3`; string, required)
  - example: `"USA"`
- `targetIndustry` (`get_EventRead.response.200.targetIndustry`; string, required)
  - example: `"Agriculture"`
- `tlp` (`get_EventRead.response.200.tlp`; string, required)
  - example: `"amber"`
- `uuid` (`get_EventRead.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `insight` (`get_EventRead.response.200.insight`; string, optional)
- `releasabilityId` (`get_EventRead.response.200.releasabilityId`; string, optional)

### 404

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

- `errors` (`get_EventRead.response.404.errors`; array of object, required)
  - `message` (`get_EventRead.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_EventRead.response.404.result`; object, required)
- `success` (`get_EventRead.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/methods/get/index.md
