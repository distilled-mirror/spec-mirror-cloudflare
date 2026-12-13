---
title: "Update an event"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an event

Path: API Reference › Cloudforce One › Threat Intel › Events

`PATCH /accounts/{account_id}/cloudforce-one/events/{event_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/{event_id}`

Updates the given fields of an event and leaves the other fields unchanged. `datasetId` is required.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_EventUpdate.path.account_id`; string, required) — Account ID.
- `event_id` (`patch_EventUpdate.path.event_id`; string, required) — Event UUID.

## Request body

- `datasetId` (`patch_EventUpdate.datasetId`; string, required) — Dataset ID containing the event to update.
  - example: `"9b769969-a211-466c-8ac3-cb91266a066a"`
- `attacker` (`patch_EventUpdate.attacker`; string, optional, nullable)
  - example: `"Flying Yeti"`
- `attackerCountry` (`patch_EventUpdate.attackerCountry`; string, optional)
  - example: `"CN"`
- `category` (`patch_EventUpdate.category`; string, optional)
  - example: `"Domain Resolution"`
- `createdAt` (`patch_EventUpdate.createdAt`; string, optional)
  - format: `date-time` · example: `"2025-12-19T00:00:00Z"`
- `date` (`patch_EventUpdate.date`; string, optional)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `event` (`patch_EventUpdate.event`; string, optional)
  - example: `"An attacker registered the domain domain.com"`
- `indicator` (`patch_EventUpdate.indicator`; string, optional)
  - example: `"domain2.com"`
- `indicatorType` (`patch_EventUpdate.indicatorType`; string, optional)
  - example: `"domain"`
- `insight` (`patch_EventUpdate.insight`; string, optional)
  - example: `"new insight"`
- `raw` (`patch_EventUpdate.raw`; object, optional)
  - `data` (`patch_EventUpdate.raw.data`; object, optional, nullable)
  - `source` (`patch_EventUpdate.raw.source`; string, optional)
    - example: `"example.com"`
  - `tlp` (`patch_EventUpdate.raw.tlp`; string, optional)
    - example: `"amber"`
- `targetCountry` (`patch_EventUpdate.targetCountry`; string, optional)
  - example: `"US"`
- `targetIndustry` (`patch_EventUpdate.targetIndustry`; string, optional)
  - example: `"Insurance"`
- `tlp` (`patch_EventUpdate.tlp`; string, optional)
  - example: `"amber"`

## Example request

```json
{
  "attacker": "Flying Yeti",
  "attackerCountry": "CN",
  "category": "Domain Resolution",
  "createdAt": "2025-12-19T00:00:00Z",
  "datasetId": "9b769969-a211-466c-8ac3-cb91266a066a",
  "date": "2022-04-01T00:00:00Z",
  "event": "An attacker registered the domain domain.com",
  "indicator": "domain2.com",
  "indicatorType": "domain",
  "insight": "new insight",
  "raw": {
    "data": {},
    "source": "example.com",
    "tlp": "amber"
  },
  "targetCountry": "US",
  "targetIndustry": "Insurance",
  "tlp": "amber"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events edit <event-id> \
    --dataset-id <dataset-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/$EVENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"datasetId":"9b769969-a211-466c-8ac3-cb91266a066a"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cloudforceOne.threatEvents.edit('event_id', {
  account_id: 'account_id',
  datasetId: '9b769969-a211-466c-8ac3-cb91266a066a',
});

console.log(response.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cloudforce_one.threat_events.edit(
    event_id="event_id",
    account_id="account_id",
    dataset_id="9b769969-a211-466c-8ac3-cb91266a066a",
)
print(response.uuid)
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
  response, err := client.CloudforceOne.ThreatEvents.Edit(
    context.TODO(),
    "event_id",
    cloudforce_one.ThreatEventEditParams{
      AccountID: cloudflare.F("account_id"),
      DatasetID: cloudflare.F("9b769969-a211-466c-8ac3-cb91266a066a"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.UUID)
}

```

## Responses

### 200

Returns the updated event.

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

- `attacker` (`patch_EventUpdate.response.200.attacker`; string, required)
  - example: `"Flying Yeti"`
- `attackerCountry` (`patch_EventUpdate.response.200.attackerCountry`; string, required)
  - example: `"CN"`
- `attackerCountryAlpha3` (`patch_EventUpdate.response.200.attackerCountryAlpha3`; string, required)
  - example: `"CHN"`
- `category` (`patch_EventUpdate.response.200.category`; string, required)
  - example: `"Domain Resolution"`
- `datasetId` (`patch_EventUpdate.response.200.datasetId`; string, required)
  - example: `"dataset-example-id"`
- `date` (`patch_EventUpdate.response.200.date`; string, required)
  - example: `"2022-04-01T00:00:00Z"`
- `event` (`patch_EventUpdate.response.200.event`; string, required)
  - example: `"An attacker registered the domain domain.com"`
- `hasChildren` (`patch_EventUpdate.response.200.hasChildren`; boolean, required)
- `indicator` (`patch_EventUpdate.response.200.indicator`; string, required)
  - example: `"domain.com"`
- `indicatorType` (`patch_EventUpdate.response.200.indicatorType`; string, required)
  - example: `"domain"`
- `indicatorTypeId` (`patch_EventUpdate.response.200.indicatorTypeId`; number, required)
  - example: `5`
- `killChain` (`patch_EventUpdate.response.200.killChain`; number, required)
- `mitreAttack` (`patch_EventUpdate.response.200.mitreAttack`; array of string, required)
- `mitreCapec` (`patch_EventUpdate.response.200.mitreCapec`; array of string, required)
- `numReferenced` (`patch_EventUpdate.response.200.numReferenced`; number, required)
- `numReferences` (`patch_EventUpdate.response.200.numReferences`; number, required)
- `rawId` (`patch_EventUpdate.response.200.rawId`; string, required)
  - example: `"453gw34w3"`
- `referenced` (`patch_EventUpdate.response.200.referenced`; array of string, required)
- `referencedIds` (`patch_EventUpdate.response.200.referencedIds`; array of number, required)
- `references` (`patch_EventUpdate.response.200.references`; array of string, required)
- `referencesIds` (`patch_EventUpdate.response.200.referencesIds`; array of number, required)
- `tags` (`patch_EventUpdate.response.200.tags`; array of string, required)
- `targetCountry` (`patch_EventUpdate.response.200.targetCountry`; string, required)
  - example: `"US"`
- `targetCountryAlpha3` (`patch_EventUpdate.response.200.targetCountryAlpha3`; string, required)
  - example: `"USA"`
- `targetIndustry` (`patch_EventUpdate.response.200.targetIndustry`; string, required)
  - example: `"Agriculture"`
- `tlp` (`patch_EventUpdate.response.200.tlp`; string, required)
  - example: `"amber"`
- `uuid` (`patch_EventUpdate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `insight` (`patch_EventUpdate.response.200.insight`; string, optional)
- `releasabilityId` (`patch_EventUpdate.response.200.releasabilityId`; string, optional)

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

- `errors` (`patch_EventUpdate.response.400.errors`; array of object, required)
  - `message` (`patch_EventUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_EventUpdate.response.400.result`; object, required)
- `success` (`patch_EventUpdate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/methods/edit/index.md
