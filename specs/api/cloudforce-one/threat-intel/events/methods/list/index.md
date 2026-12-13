---
title: "List events"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List events

Path: API Reference › Cloudforce One › Threat Intel › Events

`GET /accounts/{account_id}/cloudforce-one/events`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events`

Lists events, with filters passed as query parameters. `datasetId` accepts dataset UUIDs or one scope value used alone: `all` (or `*`) and `operational` select the intelligence datasets you can read, and `analytics` selects the analytics datasets you can read. A scope value covers at most 50 datasets. Without `datasetId`, the default Cloudforce One Threat Events dataset is used. To send filters in a JSON body instead, use `threat-intel events search`.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_EventListGet.path.account_id`; string, required) — Account ID.

## Query parameters

- `cursor` (`get_EventListGet.query.cursor`; string, optional) — Cursor for pagination. When provided, filters are embedded in the cursor so you only need to pass cursor and pageSize. Returned in the previous response's result_info.cursor field. Use cursor-based pagination for deep pagination (beyond 100,000 records) or for optimal performance.
  - example: `"eyJ2ZXJzaW9uIjoxLCJwb3NpdGlvbiI6eyJkYXRlIjoiMjAyNC0wMS0xMlQxMDowMDowMFoiLCJ1dWlkIjoiYWJjMTIzIn19"`
- `search` (`get_EventListGet.query.search`; array\<any of\>, optional) — JSON-encoded. Structured search as a JSON array of {field, op, value} objects, AND'd together. Max 10 conditions per request. `in` and `notIn` take an array of up to 100 values. `containsAny` takes an array of up to 50 strings and matches when the field contains any of them; it is not supported for `indicator`, `date`, `killChain`, or `hasChildren`. Exclusions: `not` drops events without a value for the field; `notIn` and `notContains` keep them. On intelligence datasets, a `notIn` list containing `"unknown"` also drops them; analytics datasets treat `"unknown"` as a literal value.
  - default: `[]`
  - any of the following:
    - `object`
      - `field` (`get_EventListGet.query.search.1.field`; string, required)
        - one of `"attacker"`, `"attackerCountry"`, `"category"`, `"createdAt"`, `"date"`, `"event"`, `"indicator"`, `"indicatorType"`, `"mitreAttack"`, `"mitreCapec"`, `"tags"`, `"targetCountry"`, `"targetIndustry"`, `"tlp"`, `"uuid"`
      - `op` (`get_EventListGet.query.search.1.op`; string, required)
        - one of `"equals"`, `"not"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`, `"like"`, `"contains"`, `"startsWith"`, `"endsWith"`, `"find"`, `"notContains"`
      - `value` (`get_EventListGet.query.search.1.value`; string, required)
        - maxLength: `512` · minLength: `1`
    - `object`
      - `field` (`get_EventListGet.query.search.2.field`; string, required)
        - one of `"attacker"`, `"attackerCountry"`, `"category"`, `"createdAt"`, `"date"`, `"event"`, `"indicator"`, `"indicatorType"`, `"mitreAttack"`, `"mitreCapec"`, `"tags"`, `"targetCountry"`, `"targetIndustry"`, `"tlp"`, `"uuid"`
      - `op` (`get_EventListGet.query.search.2.op`; string, required)
        - one of `"in"`, `"notIn"`
      - `value` (`get_EventListGet.query.search.2.value`; array of string, required)
        - maxLength: `512` · minLength: `1`
    - `object`
      - `field` (`get_EventListGet.query.search.3.field`; string, required)
        - one of `"attacker"`, `"attackerCountry"`, `"category"`, `"createdAt"`, `"event"`, `"indicatorType"`, `"mitreAttack"`, `"mitreCapec"`, `"tags"`, `"targetCountry"`, `"targetIndustry"`, `"tlp"`, `"uuid"`
      - `op` (`get_EventListGet.query.search.3.op`; string, required)
        - one of `"containsAny"`
      - `value` (`get_EventListGet.query.search.3.value`; array of string, required)
        - maxLength: `512` · minLength: `1`
    - `object`
      - `field` (`get_EventListGet.query.search.4.field`; string, required)
        - one of `"killChain"`
      - `op` (`get_EventListGet.query.search.4.op`; string, required)
        - one of `"equals"`, `"not"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`
      - `value` (`get_EventListGet.query.search.4.value`; any of, required)
        - any of the following: `number`, `string`
    - `object`
      - `field` (`get_EventListGet.query.search.5.field`; string, required)
        - one of `"killChain"`
      - `op` (`get_EventListGet.query.search.5.op`; string, required)
        - one of `"in"`, `"notIn"`
      - `value` (`get_EventListGet.query.search.5.value`; array\<any of\>, required)
        - any of the following: `number`, `string`
    - `object`
      - `field` (`get_EventListGet.query.search.6.field`; string, required)
        - one of `"hasChildren"`
      - `op` (`get_EventListGet.query.search.6.op`; string, required)
        - one of `"equals"`, `"not"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`
      - `value` (`get_EventListGet.query.search.6.value`; any of, required)
        - any of the following:
          - `boolean`
          - `string`: one of `"true"`
          - `string`: one of `"false"`
          - `number`: one of `1`
          - `number`: one of `0`
          - `string`: one of `"1"`
          - `string`: one of `"0"`
    - `object`
      - `field` (`get_EventListGet.query.search.7.field`; string, required)
        - one of `"hasChildren"`
      - `op` (`get_EventListGet.query.search.7.op`; string, required)
        - one of `"in"`, `"notIn"`
      - `value` (`get_EventListGet.query.search.7.value`; array\<any of\>, required)
        - any of the following:
          - `boolean`
          - `string`: one of `"true"`
          - `string`: one of `"false"`
          - `number`: one of `1`
          - `number`: one of `0`
          - `string`: one of `"1"`
          - `string`: one of `"0"`
