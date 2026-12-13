---
title: "Count a priority intelligence requirement's matched events per day"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Count a priority intelligence requirement's matched events per day

Path: API Reference › Cloudforce One › Priority Intelligence › Matches

`GET /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/{priority_id}/matches/series`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/{priority_id}/matches/series`

Returns the PIR's matches per UTC day of when each matched event was added to its dataset, over the same matches as the matches list, in datasets the account can read now. Every day in the range is listed, including days with no matches. The range defaults to the last 30 days and is at most 90 days, because matches are kept for 90 days. Days before the PIR was activated hold only the most recent backfill matches. Requires the Threat Events entitlement.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_PirMatchSeries.path.account_id`; string, required)
  - minLength: `1`
- `priority_id` (`get_PirMatchSeries.path.priority_id`; string, required)
  - format: `uuid`

## Query parameters

- `since` (`get_PirMatchSeries.query.since`; string, optional) — Start of the range, inclusive, on when each matched event was added to its dataset. ISO 8601; defaults to 30 days before `until`.
  - format: `date-time`
- `until` (`get_PirMatchSeries.query.until`; string, optional) — End of the range, exclusive. ISO 8601; defaults to now. The range is at most 90 days.
  - format: `date-time`
- `triage_state` (`get_PirMatchSeries.query.triage_state`; string, optional) — Only matches in this triage state.
  - one of `"new"`, `"relevant"`, `"not_relevant"`
- `include_backfill` (`get_PirMatchSeries.query.include_backfill`; string, optional) — Include matches from the 30 days before activation. Defaults to true.
  - one of `"true"`, `"false"` · default: `"true"`

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence matches series <priority-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/$PRIORITY_ID/matches/series \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Matches per day

#### Example

```json
{
  "days": [
    {
      "count": 0,
      "date": "string"
    }
  ],
  "interval": "day",
  "since": "2019-08-24T14:15:22Z",
  "total": 0,
  "until": "2019-08-24T14:15:22Z",
  "without_created_at": 0
}
```

- `days` (`get_PirMatchSeries.response.200.days`; array of object, required) — Every UTC day overlapping the range, oldest first, including days with no matches.
  - `count` (`get_PirMatchSeries.response.200.days.count`; integer, required) — Matches whose event was added to its dataset that day.
  - `date` (`get_PirMatchSeries.response.200.days.date`; string, required) — UTC day, YYYY-MM-DD.
- `interval` (`get_PirMatchSeries.response.200.interval`; string, required)
  - one of `"day"`
- `since` (`get_PirMatchSeries.response.200.since`; string, required) — Start of the range, inclusive.
  - format: `date-time`
- `total` (`get_PirMatchSeries.response.200.total`; integer, required) — Matches in the range; the sum of `days[].count`.
- `until` (`get_PirMatchSeries.response.200.until`; string, required) — End of the range, exclusive.
  - format: `date-time`
- `without_created_at` (`get_PirMatchSeries.response.200.without_created_at`; integer, required) — Matches that pass the other filters but have no record of when their event was added, so they are on no day. Not limited to the range.

### 400

Invalid query

### 404

PIR not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/matches/methods/series/index.md
