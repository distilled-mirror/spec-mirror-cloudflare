---
title: "Count a priority intelligence requirement's matched events"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Count a priority intelligence requirement's matched events

Path: API Reference › Cloudforce One › Priority Intelligence › Matches

`GET /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/{priority_id}/matches/aggregate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/{priority_id}/matches/aggregate`

Counts the PIR's matches by tag, attacker, attacker country, target industry, primary indicator, or indicator type: the top values, the number of distinct values, and the matches without a value. Covers the same matches as the matches list, in datasets the account can read now. Tags are grouped case-insensitively and shown with their most common spelling; an event counts once for each of its tags. `indicator` is the first indicator each event was created with. Field values are copied when an event matches; matches still being copied are reported in `matches.pending` and not counted, and matches whose event was already gone when its fields were copied in `matches.missing`. Counts keep the copied values, so an event deleted later stays counted. Requires the Threat Events entitlement.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_PirMatchAggregates.path.account_id`; string, required)
  - minLength: `1`
- `priority_id` (`get_PirMatchAggregates.path.priority_id`; string, required)
  - format: `uuid`

## Query parameters

- `aggregate_by` (`get_PirMatchAggregates.query.aggregate_by`; string, required) — Comma-separated fields to count: tags, attacker, attacker_country, target_industry, indicator, indicator_type. `indicator` is each event's primary indicator, the first one it was created with.
  - maxLength: `200` · minLength: `1`
- `limit` (`get_PirMatchAggregates.query.limit`; integer, optional) — Top values returned per field.
  - maximum: `100` · minimum: `1` · default: `10`
- `since` (`get_PirMatchAggregates.query.since`; string, optional) — Only matches first matched at or after this ISO 8601 time.
  - format: `date-time`
- `triage_state` (`get_PirMatchAggregates.query.triage_state`; string, optional) — Only matches in this triage state.
  - one of `"new"`, `"relevant"`, `"not_relevant"`
- `include_backfill` (`get_PirMatchAggregates.query.include_backfill`; string, optional) — Include matches from the 30 days before activation. Defaults to true.
  - one of `"true"`, `"false"` · default: `"true"`

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence matches aggregate <priority-id> \
    --aggregate-by <aggregate-by>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/$PRIORITY_ID/matches/aggregate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "aggregate_by=$AGGREGATE_BY"
