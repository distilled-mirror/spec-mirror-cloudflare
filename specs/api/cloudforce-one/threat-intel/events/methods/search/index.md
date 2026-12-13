---
title: "Search events"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search events

Path: API Reference › Cloudforce One › Threat Intel › Events

`POST /accounts/{account_id}/cloudforce-one/events`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events`

Lists events, with filters sent in a JSON request body. Accepts the same filters as `threat-intel events list` and suits long or complex `search` filters. `datasetId` accepts dataset UUIDs or one scope value used alone: `all` (or `*`) and `operational` select the intelligence datasets you can read, and `analytics` selects the analytics datasets you can read. A scope value covers at most 50 datasets. Without `datasetId`, the default Cloudforce One Threat Events dataset is used.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_EventList.path.account_id`; string, required) — Account ID.

## Query parameters

- `forceRefresh` (`post_EventList.query.forceRefresh`; boolean, optional)
- `format` (`post_EventList.query.format`; string, optional) — Output format for event data. 'json' returns the default format, 'stix2' returns STIX 2.1 Sighting SROs with linked Indicator SDOs, Observed Data SDOs, and SCOs, 'taxii' returns a TAXII 2.1 Envelope with Content-Type application/taxii+json;version=2.1.
  - one of `"json"`, `"stix2"`, `"taxii"` · example: `"json"`
- `cache` (`post_EventList.query.cache`; string, optional) — Cache strategy. 'from-graph' serves results from the graph-node KV cache when all requested UUIDs are cached; falls back to normal path on partial/zero hit.
  - one of `"from-graph"`

## Request body

- `cursor` (`post_EventList.cursor`; string, optional) — Cursor for pagination. When provided, filters are embedded in the cursor so you only need to pass cursor and pageSize.
  - example: `"eyJ2ZXJzaW9uIjoxLCJwb3NpdGlvbiI6eyJkYXRlIjoiMjAyNC0wMS0xMlQxMDowMDowMFoiLCJ1dWlkIjoiYWJjMTIzIn19"`
- `datasetId` (`post_EventList.datasetId`; array of string, optional) — Dataset UUIDs to query, or one standalone scope value: 'all'/'*' or 'operational' for readable intelligence datasets (isAnalytics=false), or 'analytics' for readable analytics datasets (isAnalytics=true). Scope values query at most 50 datasets. If not provided, uses the default dataset.
- `order` (`post_EventList.order`; string, optional)
  - one of `"asc"`, `"desc"`
- `orderBy` (`post_EventList.orderBy`; string, optional)
  - example: `"created"`
- `page` (`post_EventList.page`; number, optional)
  - example: `1`
- `pageSize` (`post_EventList.pageSize`; number, optional)
  - example: `100`
- `search` (`post_EventList.search`; array\<any of\>, optional) — Structured search as a JSON array of {field, op, value} objects, AND'd together. Max 10 conditions per request. `in` and `notIn` take an array of up to 100 values. `containsAny` takes an array of up to 50 strings and matches when the field contains any of them; it is not supported for `indicator`, `date`, `killChain`, or `hasChildren`. Exclusions: `not` drops events without a value for the field; `notIn` and `notContains` keep them. On intelligence datasets, a `notIn` list containing `"unknown"` also drops them; analytics datasets treat `"unknown"` as a literal value.
  - default: `[]`
  - any of the following:
    - `object`
      - `field` (`post_EventList.search.1.field`; string, required)
        - one of `"attacker"`, `"attackerCountry"`, `"category"`, `"createdAt"`, `"date"`, `"event"`, `"indicator"`, `"indicatorType"`, `"mitreAttack"`, `"mitreCapec"`, `"tags"`, `"targetCountry"`, `"targetIndustry"`, `"tlp"`, `"uuid"`
      - `op` (`post_EventList.search.1.op`; string, required)
        - one of `"equals"`, `"not"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`, `"like"`, `"contains"`, `"startsWith"`, `"endsWith"`, `"find"`, `"notContains"`
      - `value` (`post_EventList.search.1.value`; string, required)
        - maxLength: `512` · minLength: `1`
    - `object`
      - `field` (`post_EventList.search.2.field`; string, required)
        - one of `"attacker"`, `"attackerCountry"`, `"category"`, `"createdAt"`, `"date"`, `"event"`, `"indicator"`, `"indicatorType"`, `"mitreAttack"`, `"mitreCapec"`, `"tags"`, `"targetCountry"`, `"targetIndustry"`, `"tlp"`, `"uuid"`
      - `op` (`post_EventList.search.2.op`; string, required)
        - one of `"in"`, `"notIn"`
      - `value` (`post_EventList.search.2.value`; array of string, required)
        - maxLength: `512` · minLength: `1`
    - `object`
      - `field` (`post_EventList.search.3.field`; string, required)
        - one of `"attacker"`, `"attackerCountry"`, `"category"`, `"createdAt"`, `"event"`, `"indicatorType"`, `"mitreAttack"`, `"mitreCapec"`, `"tags"`, `"targetCountry"`, `"targetIndustry"`, `"tlp"`, `"uuid"`
      - `op` (`post_EventList.search.3.op`; string, required)
        - one of `"containsAny"`
      - `value` (`post_EventList.search.3.value`; array of string, required)
        - maxLength: `512` · minLength: `1`
    - `object`
      - `field` (`post_EventList.search.4.field`; string, required)
        - one of `"killChain"`
      - `op` (`post_EventList.search.4.op`; string, required)
        - one of `"equals"`, `"not"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`
      - `value` (`post_EventList.search.4.value`; any of, required)
        - any of the following: `number`, `string`
    - `object`
      - `field` (`post_EventList.search.5.field`; string, required)
        - one of `"killChain"`
      - `op` (`post_EventList.search.5.op`; string, required)
        - one of `"in"`, `"notIn"`
      - `value` (`post_EventList.search.5.value`; array\<any of\>, required)
        - any of the following: `number`, `string`
    - `object`
      - `field` (`post_EventList.search.6.field`; string, required)
        - one of `"hasChildren"`
      - `op` (`post_EventList.search.6.op`; string, required)
        - one of `"equals"`, `"not"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`
      - `value` (`post_EventList.search.6.value`; any of, required)
        - any of the following:
          - `boolean`
          - `string`: one of `"true"`
          - `string`: one of `"false"`
          - `number`: one of `1`
          - `number`: one of `0`
          - `string`: one of `"1"`
          - `string`: one of `"0"`
    - `object`
      - `field` (`post_EventList.search.7.field`; string, required)
        - one of `"hasChildren"`
      - `op` (`post_EventList.search.7.op`; string, required)
        - one of `"in"`, `"notIn"`
      - `value` (`post_EventList.search.7.value`; array\<any of\>, required)
        - any of the following:
          - `boolean`
          - `string`: one of `"true"`
          - `string`: one of `"false"`
          - `number`: one of `1`
          - `number`: one of `0`
          - `string`: one of `"1"`
          - `string`: one of `"0"`
