---
title: "List indicators"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List indicators

Path: API Reference › Cloudforce One › Threat Intel › Indicators

`GET /accounts/{account_id}/cloudforce-one/events/indicators`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/indicators`

Lists indicators across datasets, newest first. `datasetIds` accepts dataset UUIDs or one scope value used alone: `all` (or `*`) and `operational` select the intelligence datasets you can read, and `analytics` selects the analytics datasets you can read. Without `datasetIds`, the default dataset is used.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_IndicatorList.path.account_id`; string, required) — Account ID.

## Query parameters

- `datasetIds` (`get_IndicatorList.query.datasetIds`; array of string, optional) — Dataset UUIDs to query, or one standalone scope value: 'all'/'*' or 'operational' for readable intelligence datasets (isAnalytics=false), or 'analytics' for readable analytics datasets (isAnalytics=true). If not provided, uses the default dataset.
- `page` (`get_IndicatorList.query.page`; number, optional)
- `pageSize` (`get_IndicatorList.query.pageSize`; number, optional)
- `search` (`get_IndicatorList.query.search`; array of object, optional) — Structured search as a JSON array of {field, op, value} objects. Searchable fields: value, indicatorType, uuid. Supports operators: equals, not, contains, startsWith, endsWith, gt, lt, gte, lte, like, in, find. Use the 'in' operator with an array value to bulk-check up to 100 indicators in a single request, e.g. search=[{"field":"value","op":"in","value":["evil.com","bad.org"]}]. Multiple conditions are AND'd together. Max 10 conditions per request.
  - `field` (`get_IndicatorList.query.search.field`; string, required) — The indicator field to search on. Allowed: value, indicatorType, uuid.
    - one of `"value"`, `"indicatorType"`, `"uuid"` · example: `"value"`
  - `op` (`get_IndicatorList.query.search.op`; string, required) — Search operator. Use 'in' for bulk lookup of up to 100 values at once, e.g. {field:'value', op:'in', value:['evil.com','bad.org']}.
    - one of `"equals"`, `"not"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`, `"like"`, `"contains"`, `"startsWith"`, `"endsWith"`, `"in"`, `"find"` · example: `"contains"`
  - `value` (`get_IndicatorList.query.search.value`; any of, required) — Search value. String for most operators. Array of strings for 'in' operator (max 100 items).
    - any of the following: `string`, `array<string>`
