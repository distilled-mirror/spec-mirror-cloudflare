---
title: "Update events in bulk"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update events in bulk

Path: API Reference › Cloudforce One › Threat Intel › Events

`PATCH /accounts/{account_id}/cloudforce-one/events/update/bulk`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/update/bulk`

Applies the same field values to up to 100 events in one dataset. The `date` field can't be changed in bulk.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_EventUpdateBulk.path.account_id`; string, required) — Account ID.

## Request body

- `datasetId` (`patch_EventUpdateBulk.datasetId`; string, required) — Dataset ID containing the events to update. Required to prevent cross-account modifications.
  - example: `"9b769969-a211-466c-8ac3-cb91266a066a"`
- `eventIds` (`patch_EventUpdateBulk.eventIds`; array of string, required) — List of event UUIDs to update (1-100)
  - example: `["uuid-1","uuid-2","uuid-3"]`
- `updates` (`patch_EventUpdateBulk.updates`; object, required) — Fields to update on all specified events. All fields including 'insight' are supported, except 'date' which requires shard migration.
  - `attacker` (`patch_EventUpdateBulk.updates.attacker`; string, optional, nullable)
    - example: `"Flying Yeti"`
  - `attackerCountry` (`patch_EventUpdateBulk.updates.attackerCountry`; string, optional)
    - example: `"CN"`
  - `category` (`patch_EventUpdateBulk.updates.category`; string, optional)
    - example: `"Domain Resolution"`
  - `createdAt` (`patch_EventUpdateBulk.updates.createdAt`; string, optional)
    - format: `date-time` · example: `"2025-12-19T00:00:00Z"`
  - `event` (`patch_EventUpdateBulk.updates.event`; string, optional)
    - example: `"An attacker registered the domain domain.com"`
  - `indicator` (`patch_EventUpdateBulk.updates.indicator`; string, optional)
    - example: `"domain2.com"`
  - `indicatorType` (`patch_EventUpdateBulk.updates.indicatorType`; string, optional)
    - example: `"domain"`
  - `insight` (`patch_EventUpdateBulk.updates.insight`; string, optional)
    - example: `"This event indicates a potential phishing campaign"`
  - `raw` (`patch_EventUpdateBulk.updates.raw`; object, optional)
    - `data` (`patch_EventUpdateBulk.updates.raw.data`; object, optional, nullable)
    - `source` (`patch_EventUpdateBulk.updates.raw.source`; string, optional)
      - example: `"example.com"`
    - `tlp` (`patch_EventUpdateBulk.updates.raw.tlp`; string, optional)
      - example: `"amber"`
  - `targetCountry` (`patch_EventUpdateBulk.updates.targetCountry`; string, optional)
    - example: `"US"`
  - `targetIndustry` (`patch_EventUpdateBulk.updates.targetIndustry`; string, optional)
    - example: `"Insurance"`
  - `tlp` (`patch_EventUpdateBulk.updates.tlp`; string, optional)
    - example: `"amber"`

## Example request

```json
{
  "datasetId": "9b769969-a211-466c-8ac3-cb91266a066a",
  "eventIds": [
    "uuid-1",
    "uuid-2",
    "uuid-3"
  ],
  "updates": {
    "attacker": "Flying Yeti",
    "attackerCountry": "CN",
    "category": "Domain Resolution",
    "createdAt": "2025-12-19T00:00:00Z",
    "event": "An attacker registered the domain domain.com",
    "indicator": "domain2.com",
    "indicatorType": "domain",
    "insight": "This event indicates a potential phishing campaign",
    "raw": {
      "data": {},
      "source": "example.com",
      "tlp": "amber"
    },
    "targetCountry": "US",
    "targetIndustry": "Insurance",
    "tlp": "amber"
  }
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events bulk-edit \
    --dataset-id <dataset-id> \
    --event-ids <event-ids>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/update/bulk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"datasetId":"9b769969-a211-466c-8ac3-cb91266a066a","eventIds":["uuid-1","uuid-2","uuid-3"],"updates":{}}'
```

## Responses

### 200

Returns the count of updated events and any failures.

#### Example

```json
{
  "failedCount": 1,
  "failures": [
    {
      "error": "Event not found",
      "eventId": "12345678-1234-1234-1234-1234567890ab"
    }
  ],
  "updatedCount": 5
}
```

- `failedCount` (`patch_EventUpdateBulk.response.200.failedCount`; number, required)
  - example: `1`
- `updatedCount` (`patch_EventUpdateBulk.response.200.updatedCount`; number, required)
  - example: `5`
- `failures` (`patch_EventUpdateBulk.response.200.failures`; array of object, optional) — List of events that failed to update with error messages
  - `error` (`patch_EventUpdateBulk.response.200.failures.error`; string, required)
    - example: `"Event not found"`
  - `eventId` (`patch_EventUpdateBulk.response.200.failures.eventId`; string, required)
    - example: `"12345678-1234-1234-1234-1234567890ab"`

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

- `errors` (`patch_EventUpdateBulk.response.400.errors`; array of object, required)
  - `message` (`patch_EventUpdateBulk.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_EventUpdateBulk.response.400.result`; object, required)
- `success` (`patch_EventUpdateBulk.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/methods/bulk-edit/index.md
