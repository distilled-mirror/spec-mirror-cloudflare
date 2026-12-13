---
title: "List a tag's indicators"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List a tag's indicators

Path: API Reference › Cloudforce One › Threat Intel › Tags › Indicators

`GET /accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}/indicators`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}/indicators`

Lists the indicators that carry a tag, with pagination. By default, every intelligence dataset you can read is searched; use `datasetIds` to limit the search to specific datasets or a scope value. Analytics datasets don't store tag associations, so the `analytics` scope returns no results.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TagIndicatorsList.path.account_id`; string, required) — Account ID.
- `tag_uuid` (`get_TagIndicatorsList.path.tag_uuid`; string, required) — Tag UUID.

## Query parameters

- `datasetIds` (`get_TagIndicatorsList.query.datasetIds`; array of string, optional) — Dataset UUIDs to scope to (repeat the param for multiple), or one standalone scope value: 'all'/'*' or 'operational' for readable intelligence datasets (isAnalytics=false), or 'analytics' for readable analytics datasets (isAnalytics=true). Analytics datasets do not expose tag associations, so 'analytics' returns an empty result. Omit for 'all'.
- `page` (`get_TagIndicatorsList.query.page`; number, optional) — Page number (default 1). page × pageSize may not exceed 10000.
- `pageSize` (`get_TagIndicatorsList.query.pageSize`; number, optional) — Results per page (default 100, maximum 1000; larger values are clamped).
- `indicatorType` (`get_TagIndicatorsList.query.indicatorType`; string, optional)
- `relatedEvent` (`get_TagIndicatorsList.query.relatedEvent`; array of string, optional) — Filter indicators by related event UUID(s). Multiple UUIDs can be provided by repeating the parameter.
- `search` (`get_TagIndicatorsList.query.search`; array of object, optional) — Structured search as a JSON array of {field, op, value} objects. Searchable fields: value, indicatorType. Multiple conditions are AND'd together. Max 10 conditions per request.
  - `field` (`get_TagIndicatorsList.query.search.field`; string, required) — The indicator field to search on. Allowed: value, indicatorType, uuid.
    - one of `"value"`, `"indicatorType"`, `"uuid"` · example: `"value"`
  - `op` (`get_TagIndicatorsList.query.search.op`; string, required) — Search operator. Use 'in' for bulk lookup of up to 100 values at once, e.g. {field:'value', op:'in', value:['evil.com','bad.org']}.
    - one of `"equals"`, `"not"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`, `"like"`, `"contains"`, `"startsWith"`, `"endsWith"`, `"in"`, `"find"` · example: `"contains"`
  - `value` (`get_TagIndicatorsList.query.search.value`; any of, required) — Search value. String for most operators. Array of strings for 'in' operator (max 100 items).
    - any of the following: `string`, `array<string>`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags indicators list \
    --tag-uuid <tag-uuid>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tags/$TAG_UUID/indicators \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const indicators = await client.cloudforceOne.threatEvents.tags.indicators.list('tag_uuid', {
  account_id: 'account_id',
});

