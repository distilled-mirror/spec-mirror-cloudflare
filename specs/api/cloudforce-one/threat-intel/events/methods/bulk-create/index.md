---
title: "Create events in bulk"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create events in bulk

Path: API Reference › Cloudforce One › Threat Intel › Events

`POST /accounts/{account_id}/cloudforce-one/events/create/bulk`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/create/bulk`

Creates multiple events in one dataset. `datasetId` is required; to find dataset IDs, use `threat-intel datasets list`. Set `includeCreatedEvents` to return the UUIDs of the created events.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_EventCreateBulk.path.account_id`; string, required) — Account ID.

## Request body

- `data` (`post_EventCreateBulk.data`; array of object, required)
  - `category` (`post_EventCreateBulk.data.category`; string, required)
    - example: `"Domain Resolution"`
  - `date` (`post_EventCreateBulk.data.date`; string, required)
    - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
  - `event` (`post_EventCreateBulk.data.event`; string, required)
    - example: `"An attacker registered the domain domain.com"`
  - `raw` (`post_EventCreateBulk.data.raw`; object, required)
    - `data` (`post_EventCreateBulk.data.raw.data`; object, required, nullable)
    - `source` (`post_EventCreateBulk.data.raw.source`; string, optional)
      - example: `"example.com"`
    - `tlp` (`post_EventCreateBulk.data.raw.tlp`; string, optional)
      - example: `"amber"`
  - `tlp` (`post_EventCreateBulk.data.tlp`; string, required)
    - example: `"amber"`
  - `accountId` (`post_EventCreateBulk.data.accountId`; number, optional)
    - example: `123456`
  - `attacker` (`post_EventCreateBulk.data.attacker`; string, optional, nullable)
    - example: `"Flying Yeti"`
  - `attackerCountry` (`post_EventCreateBulk.data.attackerCountry`; string, optional)
    - example: `"CN"`
  - `datasetAttributes` (`post_EventCreateBulk.data.datasetAttributes`; object, optional) — Dataset-specific attributes as a JSON object, at most 16 KiB when serialized. Accepted only for datasets that support event attributes.
    - example: `{"attack_steps":["discovery","mapping"],"user_agents":["Mozilla/5.0 (compatible; ExampleScanner/1.0)"]}`
  - `datasetId` (`post_EventCreateBulk.data.datasetId`; string, optional)
    - example: `"durableObjectName"`
  - `indicator` (`post_EventCreateBulk.data.indicator`; string, optional)
    - example: `"domain.com"`
  - `indicatorType` (`post_EventCreateBulk.data.indicatorType`; string, optional)
    - example: `"domain"`
  - `indicators` (`post_EventCreateBulk.data.indicators`; array of object, optional) — Array of indicators for this event. Supports multiple indicators per event for complex scenarios.
    - `indicatorType` (`post_EventCreateBulk.data.indicators.indicatorType`; string, required) — The type of indicator (e.g., DOMAIN, IP, JA3, HASH)
      - example: `"domain"`
    - `value` (`post_EventCreateBulk.data.indicators.value`; string, required) — The indicator value (e.g., domain name, IP address, hash)
      - example: `"malicious.com"`
  - `insight` (`post_EventCreateBulk.data.insight`; string, optional)
    - example: `"This domain was likely registered for phishing purposes"`
  - `tags` (`post_EventCreateBulk.data.tags`; array of string, optional)
  - `targetCountry` (`post_EventCreateBulk.data.targetCountry`; string, optional)
    - example: `"US"`
  - `targetIndustry` (`post_EventCreateBulk.data.targetIndustry`; string, optional)
    - example: `"Agriculture"`
- `datasetId` (`post_EventCreateBulk.datasetId`; string, required)
  - example: `"durableObjectName"`
- `includeCreatedEvents` (`post_EventCreateBulk.includeCreatedEvents`; boolean, optional) — When true, response includes array of created event UUIDs and shard IDs. Useful for tracking which events were created and where.

## Example request

