---
title: "List a priority intelligence requirement's matched events"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List a priority intelligence requirement's matched events

Path: API Reference › Cloudforce One › Priority Intelligence › Matches

`GET /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/{priority_id}/matches`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/{priority_id}/matches`

Returns the events matched by the PIR's query, newest match first. Each item has the Event List event fields plus the match fields. Only datasets the account can read now are included, and deleted events are left out, so a page can hold fewer items than `per_page` while `result_info.cursor` is still set. `backfill` matches came from the 30 days before the PIR was activated or its query changed and are never notified. `delivered` matches were included in a digest that the notification service accepted; who receives it depends on the account's notification policies for the PIR. Requires the Threat Events entitlement.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_PirMatchesList.path.account_id`; string, required)
  - minLength: `1`
- `priority_id` (`get_PirMatchesList.path.priority_id`; string, required)
  - format: `uuid`

## Query parameters

- `cursor` (`get_PirMatchesList.query.cursor`; string, optional) — `result_info.cursor` from the previous page. Omit for the newest matches.
  - maxLength: `512`
- `per_page` (`get_PirMatchesList.query.per_page`; integer, optional) — Matches per page.
  - maximum: `100` · minimum: `1` · default: `50`
- `triage_state` (`get_PirMatchesList.query.triage_state`; string, optional) — Only matches in this triage state.
  - one of `"new"`, `"relevant"`, `"not_relevant"`

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence matches list \
    --priority-id <priority-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/$PRIORITY_ID/matches \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

A page of matched events

### 400

Invalid query or cursor

### 404

PIR not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/matches/methods/list/index.md