- `searchBranches` (`post_EventList.searchBranches`; array of array\<any of\>, optional) — OR branches of structured search filters. Filters within a branch are AND'd, branches are OR'd, and the result is AND'd with `search`: `AND(search) AND OR(AND(branch 1), ...)`. Max 8 branches of 1-10 conditions each. On analytics datasets, branches can't filter on `tags`, and on other datasets `indicator` filters are not yet supported inside branches. Cursor pages carry the original branches, so do not resend them with `cursor`.

## Example request

```json
{
  "cursor": "eyJ2ZXJzaW9uIjoxLCJwb3NpdGlvbiI6eyJkYXRlIjoiMjAyNC0wMS0xMlQxMDowMDowMFoiLCJ1dWlkIjoiYWJjMTIzIn19",
  "datasetId": [
    "7632a037-fdef-4899-9b12-148470aae772"
  ],
  "order": "asc",
  "orderBy": "created",
  "page": 1,
  "pageSize": 100,
  "search": [],
  "searchBranches": [
    [
      {
        "field": "attacker",
        "op": "equals",
        "value": "string"
      }
    ]
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events search
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"cursor":"eyJ2ZXJzaW9uIjoxLCJwb3NpdGlvbiI6eyJkYXRlIjoiMjAyNC0wMS0xMlQxMDowMDowMFoiLCJ1dWlkIjoiYWJjMTIzIn19","orderBy":"created","page":1,"pageSize":100}'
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

- `attacker` (`post_EventList.response.200.attacker`; string, required)
  - example: `"Flying Yeti"`
- `attackerCountry` (`post_EventList.response.200.attackerCountry`; string, required)
  - example: `"CN"`
- `attackerCountryAlpha3` (`post_EventList.response.200.attackerCountryAlpha3`; string, required)
  - example: `"CHN"`
- `category` (`post_EventList.response.200.category`; string, required)
  - example: `"Domain Resolution"`
- `datasetId` (`post_EventList.response.200.datasetId`; string, required)
  - example: `"dataset-example-id"`
- `date` (`post_EventList.response.200.date`; string, required)
  - example: `"2022-04-01T00:00:00Z"`
- `event` (`post_EventList.response.200.event`; string, required)
  - example: `"An attacker registered the domain domain.com"`
- `hasChildren` (`post_EventList.response.200.hasChildren`; boolean, required)
- `indicator` (`post_EventList.response.200.indicator`; string, required)
  - example: `"domain.com"`
- `indicatorType` (`post_EventList.response.200.indicatorType`; string, required)
  - example: `"domain"`
- `indicatorTypeId` (`post_EventList.response.200.indicatorTypeId`; number, required)
  - example: `5`
- `killChain` (`post_EventList.response.200.killChain`; number, required)
- `mitreAttack` (`post_EventList.response.200.mitreAttack`; array of string, required)
- `mitreCapec` (`post_EventList.response.200.mitreCapec`; array of string, required)
- `numReferenced` (`post_EventList.response.200.numReferenced`; number, required)
- `numReferences` (`post_EventList.response.200.numReferences`; number, required)
- `rawId` (`post_EventList.response.200.rawId`; string, required)
  - example: `"453gw34w3"`
- `referenced` (`post_EventList.response.200.referenced`; array of string, required)
- `referencedIds` (`post_EventList.response.200.referencedIds`; array of number, required)
- `references` (`post_EventList.response.200.references`; array of string, required)
- `referencesIds` (`post_EventList.response.200.referencesIds`; array of number, required)
- `tags` (`post_EventList.response.200.tags`; array of string, required)
- `targetCountry` (`post_EventList.response.200.targetCountry`; string, required)
  - example: `"US"`
- `targetCountryAlpha3` (`post_EventList.response.200.targetCountryAlpha3`; string, required)
  - example: `"USA"`
- `targetIndustry` (`post_EventList.response.200.targetIndustry`; string, required)
  - example: `"Agriculture"`
- `tlp` (`post_EventList.response.200.tlp`; string, required)
  - example: `"amber"`
- `uuid` (`post_EventList.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `insight` (`post_EventList.response.200.insight`; string, optional)
- `releasabilityId` (`post_EventList.response.200.releasabilityId`; string, optional)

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

- `errors` (`post_EventList.response.400.errors`; array of object, required)
  - `message` (`post_EventList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_EventList.response.400.result`; object, required)
- `success` (`post_EventList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/methods/search/index.md
