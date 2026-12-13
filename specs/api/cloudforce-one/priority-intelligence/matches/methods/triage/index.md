---
title: "Triage a priority intelligence requirement's matched events"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Triage a priority intelligence requirement's matched events

Path: API Reference › Cloudforce One › Priority Intelligence › Matches

`PATCH /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/{priority_id}/matches`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/{priority_id}/matches`

Sets `triage_state` (`new`, `relevant`, or `not_relevant`) on up to 100 matches. Matches that do not exist, or are in datasets the account can no longer read, are returned in `not_found`. Setting `new` clears `triaged_at` and `triaged_by`. Requires the Threat Events entitlement.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_PirMatchesTriage.path.account_id`; string, required)
  - minLength: `1`
- `priority_id` (`patch_PirMatchesTriage.path.priority_id`; string, required)
  - format: `uuid`

## Request body

- `matches` (`patch_PirMatchesTriage.matches`; array of object, required) — Up to 100 matches to set the triage state on.
  - `dataset_id` (`patch_PirMatchesTriage.matches.dataset_id`; string, required) — The match's `datasetId`.
    - format: `uuid`
  - `event_id` (`patch_PirMatchesTriage.matches.event_id`; string, required) — The match's event `uuid`.
    - format: `uuid`
- `triage_state` (`patch_PirMatchesTriage.triage_state`; string, required)
  - one of `"new"`, `"relevant"`, `"not_relevant"`

## Example request

```json
{
  "matches": [
    {
      "dataset_id": "8c4c51f1-f6f3-43bc-b65d-7415e8ef22c0",
      "event_id": "a7a26ff2-e851-45b6-9634-d595f45458b7"
    }
  ],
  "triage_state": "new"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence matches triage <priority-id> \
    --matches <matches> \
    --triage-state <triage-state>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/$PRIORITY_ID/matches \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"matches":[{"dataset_id":"<dataset_id>","event_id":"<event_id>"}],"triage_state":"new"}'
```

## Responses

### 200

The matches that were updated and those not found

### 400

Invalid body

### 404

PIR not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/matches/methods/triage/index.md
