---
title: "Get an event (legacy)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an event (legacy)

> **Deprecated.**

Path: API Reference › Cloudforce One › Threat Intel › Events › Legacy

`GET /accounts/{account_id}/cloudforce-one/events/{event_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/{event_id}`

Legacy. Use `threat-intel events get` (`GET /events/dataset/{dataset_id}/events/{event_id}`) instead.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_EventReadDeprecated.path.account_id`; string, required) — Account ID.
- `event_id` (`get_EventReadDeprecated.path.event_id`; string, required) — Event UUID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events legacy get <event-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/$EVENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const threatEvent = await client.cloudforceOne.threatEvents.get('event_id', {
  account_id: 'account_id',
});

console.log(threatEvent.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
threat_event = client.cloudforce_one.threat_events.get(
    event_id="event_id",
    account_id="account_id",
)
print(threat_event.uuid)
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
  threatEvent, err := client.CloudforceOne.ThreatEvents.Get(
    context.TODO(),
    "event_id",
    cloudforce_one.ThreatEventGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", threatEvent.UUID)
}

```

## Responses

### 200

Returns an event.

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

- `attacker` (`get_EventReadDeprecated.response.200.attacker`; string, required)
  - example: `"Flying Yeti"`
- `attackerCountry` (`get_EventReadDeprecated.response.200.attackerCountry`; string, required)
  - example: `"CN"`
- `attackerCountryAlpha3` (`get_EventReadDeprecated.response.200.attackerCountryAlpha3`; string, required)
  - example: `"CHN"`
- `category` (`get_EventReadDeprecated.response.200.category`; string, required)
  - example: `"Domain Resolution"`
- `datasetId` (`get_EventReadDeprecated.response.200.datasetId`; string, required)
  - example: `"dataset-example-id"`
- `date` (`get_EventReadDeprecated.response.200.date`; string, required)
  - example: `"2022-04-01T00:00:00Z"`
- `event` (`get_EventReadDeprecated.response.200.event`; string, required)
  - example: `"An attacker registered the domain domain.com"`
- `hasChildren` (`get_EventReadDeprecated.response.200.hasChildren`; boolean, required)
- `indicator` (`get_EventReadDeprecated.response.200.indicator`; string, required)
  - example: `"domain.com"`
- `indicatorType` (`get_EventReadDeprecated.response.200.indicatorType`; string, required)
  - example: `"domain"`
- `indicatorTypeId` (`get_EventReadDeprecated.response.200.indicatorTypeId`; number, required)
  - example: `5`
- `killChain` (`get_EventReadDeprecated.response.200.killChain`; number, required)
- `mitreAttack` (`get_EventReadDeprecated.response.200.mitreAttack`; array of string, required)
- `mitreCapec` (`get_EventReadDeprecated.response.200.mitreCapec`; array of string, required)
- `numReferenced` (`get_EventReadDeprecated.response.200.numReferenced`; number, required)
- `numReferences` (`get_EventReadDeprecated.response.200.numReferences`; number, required)
- `rawId` (`get_EventReadDeprecated.response.200.rawId`; string, required)
  - example: `"453gw34w3"`
- `referenced` (`get_EventReadDeprecated.response.200.referenced`; array of string, required)
- `referencedIds` (`get_EventReadDeprecated.response.200.referencedIds`; array of number, required)
- `references` (`get_EventReadDeprecated.response.200.references`; array of string, required)
- `referencesIds` (`get_EventReadDeprecated.response.200.referencesIds`; array of number, required)
- `tags` (`get_EventReadDeprecated.response.200.tags`; array of string, required)
- `targetCountry` (`get_EventReadDeprecated.response.200.targetCountry`; string, required)
  - example: `"US"`
- `targetCountryAlpha3` (`get_EventReadDeprecated.response.200.targetCountryAlpha3`; string, required)
  - example: `"USA"`
- `targetIndustry` (`get_EventReadDeprecated.response.200.targetIndustry`; string, required)
  - example: `"Agriculture"`
- `tlp` (`get_EventReadDeprecated.response.200.tlp`; string, required)
  - example: `"amber"`
- `uuid` (`get_EventReadDeprecated.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `insight` (`get_EventReadDeprecated.response.200.insight`; string, optional)
- `releasabilityId` (`get_EventReadDeprecated.response.200.releasabilityId`; string, optional)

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

- `errors` (`get_EventReadDeprecated.response.404.errors`; array of object, required)
  - `message` (`get_EventReadDeprecated.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_EventReadDeprecated.response.404.result`; object, required)
- `success` (`get_EventReadDeprecated.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/legacy/methods/get/index.md
