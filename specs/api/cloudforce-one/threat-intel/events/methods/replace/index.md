---
title: "Update an event"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an event

Path: API Reference › Cloudforce One › Threat Intel › Events

`POST /accounts/{account_id}/cloudforce-one/events/{event_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/{event_id}`

Updates the given fields of an event and leaves the other fields unchanged. `datasetId` is required.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_EventUpdate.path.account_id`; string, required) — Account ID.
- `event_id` (`post_EventUpdate.path.event_id`; string, required) — Event UUID.

## Request body

- `datasetId` (`post_EventUpdate.datasetId`; string, required) — Dataset ID containing the event to update.
  - example: `"9b769969-a211-466c-8ac3-cb91266a066a"`
- `attacker` (`post_EventUpdate.attacker`; string, optional, nullable)
  - example: `"Flying Yeti"`
- `attackerCountry` (`post_EventUpdate.attackerCountry`; string, optional)
  - example: `"CN"`
- `category` (`post_EventUpdate.category`; string, optional)
  - example: `"Domain Resolution"`
- `createdAt` (`post_EventUpdate.createdAt`; string, optional)
  - format: `date-time` · example: `"2025-12-19T00:00:00Z"`
- `date` (`post_EventUpdate.date`; string, optional)
  - format: `date-time` · example: `"2022-04-01T00:00:00Z"`
- `event` (`post_EventUpdate.event`; string, optional)
  - example: `"An attacker registered the domain domain.com"`
- `indicator` (`post_EventUpdate.indicator`; string, optional)
  - example: `"domain2.com"`
- `indicatorType` (`post_EventUpdate.indicatorType`; string, optional)
  - example: `"domain"`
- `insight` (`post_EventUpdate.insight`; string, optional)
  - example: `"new insight"`
- `raw` (`post_EventUpdate.raw`; object, optional)
  - `data` (`post_EventUpdate.raw.data`; object, optional, nullable)
  - `source` (`post_EventUpdate.raw.source`; string, optional)
    - example: `"example.com"`
  - `tlp` (`post_EventUpdate.raw.tlp`; string, optional)
    - example: `"amber"`
- `targetCountry` (`post_EventUpdate.targetCountry`; string, optional)
  - example: `"US"`
- `targetIndustry` (`post_EventUpdate.targetIndustry`; string, optional)
  - example: `"Insurance"`
- `tlp` (`post_EventUpdate.tlp`; string, optional)
  - example: `"amber"`

## Example request

```json
{
  "attacker": "Flying Yeti",
  "attackerCountry": "CN",
  "category": "Domain Resolution",
  "createdAt": "2025-12-19T00:00:00Z",
  "datasetId": "9b769969-a211-466c-8ac3-cb91266a066a",
  "date": "2022-04-01T00:00:00Z",
  "event": "An attacker registered the domain domain.com",
  "indicator": "domain2.com",
  "indicatorType": "domain",
  "insight": "new insight",
  "raw": {
    "data": {},
    "source": "example.com",
    "tlp": "amber"
  },
  "targetCountry": "US",
  "targetIndustry": "Insurance",
  "tlp": "amber"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/$EVENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"datasetId":"9b769969-a211-466c-8ac3-cb91266a066a"}'
```

## Responses

### 200

Returns the updated event.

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

- `attacker` (`post_EventUpdate.response.200.attacker`; string, required)
  - example: `"Flying Yeti"`
- `attackerCountry` (`post_EventUpdate.response.200.attackerCountry`; string, required)
  - example: `"CN"`
- `attackerCountryAlpha3` (`post_EventUpdate.response.200.attackerCountryAlpha3`; string, required)
  - example: `"CHN"`
- `category` (`post_EventUpdate.response.200.category`; string, required)
  - example: `"Domain Resolution"`
- `datasetId` (`post_EventUpdate.response.200.datasetId`; string, required)
  - example: `"dataset-example-id"`
- `date` (`post_EventUpdate.response.200.date`; string, required)
  - example: `"2022-04-01T00:00:00Z"`
- `event` (`post_EventUpdate.response.200.event`; string, required)
  - example: `"An attacker registered the domain domain.com"`
- `hasChildren` (`post_EventUpdate.response.200.hasChildren`; boolean, required)
- `indicator` (`post_EventUpdate.response.200.indicator`; string, required)
  - example: `"domain.com"`
- `indicatorType` (`post_EventUpdate.response.200.indicatorType`; string, required)
  - example: `"domain"`
- `indicatorTypeId` (`post_EventUpdate.response.200.indicatorTypeId`; number, required)
  - example: `5`
- `killChain` (`post_EventUpdate.response.200.killChain`; number, required)
- `mitreAttack` (`post_EventUpdate.response.200.mitreAttack`; array of string, required)
- `mitreCapec` (`post_EventUpdate.response.200.mitreCapec`; array of string, required)
- `numReferenced` (`post_EventUpdate.response.200.numReferenced`; number, required)
- `numReferences` (`post_EventUpdate.response.200.numReferences`; number, required)
- `rawId` (`post_EventUpdate.response.200.rawId`; string, required)
  - example: `"453gw34w3"`
- `referenced` (`post_EventUpdate.response.200.referenced`; array of string, required)
- `referencedIds` (`post_EventUpdate.response.200.referencedIds`; array of number, required)
- `references` (`post_EventUpdate.response.200.references`; array of string, required)
- `referencesIds` (`post_EventUpdate.response.200.referencesIds`; array of number, required)
- `tags` (`post_EventUpdate.response.200.tags`; array of string, required)
- `targetCountry` (`post_EventUpdate.response.200.targetCountry`; string, required)
  - example: `"US"`
- `targetCountryAlpha3` (`post_EventUpdate.response.200.targetCountryAlpha3`; string, required)
  - example: `"USA"`
- `targetIndustry` (`post_EventUpdate.response.200.targetIndustry`; string, required)
  - example: `"Agriculture"`
- `tlp` (`post_EventUpdate.response.200.tlp`; string, required)
  - example: `"amber"`
- `uuid` (`post_EventUpdate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `insight` (`post_EventUpdate.response.200.insight`; string, optional)
- `releasabilityId` (`post_EventUpdate.response.200.releasabilityId`; string, optional)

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

- `errors` (`post_EventUpdate.response.400.errors`; array of object, required)
  - `message` (`post_EventUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_EventUpdate.response.400.result`; object, required)
- `success` (`post_EventUpdate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/methods/replace/index.md
