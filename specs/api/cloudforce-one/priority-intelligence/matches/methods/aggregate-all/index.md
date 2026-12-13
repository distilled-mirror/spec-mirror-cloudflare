---
title: "Count matched events across the account's priority intelligence requirements"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Count matched events across the account's priority intelligence requirements

Path: API Reference › Cloudforce One › Priority Intelligence › Matches

`GET /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/matches/aggregate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/matches/aggregate`

Returns each active PIR's match counts, with the same fields and filters as a single PIR's aggregate, and the number of distinct values of each field across all of them, each value counted once. Counts are not summed across PIRs: an event can match several PIRs. Drafts are left out; PIRs the matcher paused are included. A PIR whose matches cannot be counted is returned with `error` and left out of `combined`. Requires the Threat Events entitlement.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_PirAllMatchAggregates.path.account_id`; string, required)
  - minLength: `1`

## Query parameters

- `aggregate_by` (`get_PirAllMatchAggregates.query.aggregate_by`; string, required) — Comma-separated fields to count: tags, attacker, attacker_country, target_industry, indicator, indicator_type. `indicator` is each event's primary indicator, the first one it was created with.
  - maxLength: `200` · minLength: `1`
- `limit` (`get_PirAllMatchAggregates.query.limit`; integer, optional) — Top values returned per field.
  - maximum: `100` · minimum: `1` · default: `10`
- `since` (`get_PirAllMatchAggregates.query.since`; string, optional) — Only matches first matched at or after this ISO 8601 time.
  - format: `date-time`
- `triage_state` (`get_PirAllMatchAggregates.query.triage_state`; string, optional) — Only matches in this triage state.
  - one of `"new"`, `"relevant"`, `"not_relevant"`
- `include_backfill` (`get_PirAllMatchAggregates.query.include_backfill`; string, optional) — Include matches from the 30 days before activation. Defaults to true.
  - one of `"true"`, `"false"` · default: `"true"`

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence matches aggregate-all \
    --aggregate-by <aggregate-by>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/matches/aggregate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "aggregate_by=$AGGREGATE_BY"
```

## Responses

### 200

Each active PIR's match counts and distinct values across them

#### Example

```json
{
  "combined": {
    "fields": {
      "attacker": {
        "distinct_values": 0,
        "distinct_values_truncated": true
      },
      "attacker_country": {
        "distinct_values": 0,
        "distinct_values_truncated": true
      },
      "indicator": {
        "distinct_values": 0,
        "distinct_values_truncated": true
      },
      "indicator_type": {
        "distinct_values": 0,
        "distinct_values_truncated": true
      },
      "tags": {
        "distinct_values": 0,
        "distinct_values_truncated": true
      },
      "target_industry": {
        "distinct_values": 0,
        "distinct_values_truncated": true
      }
    },
    "partial": true
  },
  "priorities": [
    {
      "error": "unavailable",
      "fields": {
        "attacker": {
          "buckets": [
            {
              "count": 0,
              "value": "string"
            }
          ],
          "distinct_values": 0,
          "without_value": 0
        },
        "attacker_country": {
          "buckets": [
            {
              "count": 0,
              "value": "string"
            }
          ],
          "distinct_values": 0,
          "without_value": 0
        },
        "indicator": {
          "buckets": [
            {
              "count": 0,
              "value": "string"
            }
          ],
          "distinct_values": 0,
          "without_value": 0
        },
        "indicator_type": {
          "buckets": [
            {
              "count": 0,
              "value": "string"
            }
          ],
          "distinct_values": 0,
          "without_value": 0
        },
        "tags": {
          "buckets": [
            {
              "count": 0,
              "value": "string"
            }
          ],
          "distinct_values": 0,
          "without_value": 0
        },
        "target_industry": {
          "buckets": [
            {
              "count": 0,
              "value": "string"
            }
          ],
          "distinct_values": 0,
          "without_value": 0
        }
      },
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "matches": {
        "counted": 0,
        "missing": 0,
        "pending": 0,
        "total": 0
      },
      "pause_reason": "string",
      "title": "string"
    }
  ]
}
```

