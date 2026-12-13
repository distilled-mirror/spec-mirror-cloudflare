---
title: "Get an indicator"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an indicator

Path: API Reference › Cloudforce One › Threat Intel › Indicators

`GET /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/{indicator_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/{indicator_id}`

Returns an indicator by its UUID.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_IndicatorRead.path.account_id`; string, required) — Account ID.
- `dataset_id` (`get_IndicatorRead.path.dataset_id`; string, required) — Dataset ID.
- `indicator_id` (`get_IndicatorRead.path.indicator_id`; string, required) — Indicator UUID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel indicators get <indicator-id> \
    --dataset-id <dataset-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/indicators/$INDICATOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const byDataset = await client.cloudforceOne.threatEvents.indicators.byDataset.get('indicator_id', {
  account_id: 'account_id',
  dataset_id: 'dataset_id',
});

console.log(byDataset.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
by_dataset = client.cloudforce_one.threat_events.indicators.by_dataset.get(
    indicator_id="indicator_id",
    account_id="account_id",
    dataset_id="dataset_id",
)
print(by_dataset.uuid)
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
  byDataset, err := client.CloudforceOne.ThreatEvents.Indicators.ByDataset.Get(
    context.TODO(),
    "dataset_id",
    "indicator_id",
    cloudforce_one.ThreatEventIndicatorByDatasetGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", byDataset.UUID)
}

```

## Responses

### 200

Returns the indicator.

#### Example

```json
{
  "createdAt": "2022-04-01T00:00:00Z",
  "datasetId": "dataset-uuid-123",
  "indicatorType": "domain",
  "relatedEvents": [
    {
      "datasetId": "dataset-uuid-123",
      "eventDate": "2024-06-15T00:00:00Z",
      "eventId": "event-uuid-456"
    }
  ],
  "relatedEventsHasMore": true,
  "tags": [
    {
      "categoryId": "string",
      "categoryName": "string",
      "uuid": "string",
      "value": "string"
    }
  ],
  "tlp": "AMBER",
  "updatedAt": "2022-04-01T00:00:00Z",
  "uuid": "12345678-1234-1234-1234-1234567890ab",
  "value": "malicious-domain.com"
}
```

- `createdAt` (`get_IndicatorRead.response.200.createdAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `indicatorType` (`get_IndicatorRead.response.200.indicatorType`; string, required)
  - example: `"domain"`
- `updatedAt` (`get_IndicatorRead.response.200.updatedAt`; string, required)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `uuid` (`get_IndicatorRead.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `value` (`get_IndicatorRead.response.200.value`; string, required)
  - example: `"malicious-domain.com"`
- `datasetId` (`get_IndicatorRead.response.200.datasetId`; string, optional) — The dataset ID this indicator belongs to. Included in list responses.
  - example: `"dataset-uuid-123"`
- `relatedEvents` (`get_IndicatorRead.response.200.relatedEvents`; array of object, optional) — Related events, capped by `relatedEventsLimit` (default 2). Check `relatedEventsHasMore` to detect a capped list; pass `relatedEventsLimit=-1` to retrieve all of them.
  - `datasetId` (`get_IndicatorRead.response.200.relatedEvents.datasetId`; string, required)
    - example: `"dataset-uuid-123"`
  - `eventId` (`get_IndicatorRead.response.200.relatedEvents.eventId`; string, required)
    - example: `"event-uuid-456"`
  - `eventDate` (`get_IndicatorRead.response.200.relatedEvents.eventDate`; string, optional, nullable) — ISO 8601 date of the related event. Null for legacy relationships created before event-date tracking was added.
    - example: `"2024-06-15T00:00:00Z"`
- `relatedEventsHasMore` (`get_IndicatorRead.response.200.relatedEventsHasMore`; boolean, optional) — True when this indicator appears in more events than `relatedEvents` contains because `relatedEventsLimit` capped the list. Pass `relatedEventsLimit=-1` to retrieve every related event.
- `tags` (`get_IndicatorRead.response.200.tags`; array of object, optional)
  - `categoryId` (`get_IndicatorRead.response.200.tags.categoryId`; string, optional, nullable) — The UUID of the tag category, or null when the tag is uncategorized.
  - `categoryName` (`get_IndicatorRead.response.200.tags.categoryName`; string, optional)
  - `uuid` (`get_IndicatorRead.response.200.tags.uuid`; string, optional)
  - `value` (`get_IndicatorRead.response.200.tags.value`; string, optional)
- `tlp` (`get_IndicatorRead.response.200.tlp`; string, optional, nullable) — Traffic Light Protocol designation. UPPERCASE. Possible values: CLEAR, GREEN, AMBER, AMBER-STRICT, RED, PURPLE. Null when not set.
  - example: `"AMBER"`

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

- `errors` (`get_IndicatorRead.response.404.errors`; array of object, required)
  - `message` (`get_IndicatorRead.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_IndicatorRead.response.404.result`; object, required)
- `success` (`get_IndicatorRead.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/methods/get/index.md