- `searchBranches` (`get_EventListGet.query.searchBranches`; array of array\<any of\>, optional) — JSON-encoded. OR branches of structured search filters. Filters within a branch are AND'd, branches are OR'd, and the result is AND'd with `search`: `AND(search) AND OR(AND(branch 1), ...)`. Max 8 branches of 1-10 conditions each. On analytics datasets, branches can't filter on `tags`, and on other datasets `indicator` filters are not yet supported inside branches. Cursor pages carry the original branches, so do not resend them with `cursor`.
- `page` (`get_EventListGet.query.page`; number, optional) — Page number (1-indexed) for offset-based pagination. Limited to offset of 100,000 records. For deep pagination, use cursor-based pagination instead.
- `pageSize` (`get_EventListGet.query.pageSize`; number, optional) — Number of results per page. Maximum 25,000.
- `orderBy` (`get_EventListGet.query.orderBy`; string, optional)
- `order` (`get_EventListGet.query.order`; string, optional)
  - one of `"asc"`, `"desc"`
- `datasetId` (`get_EventListGet.query.datasetId`; array of string, optional) — Dataset UUIDs to query, or one standalone scope value: 'all'/'*' or 'operational' for readable intelligence datasets (isAnalytics=false), or 'analytics' for readable analytics datasets (isAnalytics=true). Scope values query at most 50 datasets. If not provided, uses the default dataset.
- `forceRefresh` (`get_EventListGet.query.forceRefresh`; boolean, optional)
- `format` (`get_EventListGet.query.format`; string, optional)
  - one of `"json"`, `"stix2"`, `"taxii"`
- `cache` (`get_EventListGet.query.cache`; string, optional) — Cache strategy. 'from-graph' serves results from the graph-node KV cache when all requested UUIDs are cached; falls back to normal path on partial/zero hit.
  - one of `"from-graph"`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const threatEvents = await client.cloudforceOne.threatEvents.list({ account_id: 'account_id' });

console.log(threatEvents);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
threat_events = client.cloudforce_one.threat_events.list(
    account_id="account_id",
)
print(threat_events)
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
  threatEvents, err := client.CloudforceOne.ThreatEvents.List(context.TODO(), cloudforce_one.ThreatEventListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", threatEvents)
}

```

## Responses

### 200

Returns a list of events.

#### Example

```json
[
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
]
```

- `attacker` (`get_EventListGet.response.200.attacker`; string, required)
  - example: `"Flying Yeti"`
- `attackerCountry` (`get_EventListGet.response.200.attackerCountry`; string, required)
  - example: `"CN"`
- `attackerCountryAlpha3` (`get_EventListGet.response.200.attackerCountryAlpha3`; string, required)
  - example: `"CHN"`
- `category` (`get_EventListGet.response.200.category`; string, required)
  - example: `"Domain Resolution"`
- `datasetId` (`get_EventListGet.response.200.datasetId`; string, required)
  - example: `"dataset-example-id"`
- `date` (`get_EventListGet.response.200.date`; string, required)
  - example: `"2022-04-01T00:00:00Z"`
- `event` (`get_EventListGet.response.200.event`; string, required)
  - example: `"An attacker registered the domain domain.com"`
- `hasChildren` (`get_EventListGet.response.200.hasChildren`; boolean, required)
- `indicator` (`get_EventListGet.response.200.indicator`; string, required)
  - example: `"domain.com"`
- `indicatorType` (`get_EventListGet.response.200.indicatorType`; string, required)
  - example: `"domain"`
- `indicatorTypeId` (`get_EventListGet.response.200.indicatorTypeId`; number, required)
  - example: `5`
- `killChain` (`get_EventListGet.response.200.killChain`; number, required)
- `mitreAttack` (`get_EventListGet.response.200.mitreAttack`; array of string, required)
- `mitreCapec` (`get_EventListGet.response.200.mitreCapec`; array of string, required)
- `numReferenced` (`get_EventListGet.response.200.numReferenced`; number, required)
- `numReferences` (`get_EventListGet.response.200.numReferences`; number, required)
- `rawId` (`get_EventListGet.response.200.rawId`; string, required)
  - example: `"453gw34w3"`
- `referenced` (`get_EventListGet.response.200.referenced`; array of string, required)
- `referencedIds` (`get_EventListGet.response.200.referencedIds`; array of number, required)
- `references` (`get_EventListGet.response.200.references`; array of string, required)
- `referencesIds` (`get_EventListGet.response.200.referencesIds`; array of number, required)
- `tags` (`get_EventListGet.response.200.tags`; array of string, required)
- `targetCountry` (`get_EventListGet.response.200.targetCountry`; string, required)
  - example: `"US"`
- `targetCountryAlpha3` (`get_EventListGet.response.200.targetCountryAlpha3`; string, required)
  - example: `"USA"`
- `targetIndustry` (`get_EventListGet.response.200.targetIndustry`; string, required)
  - example: `"Agriculture"`
- `tlp` (`get_EventListGet.response.200.tlp`; string, required)
  - example: `"amber"`
- `uuid` (`get_EventListGet.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `insight` (`get_EventListGet.response.200.insight`; string, optional)
- `releasabilityId` (`get_EventListGet.response.200.releasabilityId`; string, optional)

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

- `errors` (`get_EventListGet.response.400.errors`; array of object, required)
  - `message` (`get_EventListGet.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_EventListGet.response.400.result`; object, required)
- `success` (`get_EventListGet.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/methods/list/index.md