- `combined` (`get_PirAllMatchAggregates.response.200.combined`; object, required)
  - `fields` (`get_PirAllMatchAggregates.response.200.combined.fields`; object, required)
    - `attacker` (`get_PirAllMatchAggregates.response.200.combined.fields.attacker`; object, optional)
      - `distinct_values` (`get_PirAllMatchAggregates.response.200.combined.fields.attacker.distinct_values`; integer, required, nullable) — Distinct values across the listed priorities, each counted once. Null when a priority has more distinct values than can be merged.
      - `distinct_values_truncated` (`get_PirAllMatchAggregates.response.200.combined.fields.attacker.distinct_values_truncated`; boolean, required)
    - `attacker_country` (`get_PirAllMatchAggregates.response.200.combined.fields.attacker_country`; object, optional)
      - `distinct_values` (`get_PirAllMatchAggregates.response.200.combined.fields.attacker_country.distinct_values`; integer, required, nullable) — Distinct values across the listed priorities, each counted once. Null when a priority has more distinct values than can be merged.
      - `distinct_values_truncated` (`get_PirAllMatchAggregates.response.200.combined.fields.attacker_country.distinct_values_truncated`; boolean, required)
    - `indicator` (`get_PirAllMatchAggregates.response.200.combined.fields.indicator`; object, optional)
      - `distinct_values` (`get_PirAllMatchAggregates.response.200.combined.fields.indicator.distinct_values`; integer, required, nullable) — Distinct values across the listed priorities, each counted once. Null when a priority has more distinct values than can be merged.
      - `distinct_values_truncated` (`get_PirAllMatchAggregates.response.200.combined.fields.indicator.distinct_values_truncated`; boolean, required)
    - `indicator_type` (`get_PirAllMatchAggregates.response.200.combined.fields.indicator_type`; object, optional)
      - `distinct_values` (`get_PirAllMatchAggregates.response.200.combined.fields.indicator_type.distinct_values`; integer, required, nullable) — Distinct values across the listed priorities, each counted once. Null when a priority has more distinct values than can be merged.
      - `distinct_values_truncated` (`get_PirAllMatchAggregates.response.200.combined.fields.indicator_type.distinct_values_truncated`; boolean, required)
    - `tags` (`get_PirAllMatchAggregates.response.200.combined.fields.tags`; object, optional)
      - `distinct_values` (`get_PirAllMatchAggregates.response.200.combined.fields.tags.distinct_values`; integer, required, nullable) — Distinct values across the listed priorities, each counted once. Null when a priority has more distinct values than can be merged.
      - `distinct_values_truncated` (`get_PirAllMatchAggregates.response.200.combined.fields.tags.distinct_values_truncated`; boolean, required)
    - `target_industry` (`get_PirAllMatchAggregates.response.200.combined.fields.target_industry`; object, optional)
      - `distinct_values` (`get_PirAllMatchAggregates.response.200.combined.fields.target_industry.distinct_values`; integer, required, nullable) — Distinct values across the listed priorities, each counted once. Null when a priority has more distinct values than can be merged.
      - `distinct_values_truncated` (`get_PirAllMatchAggregates.response.200.combined.fields.target_industry.distinct_values_truncated`; boolean, required)
  - `partial` (`get_PirAllMatchAggregates.response.200.combined.partial`; boolean, required) — True when a priority could not be counted, so the distinct values leave out its matches.
