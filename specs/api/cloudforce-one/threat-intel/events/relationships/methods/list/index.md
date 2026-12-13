---
title: "List related events"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List related events

Path: API Reference › Cloudforce One › Threat Intel › Events › Relationships

`GET /accounts/{account_id}/cloudforce-one/events/by-id/{event_id}/relationships`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/by-id/{event_id}/relationships`

Lists events related to an event by following its relationships. `datasetId` is required. Use `direction`, `maxDepth`, and `relationshipTypes` to control which relationships are followed.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_EventRelationships.path.account_id`; string, required) — Account ID.
- `event_id` (`get_EventRelationships.path.event_id`; string, required) — Event UUID.

## Query parameters

- `datasetId` (`get_EventRelationships.query.datasetId`; string, required) — The dataset ID to search within.
- `direction` (`get_EventRelationships.query.direction`; string, optional) — The direction to traverse the graph. Defaults to 'both' to search all.
  - one of `"ancestors"`, `"descendants"`, `"both"` · default: `"both"`
- `maxDepth` (`get_EventRelationships.query.maxDepth`; number, optional) — The maximum depth to traverse. Defaults to 5.
- `relationshipTypes` (`get_EventRelationships.query.relationshipTypes`; any of, optional) — An optional array of relationship types to filter by.
  - any of the following: `string`, `array<string>`
- `indicatorTypeIds` (`get_EventRelationships.query.indicatorTypeIds`; array of string, optional) — An optional array of indicator type IDs to filter the results by.
- `includeParent` (`get_EventRelationships.query.includeParent`; boolean, optional) — Whether to include the starting event in the results. Defaults to true.
  - default: `true`
- `page` (`get_EventRelationships.query.page`; number, optional)
- `pageSize` (`get_EventRelationships.query.pageSize`; number, optional)

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events relationships list \
    --event-id <event-id> \
    --dataset-id <dataset-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/by-id/$EVENT_ID/relationships \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "datasetId=$DATASETID"
```

## Responses

### 200

Returns a list of events related to the specified starting event.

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

- `attacker` (`get_EventRelationships.response.200.attacker`; string, required)
  - example: `"Flying Yeti"`
- `attackerCountry` (`get_EventRelationships.response.200.attackerCountry`; string, required)
  - example: `"CN"`
- `attackerCountryAlpha3` (`get_EventRelationships.response.200.attackerCountryAlpha3`; string, required)
  - example: `"CHN"`
- `category` (`get_EventRelationships.response.200.category`; string, required)
  - example: `"Domain Resolution"`
- `datasetId` (`get_EventRelationships.response.200.datasetId`; string, required)
  - example: `"dataset-example-id"`
- `date` (`get_EventRelationships.response.200.date`; string, required)
  - example: `"2022-04-01T00:00:00Z"`
- `event` (`get_EventRelationships.response.200.event`; string, required)
  - example: `"An attacker registered the domain domain.com"`
- `hasChildren` (`get_EventRelationships.response.200.hasChildren`; boolean, required)
- `indicator` (`get_EventRelationships.response.200.indicator`; string, required)
  - example: `"domain.com"`
- `indicatorType` (`get_EventRelationships.response.200.indicatorType`; string, required)
  - example: `"domain"`
- `indicatorTypeId` (`get_EventRelationships.response.200.indicatorTypeId`; number, required)
  - example: `5`
- `killChain` (`get_EventRelationships.response.200.killChain`; number, required)
- `mitreAttack` (`get_EventRelationships.response.200.mitreAttack`; array of string, required)
- `mitreCapec` (`get_EventRelationships.response.200.mitreCapec`; array of string, required)
- `numReferenced` (`get_EventRelationships.response.200.numReferenced`; number, required)
- `numReferences` (`get_EventRelationships.response.200.numReferences`; number, required)
- `rawId` (`get_EventRelationships.response.200.rawId`; string, required)
  - example: `"453gw34w3"`
- `referenced` (`get_EventRelationships.response.200.referenced`; array of string, required)
- `referencedIds` (`get_EventRelationships.response.200.referencedIds`; array of number, required)
- `references` (`get_EventRelationships.response.200.references`; array of string, required)
- `referencesIds` (`get_EventRelationships.response.200.referencesIds`; array of number, required)
- `tags` (`get_EventRelationships.response.200.tags`; array of string, required)
- `targetCountry` (`get_EventRelationships.response.200.targetCountry`; string, required)
  - example: `"US"`
- `targetCountryAlpha3` (`get_EventRelationships.response.200.targetCountryAlpha3`; string, required)
  - example: `"USA"`
- `targetIndustry` (`get_EventRelationships.response.200.targetIndustry`; string, required)
  - example: `"Agriculture"`
- `tlp` (`get_EventRelationships.response.200.tlp`; string, required)
  - example: `"amber"`
- `uuid` (`get_EventRelationships.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `insight` (`get_EventRelationships.response.200.insight`; string, optional)
- `releasabilityId` (`get_EventRelationships.response.200.releasabilityId`; string, optional)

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

- `errors` (`get_EventRelationships.response.400.errors`; array of object, required)
  - `message` (`get_EventRelationships.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_EventRelationships.response.400.result`; object, required)
- `success` (`get_EventRelationships.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/relationships/methods/list/index.md