- `name` (`get_IndicatorList.query.name`; string, optional) — Filter indicators by value using substring match (LIKE). Legacy alternative to structured search.
- `indicatorType` (`get_IndicatorList.query.indicatorType`; string, optional)
- `relatedEvents` (`get_IndicatorList.query.relatedEvents`; array of string, optional) — Filter by related event IDs
- `tags` (`get_IndicatorList.query.tags`; array of string, optional) — Filter by tag values or UUIDs. Indicators must have at least one of the specified tags (OR logic). Supports both tag UUID and tag value.
- `tagSearch` (`get_IndicatorList.query.tagSearch`; array of object, optional) — Structured tag-metadata filter as a JSON array of {field, op, value} objects. Operates against the per-dataset IndicatorTag mirror so you can find indicators by tag attributes (origin country, motive, sophistication, priority, etc.) without a separate Tags lookup. Common dashboard usage: drill from a country into indicators, e.g. tagSearch=[{"field":"originCountryISO","op":"in","value":["IR","CN"]}]. Country values may be passed as alpha-2, alpha-3, name, or alias (e.g. "iran"). Operators: equals, not, gt/gte/lt/lte (numeric only), contains/like/find/startsWith/endsWith (string only), in. AND-joined across entries; combined with `tags`, a matching tag must satisfy both. Max 10 entries per request, max 100 values per 'in'. Performance notes: `originCountryISO` uses its B-tree index for equals/not/in. `priority` uses its B-tree index for numeric comparisons. Other string columns (`actorCategory`, `motive`, etc.) are case-insensitive and unindexed; current catalog size makes this a non-issue. `endsWith` and `aliasGroupNames` contains/like are leading-wildcard scans and slow on large result sets. `aliasGroupNames` matches on the JSON-encoded text, so substrings can cross alias boundaries ("apt28" also matches "apt280" when both appear in the same tag's alias list).
  - `field` (`get_IndicatorList.query.tagSearch.field`; string, required) — Tag mirror field to filter on. Allowed: value, categoryId, actorCategory, aliasGroupNames, attributionConfidence, attributionOrganization, motive, opsecLevel, originCountryISO, sophisticationLevel, priority, analyticPriority. Filters operate against the per-dataset IndicatorTag mirror (which is kept in sync with the Tags SoT by the tag-propagation workflow).
    - one of `"value"`, `"categoryId"`, `"actorCategory"`, `"aliasGroupNames"`, `"attributionConfidence"`, `"attributionOrganization"`, `"motive"`, `"opsecLevel"`, `"originCountryISO"`, `"sophisticationLevel"`, `"priority"`, `"analyticPriority"` · example: `"originCountryISO"`
  - `op` (`get_IndicatorList.query.tagSearch.op`; string, required) — Search operator. Use 'in' for bulk OR within a single field, e.g. {field:"originCountryISO", op:"in", value:["IR","CN"]}.
    - one of `"equals"`, `"not"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`, `"like"`, `"contains"`, `"startsWith"`, `"endsWith"`, `"in"`, `"find"` · example: `"in"`
  - `value` (`get_IndicatorList.query.tagSearch.value`; any of, optional) — Search value. String or number for most operators. Array for 'in' (max 100 items). Country values may be passed as alpha-2, alpha-3, name, or common alias (e.g. "iran", "IR", "IRN") and are normalized to alpha-2 server-side.
    - any of the following:
      - `string`
      - `number`
      - `array<any of>`
        - any of the following:
          - `string`
          - `number`
- `createdAfter` (`get_IndicatorList.query.createdAfter`; string, optional) — Filter indicators created on or after this date. Must use ISO 8601 format (e.g., '2024-01-15T00:00:00Z').
  - format: `date-time`
- `createdBefore` (`get_IndicatorList.query.createdBefore`; string, optional) — Filter indicators created on or before this date. Must use ISO 8601 format (e.g., '2024-12-31T23:59:59Z').
  - format: `date-time`
- `relatedEventsLimit` (`get_IndicatorList.query.relatedEventsLimit`; number, optional) — Limit the number of related events returned per indicator. Default: 2. Set to 0 for none, -1 for all events. For JSON responses, when the limit hides events, the indicator carries `relatedEventsHasMore: true` and the response includes an advisory message — the cap is never applied silently. STIX and TAXII representations do not include related-event data.
  - example: `2`
- `includeTags` (`get_IndicatorList.query.includeTags`; boolean, optional) — Whether to include full tag details for each indicator. Defaults to true.
- `includeTotalCount` (`get_IndicatorList.query.includeTotalCount`; boolean, optional) — Whether to compute total count via COUNT(*). Defaults to false for performance. total_count is null unless this is true and the complete fan-out succeeds.
- `format` (`get_IndicatorList.query.format`; string, optional) — Output format for indicator data. 'json' returns the default format, 'stix2' returns STIX 2.1 Indicator SDOs, 'taxii' returns a TAXII 2.1 Envelope with Content-Type application/taxii+json;version=2.1.
  - one of `"json"`, `"stix2"`, `"taxii"` · example: `"json"`
- `cache` (`get_IndicatorList.query.cache`; string, optional) — Cache strategy. 'from-graph' serves results from the graph-node KV cache when all requested UUIDs are cached; falls back to normal path on partial/zero hit. Cannot be combined with `cursor`.
  - one of `"from-graph"`
- `cursor` (`get_IndicatorList.query.cursor`; string, optional) — Opaque cursor from a previous response's `pagination.cursor`. When provided, all filters, datasetIds, page, `pageSize`, `includeTags` and `relatedEventsLimit` come from the cursor — do not resend them. Sending any filter, `page`, `pageSize`, `includeTags`, `relatedEventsLimit`, `includeTotalCount=true`, or `cache=from-graph` alongside a cursor yields a 400 `CursorFilterConflictError`. A cursor issued for a different entity, an unsupported version, or a dataset that has since been reconfigured as analytics-only yields a 400 `InvalidCursorError`.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel indicators list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/indicators \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const indicators = await client.cloudforceOne.threatEvents.indicators.list({
  account_id: 'account_id',
});

