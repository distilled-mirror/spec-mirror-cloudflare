---
title: "List indicators related to a tag within a dataset (deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List indicators related to a tag within a dataset (deprecated)

> **Deprecated.**

Path: API Reference › Cloudforce One › Stakeout › Dataset Tags

`GET /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/tags/{tag_uuid}/indicators`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/tags/{tag_uuid}/indicators`

This endpoint is deprecated. Use GET /:account_id/events/tags/:tag_uuid/indicators with the optional datasetIds query parameter instead. Returns indicators associated with the provided tag UUID within a single dataset's indicator shards, with pagination.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_DatasetTagIndicatorsList.path.account_id`; string, required) — Account ID.
- `tag_uuid` (`get_DatasetTagIndicatorsList.path.tag_uuid`; string, required) — Tag UUID.
- `dataset_id` (`get_DatasetTagIndicatorsList.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`

## Query parameters

- `page` (`get_DatasetTagIndicatorsList.query.page`; number, optional) — Page number (default 1). page × pageSize may not exceed 10000.
- `pageSize` (`get_DatasetTagIndicatorsList.query.pageSize`; number, optional) — Results per page (default 100, maximum 1000; larger values are clamped).
- `indicatorType` (`get_DatasetTagIndicatorsList.query.indicatorType`; string, optional)
- `relatedEvent` (`get_DatasetTagIndicatorsList.query.relatedEvent`; array of string, optional) — Filter indicators by related event UUID(s). Multiple UUIDs can be provided by repeating the parameter.
- `search` (`get_DatasetTagIndicatorsList.query.search`; array of object, optional) — Structured search as a JSON array of {field, op, value} objects. Searchable fields: value, indicatorType. Multiple conditions are AND'd together. Max 10 conditions per request.
  - `field` (`get_DatasetTagIndicatorsList.query.search.field`; string, required) — The indicator field to search on. Allowed: value, indicatorType, uuid.
    - one of `"value"`, `"indicatorType"`, `"uuid"` · example: `"value"`
  - `op` (`get_DatasetTagIndicatorsList.query.search.op`; string, required) — Search operator. Use 'in' for bulk lookup of up to 100 values at once, e.g. {field:'value', op:'in', value:['evil.com','bad.org']}.
    - one of `"equals"`, `"not"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`, `"like"`, `"contains"`, `"startsWith"`, `"endsWith"`, `"in"`, `"find"` · example: `"contains"`
  - `value` (`get_DatasetTagIndicatorsList.query.search.value`; any of, required) — Search value. String for most operators. Array of strings for 'in' operator (max 100 items).
    - any of the following: `string`, `array<string>`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/tags/$TAG_UUID/indicators \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const byDatasets = await client.cloudforceOne.threatEvents.tags.indicators.byDataset.list(
  'tag_uuid',
  { account_id: 'account_id', dataset_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e' },
);

console.log(byDatasets.indicators);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
by_datasets = client.cloudforce_one.threat_events.tags.indicators.by_dataset.list(
    tag_uuid="tag_uuid",
    account_id="account_id",
    dataset_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
)
print(by_datasets.indicators)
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
  byDatasets, err := client.CloudforceOne.ThreatEvents.Tags.Indicators.ByDataset.List(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    "tag_uuid",
    cloudforce_one.ThreatEventTagIndicatorByDatasetListParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", byDatasets.Indicators)
}

```

## Responses

### 200

Returns a paginated list of indicators.

#### Example

```json
{
  "failedShardCount": 0,
  "indicators": [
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
  ],
  "pagination": {
    "page": 0,
    "pageSize": 0,
    "totalCount": 0,
    "totalPages": 0
  },
  "partialResults": true
}
```

- `indicators` (`get_DatasetTagIndicatorsList.response.200.indicators`; array of object, required)
  - `createdAt` (`get_DatasetTagIndicatorsList.response.200.indicators.createdAt`; string, required)
    - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
  - `indicatorType` (`get_DatasetTagIndicatorsList.response.200.indicators.indicatorType`; string, required)
    - example: `"domain"`
  - `updatedAt` (`get_DatasetTagIndicatorsList.response.200.indicators.updatedAt`; string, required)
    - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
  - `uuid` (`get_DatasetTagIndicatorsList.response.200.indicators.uuid`; string, required)
    - example: `"12345678-1234-1234-1234-1234567890ab"`
  - `value` (`get_DatasetTagIndicatorsList.response.200.indicators.value`; string, required)
    - example: `"malicious-domain.com"`
  - `datasetId` (`get_DatasetTagIndicatorsList.response.200.indicators.datasetId`; string, optional) — The dataset ID this indicator belongs to. Included in list responses.
    - example: `"dataset-uuid-123"`
  - `relatedEvents` (`get_DatasetTagIndicatorsList.response.200.indicators.relatedEvents`; array of object, optional) — Related events, capped by `relatedEventsLimit` (default 2). Check `relatedEventsHasMore` to detect a capped list; pass `relatedEventsLimit=-1` to retrieve all of them.
    - `datasetId` (`get_DatasetTagIndicatorsList.response.200.indicators.relatedEvents.datasetId`; string, required)
      - example: `"dataset-uuid-123"`
    - `eventId` (`get_DatasetTagIndicatorsList.response.200.indicators.relatedEvents.eventId`; string, required)
      - example: `"event-uuid-456"`
    - `eventDate` (`get_DatasetTagIndicatorsList.response.200.indicators.relatedEvents.eventDate`; string, optional, nullable) — ISO 8601 date of the related event. Null for legacy relationships created before event-date tracking was added.
      - example: `"2024-06-15T00:00:00Z"`
  - `relatedEventsHasMore` (`get_DatasetTagIndicatorsList.response.200.indicators.relatedEventsHasMore`; boolean, optional) — True when this indicator appears in more events than `relatedEvents` contains because `relatedEventsLimit` capped the list. Pass `relatedEventsLimit=-1` to retrieve every related event.
  - `tags` (`get_DatasetTagIndicatorsList.response.200.indicators.tags`; array of object, optional)
    - `categoryId` (`get_DatasetTagIndicatorsList.response.200.indicators.tags.categoryId`; string, optional, nullable) — The UUID of the tag category, or null when the tag is uncategorized.
    - `categoryName` (`get_DatasetTagIndicatorsList.response.200.indicators.tags.categoryName`; string, optional)
    - `uuid` (`get_DatasetTagIndicatorsList.response.200.indicators.tags.uuid`; string, optional)
    - `value` (`get_DatasetTagIndicatorsList.response.200.indicators.tags.value`; string, optional)
  - `tlp` (`get_DatasetTagIndicatorsList.response.200.indicators.tlp`; string, optional, nullable) — Traffic Light Protocol designation. UPPERCASE. Possible values: CLEAR, GREEN, AMBER, AMBER-STRICT, RED, PURPLE. Null when not set.
    - example: `"AMBER"`
- `pagination` (`get_DatasetTagIndicatorsList.response.200.pagination`; object, required)
  - `page` (`get_DatasetTagIndicatorsList.response.200.pagination.page`; number, required)
  - `pageSize` (`get_DatasetTagIndicatorsList.response.200.pagination.pageSize`; number, required)
  - `totalCount` (`get_DatasetTagIndicatorsList.response.200.pagination.totalCount`; number, required)
  - `totalPages` (`get_DatasetTagIndicatorsList.response.200.pagination.totalPages`; number, required)
- `failedShardCount` (`get_DatasetTagIndicatorsList.response.200.failedShardCount`; number, optional) — Number of shards that failed or timed out. Present only with partialResults.
- `partialResults` (`get_DatasetTagIndicatorsList.response.200.partialResults`; boolean, optional) — Present and true when one or more shards failed or timed out. Indicators from those shards may be missing from this page and from totalCount.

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

- `errors` (`get_DatasetTagIndicatorsList.response.400.errors`; array of object, required)
  - `message` (`get_DatasetTagIndicatorsList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_DatasetTagIndicatorsList.response.400.result`; object, required)
- `success` (`get_DatasetTagIndicatorsList.response.400.success`; boolean, required)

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

- `errors` (`get_DatasetTagIndicatorsList.response.404.errors`; array of object, required)
  - `message` (`get_DatasetTagIndicatorsList.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_DatasetTagIndicatorsList.response.404.result`; object, required)
- `success` (`get_DatasetTagIndicatorsList.response.404.success`; boolean, required)

### 500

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

- `errors` (`get_DatasetTagIndicatorsList.response.500.errors`; array of object, required)
  - `message` (`get_DatasetTagIndicatorsList.response.500.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_DatasetTagIndicatorsList.response.500.result`; object, required)
- `success` (`get_DatasetTagIndicatorsList.response.500.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/dataset-tags/methods/list/index.md