```json
{
  "data": [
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
      "tags": [
        "malware"
      ],
      "targetCountry": "US",
      "targetIndustry": "Agriculture",
      "tlp": "amber"
    }
  ],
  "datasetId": "durableObjectName",
  "includeCreatedEvents": true
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events bulk-create \
    --data <data> \
    --dataset-id <dataset-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/create/bulk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"data":[{"category":"Domain Resolution","date":"2022-04-01T00:00:00Z","event":"An attacker registered the domain domain.com","raw":{"data":{}},"tlp":"amber"}],"datasetId":"durableObjectName"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cloudforceOne.threatEvents.bulkCreate({
  account_id: 'account_id',
  data: [
    {
      category: 'Domain Resolution',
      date: '2022-04-01T00:00:00Z',
      event: 'An attacker registered the domain domain.com',
      raw: { data: { foo: 'bar' } },
      tlp: 'amber',
    },
  ],
  datasetId: 'durableObjectName',
});

console.log(response.createdEventsCount);
```

### Python

```python
import os
from datetime import datetime
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cloudforce_one.threat_events.bulk_create(
    account_id="account_id",
    data=[{
        "category": "Domain Resolution",
        "date": datetime.fromisoformat("2022-04-01T00:00:00"),
        "event": "An attacker registered the domain domain.com",
        "raw": {
            "data": {
                "foo": "bar"
            }
        },
        "tlp": "amber",
    }],
    dataset_id="durableObjectName",
)
print(response.created_events_count)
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
  response, err := client.CloudforceOne.ThreatEvents.BulkNew(context.TODO(), cloudforce_one.ThreatEventBulkNewParams{
    AccountID: cloudflare.F("account_id"),
    Data: cloudflare.F([]cloudforce_one.ThreatEventBulkNewParamsData{cloudforce_one.ThreatEventBulkNewParamsData{
      Category: cloudflare.F("Domain Resolution"),
      Date: cloudflare.F(time.Now()),
      Event: cloudflare.F("An attacker registered the domain domain.com"),
      Raw: cloudflare.F(cloudforce_one.ThreatEventBulkNewParamsDataRaw{
        Data: cloudflare.F(map[string]interface{}{
        "foo": "bar",
        }),
      }),
      TLP: cloudflare.F("amber"),
    }}),
    DatasetID: cloudflare.F("durableObjectName"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.CreatedEventsCount)
}

```

## Responses

### 202

Accepted. Events created; indicators queued for async processing.

#### Example

```json
{
  "createBulkEventsRequestId": "c157c225-b431-4137-9111-e7b092200f8c",
  "createdEvents": [
    {
      "eventIndex": 0,
      "shardId": "string",
      "uuid": "095be615-a8ad-4c33-8e9c-c7612fbf6c9f"
    }
  ],
  "createdEventsCount": 0,
  "createdTagsCount": 0,
  "errorCount": 0,
  "errors": [
    {
      "error": "string",
      "eventIndex": 0
    }
  ],
  "queuedIndicatorsCount": 0
}
```

- `createdEventsCount` (`post_EventCreateBulk.response.202.createdEventsCount`; number, required) — Number of events created
- `createdTagsCount` (`post_EventCreateBulk.response.202.createdTagsCount`; number, required) — Number of new tags created in SoT
- `errorCount` (`post_EventCreateBulk.response.202.errorCount`; number, required) — Number of errors encountered
- `queuedIndicatorsCount` (`post_EventCreateBulk.response.202.queuedIndicatorsCount`; number, required) — Number of indicators queued for async processing
- `createBulkEventsRequestId` (`post_EventCreateBulk.response.202.createBulkEventsRequestId`; string, optional) — Correlation ID for async indicator processing
  - format: `uuid`
- `createdEvents` (`post_EventCreateBulk.response.202.createdEvents`; array of object, optional) — Array of created events with UUIDs and shard locations. Only present when includeCreatedEvents=true
  - `eventIndex` (`post_EventCreateBulk.response.202.createdEvents.eventIndex`; number, required) — Original index in the input data array
  - `shardId` (`post_EventCreateBulk.response.202.createdEvents.shardId`; string, required) — Dataset ID of the shard where the event was created
  - `uuid` (`post_EventCreateBulk.response.202.createdEvents.uuid`; string, required) — UUID of the created event
    - format: `uuid`
- `errors` (`post_EventCreateBulk.response.202.errors`; array of object, optional) — Array of error details
  - `error` (`post_EventCreateBulk.response.202.errors.error`; string, required) — Error message
  - `eventIndex` (`post_EventCreateBulk.response.202.errors.eventIndex`; number, required) — Index of the event that caused the error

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

- `errors` (`post_EventCreateBulk.response.400.errors`; array of object, required)
  - `message` (`post_EventCreateBulk.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_EventCreateBulk.response.400.result`; object, required)
- `success` (`post_EventCreateBulk.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/methods/bulk-create/index.md