- `priorities` (`get_PirAllMatchAggregates.response.200.priorities`; array of object, required) — Each active priority's own counts, newest priority first. Counts are never summed.
  - `id` (`get_PirAllMatchAggregates.response.200.priorities.id`; string, required)
    - format: `uuid`
  - `pause_reason` (`get_PirAllMatchAggregates.response.200.priorities.pause_reason`; string, required, nullable)
  - `title` (`get_PirAllMatchAggregates.response.200.priorities.title`; string, required, nullable)
  - `error` (`get_PirAllMatchAggregates.response.200.priorities.error`; string, optional) — Set when this priority's matches could not be counted; it is left out of combined.
    - one of `"unavailable"`
  - `fields` (`get_PirAllMatchAggregates.response.200.priorities.fields`; object, optional)
    - `attacker` (`get_PirAllMatchAggregates.response.200.priorities.fields.attacker`; object, optional)
      - `buckets` (`get_PirAllMatchAggregates.response.200.priorities.fields.attacker.buckets`; array of object, required) — Top values, most matches first; ties in ascending value order.
        - `count` (`get_PirAllMatchAggregates.response.200.priorities.fields.attacker.buckets.count`; integer, required)
        - `value` (`get_PirAllMatchAggregates.response.200.priorities.fields.attacker.buckets.value`; string, required)
      - `distinct_values` (`get_PirAllMatchAggregates.response.200.priorities.fields.attacker.distinct_values`; integer, required) — Distinct values among counted matches.
      - `without_value` (`get_PirAllMatchAggregates.response.200.priorities.fields.attacker.without_value`; integer, required) — Counted matches with no value for this field.
    - `attacker_country` (`get_PirAllMatchAggregates.response.200.priorities.fields.attacker_country`; object, optional)
      - `buckets` (`get_PirAllMatchAggregates.response.200.priorities.fields.attacker_country.buckets`; array of object, required) — Top values, most matches first; ties in ascending value order.
        - `count` (`get_PirAllMatchAggregates.response.200.priorities.fields.attacker_country.buckets.count`; integer, required)
        - `value` (`get_PirAllMatchAggregates.response.200.priorities.fields.attacker_country.buckets.value`; string, required)
      - `distinct_values` (`get_PirAllMatchAggregates.response.200.priorities.fields.attacker_country.distinct_values`; integer, required) — Distinct values among counted matches.
      - `without_value` (`get_PirAllMatchAggregates.response.200.priorities.fields.attacker_country.without_value`; integer, required) — Counted matches with no value for this field.
    - `indicator` (`get_PirAllMatchAggregates.response.200.priorities.fields.indicator`; object, optional)
      - `buckets` (`get_PirAllMatchAggregates.response.200.priorities.fields.indicator.buckets`; array of object, required) — Top values, most matches first; ties in ascending value order.
        - `count` (`get_PirAllMatchAggregates.response.200.priorities.fields.indicator.buckets.count`; integer, required)
        - `value` (`get_PirAllMatchAggregates.response.200.priorities.fields.indicator.buckets.value`; string, required)
      - `distinct_values` (`get_PirAllMatchAggregates.response.200.priorities.fields.indicator.distinct_values`; integer, required) — Distinct values among counted matches.
      - `without_value` (`get_PirAllMatchAggregates.response.200.priorities.fields.indicator.without_value`; integer, required) — Counted matches with no value for this field.
    - `indicator_type` (`get_PirAllMatchAggregates.response.200.priorities.fields.indicator_type`; object, optional)
      - `buckets` (`get_PirAllMatchAggregates.response.200.priorities.fields.indicator_type.buckets`; array of object, required) — Top values, most matches first; ties in ascending value order.
        - `count` (`get_PirAllMatchAggregates.response.200.priorities.fields.indicator_type.buckets.count`; integer, required)
        - `value` (`get_PirAllMatchAggregates.response.200.priorities.fields.indicator_type.buckets.value`; string, required)
      - `distinct_values` (`get_PirAllMatchAggregates.response.200.priorities.fields.indicator_type.distinct_values`; integer, required) — Distinct values among counted matches.
      - `without_value` (`get_PirAllMatchAggregates.response.200.priorities.fields.indicator_type.without_value`; integer, required) — Counted matches with no value for this field.
    - `tags` (`get_PirAllMatchAggregates.response.200.priorities.fields.tags`; object, optional)
      - `buckets` (`get_PirAllMatchAggregates.response.200.priorities.fields.tags.buckets`; array of object, required) — Top values, most matches first; ties in ascending value order.
        - `count` (`get_PirAllMatchAggregates.response.200.priorities.fields.tags.buckets.count`; integer, required)
        - `value` (`get_PirAllMatchAggregates.response.200.priorities.fields.tags.buckets.value`; string, required)
      - `distinct_values` (`get_PirAllMatchAggregates.response.200.priorities.fields.tags.distinct_values`; integer, required) — Distinct values among counted matches.
      - `without_value` (`get_PirAllMatchAggregates.response.200.priorities.fields.tags.without_value`; integer, required) — Counted matches with no value for this field.
    - `target_industry` (`get_PirAllMatchAggregates.response.200.priorities.fields.target_industry`; object, optional)
      - `buckets` (`get_PirAllMatchAggregates.response.200.priorities.fields.target_industry.buckets`; array of object, required) — Top values, most matches first; ties in ascending value order.
        - `count` (`get_PirAllMatchAggregates.response.200.priorities.fields.target_industry.buckets.count`; integer, required)
        - `value` (`get_PirAllMatchAggregates.response.200.priorities.fields.target_industry.buckets.value`; string, required)
      - `distinct_values` (`get_PirAllMatchAggregates.response.200.priorities.fields.target_industry.distinct_values`; integer, required) — Distinct values among counted matches.
      - `without_value` (`get_PirAllMatchAggregates.response.200.priorities.fields.target_industry.without_value`; integer, required) — Counted matches with no value for this field.
  - `matches` (`get_PirAllMatchAggregates.response.200.priorities.matches`; object, optional)
    - `counted` (`get_PirAllMatchAggregates.response.200.priorities.matches.counted`; integer, required) — Matches whose fields are counted below.
    - `missing` (`get_PirAllMatchAggregates.response.200.priorities.matches.missing`; integer, required) — Matches whose event was already gone when its fields were copied; never counted.
    - `pending` (`get_PirAllMatchAggregates.response.200.priorities.matches.pending`; integer, required) — Matches whose fields are still being copied; not counted yet.
    - `total` (`get_PirAllMatchAggregates.response.200.priorities.matches.total`; integer, required) — Matches in readable datasets that pass the filters, like the feed's total_count.

### 400

Invalid query


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/matches/methods/aggregate-all/index.md
