---
title: "Create an event"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an event

Path: API Reference › Cloudforce One › Threat Intel › Events

`POST /accounts/{account_id}/cloudforce-one/events/create`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/create`

Creates an event in the dataset given by `datasetId`. Omitting `datasetId` is deprecated: the event is created in the default Cloudforce One Threat Events dataset, and a future release will reject the request. To create a dataset, use `threat-intel datasets create`.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_EventCreate.path.account_id`; string, required) — Account ID.

## Request body

- `category` (`post_EventCreate.category`; string, required)
  - example: `"Domain Resolution"`
- `date` (`post_EventCreate.date`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `event` (`post_EventCreate.event`; string, required)
  - example: `"An attacker registered the domain domain.com"`
- `raw` (`post_EventCreate.raw`; object, required)
  - `data` (`post_EventCreate.raw.data`; object, required, nullable)
  - `source` (`post_EventCreate.raw.source`; string, optional)
    - example: `"example.com"`
  - `tlp` (`post_EventCreate.raw.tlp`; string, optional)
    - example: `"amber"`
- `tlp` (`post_EventCreate.tlp`; string, required)
  - example: `"amber"`
- `accountId` (`post_EventCreate.accountId`; number, optional)
  - example: `123456`
- `attacker` (`post_EventCreate.attacker`; string, optional, nullable)
  - example: `"Flying Yeti"`
- `attackerCountry` (`post_EventCreate.attackerCountry`; string, optional)
  - example: `"CN"`
- `datasetAttributes` (`post_EventCreate.datasetAttributes`; object, optional) — Dataset-specific attributes as a JSON object, at most 16 KiB when serialized. Accepted only for datasets that support event attributes.
  - example: `{"attack_steps":["discovery","mapping"],"user_agents":["Mozilla/5.0 (compatible; ExampleScanner/1.0)"]}`
- `datasetId` (`post_EventCreate.datasetId`; string, optional)
  - example: `"durableObjectName"`
- `indicator` (`post_EventCreate.indicator`; string, optional)
  - example: `"domain.com"`
- `indicatorType` (`post_EventCreate.indicatorType`; string, optional)
  - example: `"domain"`
- `indicators` (`post_EventCreate.indicators`; array of object, optional) — Array of indicators for this event. Supports multiple indicators per event for complex scenarios.
  - `indicatorType` (`post_EventCreate.indicators.indicatorType`; string, required) — The type of indicator (e.g., DOMAIN, IP, JA3, HASH)
    - example: `"domain"`
  - `value` (`post_EventCreate.indicators.value`; string, required) — The indicator value (e.g., domain name, IP address, hash)
    - example: `"malicious.com"`
- `insight` (`post_EventCreate.insight`; string, optional)
  - example: `"This domain was likely registered for phishing purposes"`
- `source` (`post_EventCreate.source`; object, optional) — Controlled provenance for an event and its indicators derived from a Threat Signals article.
  - `resourceId` (`post_EventCreate.source.resourceId`; string, required)
    - format: `uuid`
  - `resourceType` (`post_EventCreate.source.resourceType`; string, required)
    - one of `"article"`
  - `system` (`post_EventCreate.source.system`; string, required)
    - one of `"threat-signals"`
  - `title` (`post_EventCreate.source.title`; string, optional, nullable) — Threat Signals article title; null for historical provenance without a stored title.
- `tags` (`post_EventCreate.tags`; array of string, optional)
- `targetCountry` (`post_EventCreate.targetCountry`; string, optional)
  - example: `"US"`
- `targetIndustry` (`post_EventCreate.targetIndustry`; string, optional)
  - example: `"Agriculture"`

## Example request

```json
{
  "accountId": 123456,
  "attacker": "Flying Yeti",
  "attackerCountry": "CN",
  "category": "Domain Resolution",
  "datasetAttributes": {
    "attack_steps": [
      "discovery",
      "mapping"
    ],
    "user_agents": [
      "Mozilla/5.0 (compatible; ExampleScanner/1.0)"
    ]
  },
  "datasetId": "durableObjectName",
  "date": "2022-04-01T00:00:00Z",
  "event": "An attacker registered the domain domain.com",
  "indicator": "domain.com",
  "indicatorType": "domain",
  "indicators": [
    {
      "indicatorType": "domain",
      "value": "malicious.com"
    }
  ],
  "insight": "This domain was likely registered for phishing purposes",
  "raw": {
    "data": {},
    "source": "example.com",
    "tlp": "amber"
  },
  "source": {
    "resourceId": "026d60bb-63a8-407e-bf67-01dcfc6022e6",
    "resourceType": "article",
    "system": "threat-signals",
    "title": "string"
  },
  "tags": [
    "malware"
  ],
  "targetCountry": "US",
  "targetIndustry": "Agriculture",
  "tlp": "amber"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events create \
    --category <category> \
    --date <date> \
    --event <event> \
    --raw-data <raw-data> \
    --tlp <tlp>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/create \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"category":"Domain Resolution","date":"2022-04-01T00:00:00Z","event":"An attacker registered the domain domain.com","raw":{"data":{}},"tlp":"amber"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const threatEvent = await client.cloudforceOne.threatEvents.create({
  account_id: 'account_id',
  category: 'Domain Resolution',
  date: '2022-04-01T00:00:00Z',
  event: 'An attacker registered the domain domain.com',
  raw: { data: { foo: 'bar' } },
  tlp: 'amber',
});

console.log(threatEvent.uuid);
```

### Python

```python
import os
from datetime import datetime
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
threat_event = client.cloudforce_one.threat_events.create(
    path_account_id="account_id",
    category="Domain Resolution",
    date=datetime.fromisoformat("2022-04-01T00:00:00"),
    event="An attacker registered the domain domain.com",
    raw={
        "data": {
            "foo": "bar"
        }
    },
    tlp="amber",
)
print(threat_event.uuid)
```

### Go

```go
package main

import (
  "context"
  "fmt"
  "time"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  threatEvent, err := client.CloudforceOne.ThreatEvents.New(context.TODO(), cloudforce_one.ThreatEventNewParams{
    PathAccountID: cloudflare.F("account_id"),
    Category: cloudflare.F("Domain Resolution"),
    Date: cloudflare.F(time.Now()),
    Event: cloudflare.F("An attacker registered the domain domain.com"),
    Raw: cloudflare.F(cloudforce_one.ThreatEventNewParamsRaw{
      Data: cloudflare.F(map[string]interface{}{
      "foo": "bar",
      }),
    }),
    TLP: cloudflare.F("amber"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", threatEvent.UUID)
}

```

## Responses

### 200

Returns the created event.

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

- `attacker` (`post_EventCreate.response.200.attacker`; string, required)
  - example: `"Flying Yeti"`
- `attackerCountry` (`post_EventCreate.response.200.attackerCountry`; string, required)
  - example: `"CN"`
- `attackerCountryAlpha3` (`post_EventCreate.response.200.attackerCountryAlpha3`; string, required)
  - example: `"CHN"`
- `category` (`post_EventCreate.response.200.category`; string, required)
  - example: `"Domain Resolution"`
- `datasetId` (`post_EventCreate.response.200.datasetId`; string, required)
  - example: `"dataset-example-id"`
- `date` (`post_EventCreate.response.200.date`; string, required)
  - example: `"2022-04-01T00:00:00Z"`
- `event` (`post_EventCreate.response.200.event`; string, required)
  - example: `"An attacker registered the domain domain.com"`
- `hasChildren` (`post_EventCreate.response.200.hasChildren`; boolean, required)
- `indicator` (`post_EventCreate.response.200.indicator`; string, required)
  - example: `"domain.com"`
- `indicatorType` (`post_EventCreate.response.200.indicatorType`; string, required)
  - example: `"domain"`
- `indicatorTypeId` (`post_EventCreate.response.200.indicatorTypeId`; number, required)
  - example: `5`
- `killChain` (`post_EventCreate.response.200.killChain`; number, required)
- `mitreAttack` (`post_EventCreate.response.200.mitreAttack`; array of string, required)
- `mitreCapec` (`post_EventCreate.response.200.mitreCapec`; array of string, required)
- `numReferenced` (`post_EventCreate.response.200.numReferenced`; number, required)
- `numReferences` (`post_EventCreate.response.200.numReferences`; number, required)
- `rawId` (`post_EventCreate.response.200.rawId`; string, required)
  - example: `"453gw34w3"`
- `referenced` (`post_EventCreate.response.200.referenced`; array of string, required)
- `referencedIds` (`post_EventCreate.response.200.referencedIds`; array of number, required)
- `references` (`post_EventCreate.response.200.references`; array of string, required)
- `referencesIds` (`post_EventCreate.response.200.referencesIds`; array of number, required)
- `tags` (`post_EventCreate.response.200.tags`; array of string, required)
- `targetCountry` (`post_EventCreate.response.200.targetCountry`; string, required)
  - example: `"US"`
- `targetCountryAlpha3` (`post_EventCreate.response.200.targetCountryAlpha3`; string, required)
  - example: `"USA"`
- `targetIndustry` (`post_EventCreate.response.200.targetIndustry`; string, required)
  - example: `"Agriculture"`
- `tlp` (`post_EventCreate.response.200.tlp`; string, required)
  - example: `"amber"`
- `uuid` (`post_EventCreate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `insight` (`post_EventCreate.response.200.insight`; string, optional)
- `releasabilityId` (`post_EventCreate.response.200.releasabilityId`; string, optional)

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

- `errors` (`post_EventCreate.response.400.errors`; array of object, required)
  - `message` (`post_EventCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_EventCreate.response.400.result`; object, required)
- `success` (`post_EventCreate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/methods/create/index.md