```

## Responses

### 200

Match counts per requested field

#### Example

```json
{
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
  "matches": {
    "counted": 0,
    "missing": 0,
    "pending": 0,
    "total": 0
  }
}
```

- `fields` (`get_PirMatchAggregates.response.200.fields`; object, required) — One entry per requested field. For `tags`, a match counts once for each of its tags, so tag counts can add up to more than `matches.counted`.
  - `attacker` (`get_PirMatchAggregates.response.200.fields.attacker`; object, optional)
    - `buckets` (`get_PirMatchAggregates.response.200.fields.attacker.buckets`; array of object, required) — Top values, most matches first; ties in ascending value order.
      - `count` (`get_PirMatchAggregates.response.200.fields.attacker.buckets.count`; integer, required)
      - `value` (`get_PirMatchAggregates.response.200.fields.attacker.buckets.value`; string, required)
    - `distinct_values` (`get_PirMatchAggregates.response.200.fields.attacker.distinct_values`; integer, required) — Distinct values among counted matches.
    - `without_value` (`get_PirMatchAggregates.response.200.fields.attacker.without_value`; integer, required) — Counted matches with no value for this field.
  - `attacker_country` (`get_PirMatchAggregates.response.200.fields.attacker_country`; object, optional)
    - `buckets` (`get_PirMatchAggregates.response.200.fields.attacker_country.buckets`; array of object, required) — Top values, most matches first; ties in ascending value order.
      - `count` (`get_PirMatchAggregates.response.200.fields.attacker_country.buckets.count`; integer, required)
      - `value` (`get_PirMatchAggregates.response.200.fields.attacker_country.buckets.value`; string, required)
    - `distinct_values` (`get_PirMatchAggregates.response.200.fields.attacker_country.distinct_values`; integer, required) — Distinct values among counted matches.
    - `without_value` (`get_PirMatchAggregates.response.200.fields.attacker_country.without_value`; integer, required) — Counted matches with no value for this field.
  - `indicator` (`get_PirMatchAggregates.response.200.fields.indicator`; object, optional)
    - `buckets` (`get_PirMatchAggregates.response.200.fields.indicator.buckets`; array of object, required) — Top values, most matches first; ties in ascending value order.
      - `count` (`get_PirMatchAggregates.response.200.fields.indicator.buckets.count`; integer, required)
      - `value` (`get_PirMatchAggregates.response.200.fields.indicator.buckets.value`; string, required)
    - `distinct_values` (`get_PirMatchAggregates.response.200.fields.indicator.distinct_values`; integer, required) — Distinct values among counted matches.
    - `without_value` (`get_PirMatchAggregates.response.200.fields.indicator.without_value`; integer, required) — Counted matches with no value for this field.
  - `indicator_type` (`get_PirMatchAggregates.response.200.fields.indicator_type`; object, optional)
    - `buckets` (`get_PirMatchAggregates.response.200.fields.indicator_type.buckets`; array of object, required) — Top values, most matches first; ties in ascending value order.
      - `count` (`get_PirMatchAggregates.response.200.fields.indicator_type.buckets.count`; integer, required)
      - `value` (`get_PirMatchAggregates.response.200.fields.indicator_type.buckets.value`; string, required)
    - `distinct_values` (`get_PirMatchAggregates.response.200.fields.indicator_type.distinct_values`; integer, required) — Distinct values among counted matches.
    - `without_value` (`get_PirMatchAggregates.response.200.fields.indicator_type.without_value`; integer, required) — Counted matches with no value for this field.
  - `tags` (`get_PirMatchAggregates.response.200.fields.tags`; object, optional)
    - `buckets` (`get_PirMatchAggregates.response.200.fields.tags.buckets`; array of object, required) — Top values, most matches first; ties in ascending value order.
      - `count` (`get_PirMatchAggregates.response.200.fields.tags.buckets.count`; integer, required)
      - `value` (`get_PirMatchAggregates.response.200.fields.tags.buckets.value`; string, required)
    - `distinct_values` (`get_PirMatchAggregates.response.200.fields.tags.distinct_values`; integer, required) — Distinct values among counted matches.
    - `without_value` (`get_PirMatchAggregates.response.200.fields.tags.without_value`; integer, required) — Counted matches with no value for this field.
  - `target_industry` (`get_PirMatchAggregates.response.200.fields.target_industry`; object, optional)
    - `buckets` (`get_PirMatchAggregates.response.200.fields.target_industry.buckets`; array of object, required) — Top values, most matches first; ties in ascending value order.
      - `count` (`get_PirMatchAggregates.response.200.fields.target_industry.buckets.count`; integer, required)
      - `value` (`get_PirMatchAggregates.response.200.fields.target_industry.buckets.value`; string, required)
    - `distinct_values` (`get_PirMatchAggregates.response.200.fields.target_industry.distinct_values`; integer, required) — Distinct values among counted matches.
    - `without_value` (`get_PirMatchAggregates.response.200.fields.target_industry.without_value`; integer, required) — Counted matches with no value for this field.
- `matches` (`get_PirMatchAggregates.response.200.matches`; object, required)
  - `counted` (`get_PirMatchAggregates.response.200.matches.counted`; integer, required) — Matches whose fields are counted below.
  - `missing` (`get_PirMatchAggregates.response.200.matches.missing`; integer, required) — Matches whose event was already gone when its fields were copied; never counted.
  - `pending` (`get_PirMatchAggregates.response.200.matches.pending`; integer, required) — Matches whose fields are still being copied; not counted yet.
  - `total` (`get_PirMatchAggregates.response.200.matches.total`; integer, required) — Matches in readable datasets that pass the filters, like the feed's total_count.

### 400

Invalid query

### 404

PIR not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/matches/methods/aggregate/index.md