console.log(indicators.indicators);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
indicators = client.cloudforce_one.threat_events.tags.indicators.list(
    tag_uuid="tag_uuid",
    account_id="account_id",
)
print(indicators.indicators)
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
  indicators, err := client.CloudforceOne.ThreatEvents.Tags.Indicators.List(
    context.TODO(),
    "tag_uuid",
    cloudforce_one.ThreatEventTagIndicatorListParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", indicators.Indicators)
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

- `indicators` (`get_TagIndicatorsList.response.200.indicators`; array of object, required)
  - `createdAt` (`get_TagIndicatorsList.response.200.indicators.createdAt`; string, required)
    - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
  - `indicatorType` (`get_TagIndicatorsList.response.200.indicators.indicatorType`; string, required)
    - example: `"domain"`
  - `updatedAt` (`get_TagIndicatorsList.response.200.indicators.updatedAt`; string, required)
    - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
  - `uuid` (`get_TagIndicatorsList.response.200.indicators.uuid`; string, required)
    - example: `"12345678-1234-1234-1234-1234567890ab"`
  - `value` (`get_TagIndicatorsList.response.200.indicators.value`; string, required)
    - example: `"malicious-domain.com"`
  - `datasetId` (`get_TagIndicatorsList.response.200.indicators.datasetId`; string, optional) — The dataset ID this indicator belongs to. Included in list responses.
    - example: `"dataset-uuid-123"`
  - `relatedEvents` (`get_TagIndicatorsList.response.200.indicators.relatedEvents`; array of object, optional) — Related events, capped by `relatedEventsLimit` (default 2). Check `relatedEventsHasMore` to detect a capped list; pass `relatedEventsLimit=-1` to retrieve all of them.
    - `datasetId` (`get_TagIndicatorsList.response.200.indicators.relatedEvents.datasetId`; string, required)
      - example: `"dataset-uuid-123"`
    - `eventId` (`get_TagIndicatorsList.response.200.indicators.relatedEvents.eventId`; string, required)
      - example: `"event-uuid-456"`
    - `eventDate` (`get_TagIndicatorsList.response.200.indicators.relatedEvents.eventDate`; string, optional, nullable) — ISO 8601 date of the related event. Null for legacy relationships created before event-date tracking was added.
      - example: `"2024-06-15T00:00:00Z"`
  - `relatedEventsHasMore` (`get_TagIndicatorsList.response.200.indicators.relatedEventsHasMore`; boolean, optional) — True when this indicator appears in more events than `relatedEvents` contains because `relatedEventsLimit` capped the list. Pass `relatedEventsLimit=-1` to retrieve every related event.
  - `tags` (`get_TagIndicatorsList.response.200.indicators.tags`; array of object, optional)
    - `categoryId` (`get_TagIndicatorsList.response.200.indicators.tags.categoryId`; string, optional, nullable) — The UUID of the tag category, or null when the tag is uncategorized.
    - `categoryName` (`get_TagIndicatorsList.response.200.indicators.tags.categoryName`; string, optional)
    - `uuid` (`get_TagIndicatorsList.response.200.indicators.tags.uuid`; string, optional)
    - `value` (`get_TagIndicatorsList.response.200.indicators.tags.value`; string, optional)
  - `tlp` (`get_TagIndicatorsList.response.200.indicators.tlp`; string, optional, nullable) — Traffic Light Protocol designation. UPPERCASE. Possible values: CLEAR, GREEN, AMBER, AMBER-STRICT, RED, PURPLE. Null when not set.
    - example: `"AMBER"`
- `pagination` (`get_TagIndicatorsList.response.200.pagination`; object, required)
  - `page` (`get_TagIndicatorsList.response.200.pagination.page`; number, required)
  - `pageSize` (`get_TagIndicatorsList.response.200.pagination.pageSize`; number, required)
  - `totalCount` (`get_TagIndicatorsList.response.200.pagination.totalCount`; number, required)
  - `totalPages` (`get_TagIndicatorsList.response.200.pagination.totalPages`; number, required)
- `failedShardCount` (`get_TagIndicatorsList.response.200.failedShardCount`; number, optional) — Number of shards that failed or timed out. Present only with partialResults.
- `partialResults` (`get_TagIndicatorsList.response.200.partialResults`; boolean, optional) — Present and true when one or more shards failed or timed out. Indicators from those shards may be missing from this page and from totalCount.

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

- `errors` (`get_TagIndicatorsList.response.400.errors`; array of object, required)
  - `message` (`get_TagIndicatorsList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_TagIndicatorsList.response.400.result`; object, required)
- `success` (`get_TagIndicatorsList.response.400.success`; boolean, required)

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

- `errors` (`get_TagIndicatorsList.response.404.errors`; array of object, required)
  - `message` (`get_TagIndicatorsList.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_TagIndicatorsList.response.404.result`; object, required)
- `success` (`get_TagIndicatorsList.response.404.success`; boolean, required)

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

- `errors` (`get_TagIndicatorsList.response.500.errors`; array of object, required)
  - `message` (`get_TagIndicatorsList.response.500.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_TagIndicatorsList.response.500.result`; object, required)
- `success` (`get_TagIndicatorsList.response.500.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/indicators/methods/list/index.md