console.log(indicators.properties);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
indicators = client.cloudforce_one.threat_events.indicators.list(
    account_id="account_id",
)
print(indicators.properties)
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
  indicators, err := client.CloudforceOne.ThreatEvents.Indicators.List(context.TODO(), cloudforce_one.ThreatEventIndicatorListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", indicators.Properties)
}

```

## Responses

### 200

Returns a paginated list of indicators.

#### Example

```json
{
  "properties": {
    "completeness": {
      "properties": {
        "complete": {
          "type": "boolean"
        },
        "failedDatasets": {
          "items": {
            "type": "string"
          },
          "type": "array"
        },
        "failedShards": {
          "items": {
            "properties": {
              "datasetId": {},
              "shardId": {}
            },
            "type": "object"
          },
          "type": "array"
        },
        "warnings": {
          "items": {
            "type": "string"
          },
          "type": "array"
        }
      },
      "type": "object"
    },
    "indicators": {
      "items": {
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
        "sources": [
          {
            "resourceId": "026d60bb-63a8-407e-bf67-01dcfc6022e6",
            "resourceType": "article",
            "system": "threat-signals",
            "title": "string"
          }
        ],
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
      },
      "type": "array"
    },
    "pagination": {
      "properties": {
        "count": {
          "type": "number"
        },
        "cursor": {
          "description": "Opaque cursor for the next page. Pass back as the `cursor` query param on the next request. `null` when the sequence has ended, when the encoded cursor would exceed the safe URL length, or when this endpoint served the request from a backend that does not support cursor pagination (analytics R2 path).",
          "nullable": true,
          "type": "string"
        },
        "has_more": {
          "description": "True when more pages exist after this one. Present on both offset and cursor paths.",
          "type": "boolean"
        },
        "page": {
          "type": "number"
        },
        "per_page": {
          "type": "number"
        },
        "total_count": {
          "description": "Exact matching count when requested and fan-out is complete; otherwise null.",
          "nullable": true,
          "type": "number"
        },
        "total_count_is_exact": {
          "description": "Whether total_count is exact across the complete query fan-out.",
          "type": "boolean"
        }
      },
      "type": "object"
    }
  },
  "type": "object"
}
```

- `properties` (`get_IndicatorList.response.200.properties`; object, required)
  - `completeness` (`get_IndicatorList.response.200.properties.completeness`; object, required)
    - `properties` (`get_IndicatorList.response.200.properties.completeness.properties`; object, required)
      - `complete` (`get_IndicatorList.response.200.properties.completeness.properties.complete`; object, required)
        - `type` (`get_IndicatorList.response.200.properties.completeness.properties.complete.type`; string, required)
          - example: `"boolean"`
      - `failedDatasets` (`get_IndicatorList.response.200.properties.completeness.properties.failedDatasets`; object, required)
        - `items` (`get_IndicatorList.response.200.properties.completeness.properties.failedDatasets.items`; object, required)
          - `type` (`get_IndicatorList.response.200.properties.completeness.properties.failedDatasets.items.type`; string, required)
            - example: `"string"`
        - `type` (`get_IndicatorList.response.200.properties.completeness.properties.failedDatasets.type`; string, required)
          - example: `"array"`
      - `failedShards` (`get_IndicatorList.response.200.properties.completeness.properties.failedShards`; object, required)
        - `items` (`get_IndicatorList.response.200.properties.completeness.properties.failedShards.items`; object, required)
          - `properties` (`get_IndicatorList.response.200.properties.completeness.properties.failedShards.items.properties`; object, required)
            - `datasetId` (`get_IndicatorList.response.200.properties.completeness.properties.failedShards.items.properties.datasetId`; object, required)
              - `type` (`get_IndicatorList.response.200.properties.completeness.properties.failedShards.items.properties.datasetId.type`; string, required)
                - example: `"string"`
            - `shardId` (`get_IndicatorList.response.200.properties.completeness.properties.failedShards.items.properties.shardId`; object, required)
              - `type` (`get_IndicatorList.response.200.properties.completeness.properties.failedShards.items.properties.shardId.type`; string, required)
                - example: `"string"`
          - `type` (`get_IndicatorList.response.200.properties.completeness.properties.failedShards.items.type`; string, required)
            - example: `"object"`
        - `type` (`get_IndicatorList.response.200.properties.completeness.properties.failedShards.type`; string, required)
          - example: `"array"`
      - `warnings` (`get_IndicatorList.response.200.properties.completeness.properties.warnings`; object, required)
        - `items` (`get_IndicatorList.response.200.properties.completeness.properties.warnings.items`; object, required)
          - `type` (`get_IndicatorList.response.200.properties.completeness.properties.warnings.items.type`; string, required)
            - example: `"string"`
        - `type` (`get_IndicatorList.response.200.properties.completeness.properties.warnings.type`; string, required)
          - example: `"array"`
    - `type` (`get_IndicatorList.response.200.properties.completeness.type`; string, required)
      - example: `"object"`
  - `indicators` (`get_IndicatorList.response.200.properties.indicators`; object, required)
    - `items` (`get_IndicatorList.response.200.properties.indicators.items`; object, required)
      - `createdAt` (`get_IndicatorList.response.200.properties.indicators.items.createdAt`; string, required)
        - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
      - `indicatorType` (`get_IndicatorList.response.200.properties.indicators.items.indicatorType`; string, required)
        - example: `"domain"`
      - `sources` (`get_IndicatorList.response.200.properties.indicators.items.sources`; array of object, required) — RSS article sources from which this indicator was extracted.
        - `resourceId` (`get_IndicatorList.response.200.properties.indicators.items.sources.resourceId`; string, required)
          - format: `uuid`
        - `resourceType` (`get_IndicatorList.response.200.properties.indicators.items.sources.resourceType`; string, required)
          - one of `"article"`
        - `system` (`get_IndicatorList.response.200.properties.indicators.items.sources.system`; string, required)
          - one of `"threat-signals"`
        - `title` (`get_IndicatorList.response.200.properties.indicators.items.sources.title`; string, required, nullable) — Threat Signals article title; null for historical provenance without a stored title.
      - `updatedAt` (`get_IndicatorList.response.200.properties.indicators.items.updatedAt`; string, required)
        - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
      - `uuid` (`get_IndicatorList.response.200.properties.indicators.items.uuid`; string, required)
        - example: `"12345678-1234-1234-1234-1234567890ab"`
      - `value` (`get_IndicatorList.response.200.properties.indicators.items.value`; string, required)
        - example: `"malicious-domain.com"`
      - `datasetId` (`get_IndicatorList.response.200.properties.indicators.items.datasetId`; string, optional) — The dataset ID this indicator belongs to. Included in list responses.
        - example: `"dataset-uuid-123"`
      - `relatedEvents` (`get_IndicatorList.response.200.properties.indicators.items.relatedEvents`; array of object, optional) — Related events, capped by `relatedEventsLimit` (default 2). Check `relatedEventsHasMore` to detect a capped list; pass `relatedEventsLimit=-1` to retrieve all of them.
        - `datasetId` (`get_IndicatorList.response.200.properties.indicators.items.relatedEvents.datasetId`; string, required)
          - example: `"dataset-uuid-123"`
        - `eventId` (`get_IndicatorList.response.200.properties.indicators.items.relatedEvents.eventId`; string, required)
          - example: `"event-uuid-456"`
        - `eventDate` (`get_IndicatorList.response.200.properties.indicators.items.relatedEvents.eventDate`; string, optional, nullable) — ISO 8601 date of the related event. Null for legacy relationships created before event-date tracking was added.
          - example: `"2024-06-15T00:00:00Z"`
      - `relatedEventsHasMore` (`get_IndicatorList.response.200.properties.indicators.items.relatedEventsHasMore`; boolean, optional) — True when this indicator appears in more events than `relatedEvents` contains because `relatedEventsLimit` capped the list. Pass `relatedEventsLimit=-1` to retrieve every related event.
      - `tags` (`get_IndicatorList.response.200.properties.indicators.items.tags`; array of object, optional)
        - `categoryId` (`get_IndicatorList.response.200.properties.indicators.items.tags.categoryId`; string, optional, nullable) — The UUID of the tag category, or null when the tag is uncategorized.
        - `categoryName` (`get_IndicatorList.response.200.properties.indicators.items.tags.categoryName`; string, optional)
        - `uuid` (`get_IndicatorList.response.200.properties.indicators.items.tags.uuid`; string, optional)
        - `value` (`get_IndicatorList.response.200.properties.indicators.items.tags.value`; string, optional)
      - `tlp` (`get_IndicatorList.response.200.properties.indicators.items.tlp`; string, optional, nullable) — Traffic Light Protocol designation. UPPERCASE. Possible values: CLEAR, GREEN, AMBER, AMBER-STRICT, RED, PURPLE. Null when not set.
        - example: `"AMBER"`
    - `type` (`get_IndicatorList.response.200.properties.indicators.type`; string, required)
      - example: `"array"`
  - `pagination` (`get_IndicatorList.response.200.properties.pagination`; object, required)
    - `properties` (`get_IndicatorList.response.200.properties.pagination.properties`; object, required)
      - `count` (`get_IndicatorList.response.200.properties.pagination.properties.count`; object, required)
        - `type` (`get_IndicatorList.response.200.properties.pagination.properties.count.type`; string, required)
          - example: `"number"`
      - `cursor` (`get_IndicatorList.response.200.properties.pagination.properties.cursor`; object, required)
        - `description` (`get_IndicatorList.response.200.properties.pagination.properties.cursor.description`; string, required)
          - example: ``"Opaque cursor for the next page. Pass back as the `cursor` query param on the next request. `null` when the sequence has ended, when the encoded cursor would exceed the safe URL length, or when this endpoint served the request from a backend that does not support cursor pagination (analytics R2 path)."``
        - `nullable` (`get_IndicatorList.response.200.properties.pagination.properties.cursor.nullable`; boolean, required)
          - example: `true`
        - `type` (`get_IndicatorList.response.200.properties.pagination.properties.cursor.type`; string, required)
          - example: `"string"`
      - `has_more` (`get_IndicatorList.response.200.properties.pagination.properties.has_more`; object, required)
        - `description` (`get_IndicatorList.response.200.properties.pagination.properties.has_more.description`; string, required)
          - example: `"True when more pages exist after this one. Present on both offset and cursor paths."`
        - `type` (`get_IndicatorList.response.200.properties.pagination.properties.has_more.type`; string, required)
          - example: `"boolean"`
      - `page` (`get_IndicatorList.response.200.properties.pagination.properties.page`; object, required)
        - `type` (`get_IndicatorList.response.200.properties.pagination.properties.page.type`; string, required)
          - example: `"number"`
      - `per_page` (`get_IndicatorList.response.200.properties.pagination.properties.per_page`; object, required)
        - `type` (`get_IndicatorList.response.200.properties.pagination.properties.per_page.type`; string, required)
          - example: `"number"`
      - `total_count` (`get_IndicatorList.response.200.properties.pagination.properties.total_count`; object, required)
        - `description` (`get_IndicatorList.response.200.properties.pagination.properties.total_count.description`; string, required)
          - example: `"Exact matching count when requested and fan-out is complete; otherwise null."`
        - `nullable` (`get_IndicatorList.response.200.properties.pagination.properties.total_count.nullable`; boolean, required)
          - example: `true`
        - `type` (`get_IndicatorList.response.200.properties.pagination.properties.total_count.type`; string, required)
          - example: `"number"`
      - `total_count_is_exact` (`get_IndicatorList.response.200.properties.pagination.properties.total_count_is_exact`; object, required)
        - `description` (`get_IndicatorList.response.200.properties.pagination.properties.total_count_is_exact.description`; string, required)
          - example: `"Whether total_count is exact across the complete query fan-out."`
        - `type` (`get_IndicatorList.response.200.properties.pagination.properties.total_count_is_exact.type`; string, required)
          - example: `"boolean"`
    - `type` (`get_IndicatorList.response.200.properties.pagination.type`; string, required)
      - example: `"object"`
- `type` (`get_IndicatorList.response.200.type`; string, required)
  - example: `"object"`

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

- `errors` (`get_IndicatorList.response.400.errors`; array of object, required)
  - `message` (`get_IndicatorList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_IndicatorList.response.400.result`; object, required)
- `success` (`get_IndicatorList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/methods/list/index.md
