---
title: "Create domain query"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create domain query

Path: API Reference › Cloudforce One › Stakeout › Domain Queries

`POST /accounts/{account_id}/cloudforce-one/v2/brand-protection/domain/queries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/domain/queries`

Creates a saved domain query that matches domain names against your brand patterns. The tag must be unique among the account's domain queries. By default, the new query also searches domains observed in the last 7 days (see `search_lookback`). Creation fails when the account has reached its Brand Protection query limit, which counts domain and logo queries together.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_InsertDomainQuery.path.account_id`; string, required)
  - minLength: `1`

## Request body

- `string_matches` (`post_InsertDomainQuery.string_matches`; array of object, required) — Patterns to match against domain names, 1 to 100 per query. Each `pattern` is a brand name or keyword of up to 200 characters. Matching also catches close variants such as typos and look-alike characters; patterns are not regular expressions. On update, this list replaces the query's existing patterns.
  - `pattern` (`post_InsertDomainQuery.string_matches.pattern`; string, required)
    - maxLength: `200` · minLength: `1`
- `tag` (`post_InsertDomainQuery.tag`; string, required) — Name of the query. Must be unique among the account's domain queries.
  - minLength: `1`
- `max_time` (`post_InsertDomainQuery.max_time`; string, optional) — Not currently used. Accepted and ignored.
- `min_time` (`post_InsertDomainQuery.min_time`; string, optional) — Not currently used. Accepted and ignored.
- `scan` (`post_InsertDomainQuery.scan`; boolean, optional) — Alias for `scan_matches`. If both are set, `scan_matches` takes precedence.
- `scan_matches` (`post_InsertDomainQuery.scan_matches`; boolean, optional)
- `search_lookback` (`post_InsertDomainQuery.search_lookback`; boolean, optional) — Search domains observed in the last 7 days for matches. On create, applies when `true`. On update, when edit-triggered lookback is enabled for the account, applies only when the patterns change and only to the lookback itself; the match list still refreshes independently. Edit-triggered lookback is being rolled out gradually. Defaults to `true`.
  - default: `true`

## Example request

```json
{
  "max_time": "string",
  "min_time": "string",
  "scan": true,
  "scan_matches": true,
  "search_lookback": true,
  "string_matches": [
    {
      "pattern": "string"
    }
  ],
  "tag": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/domain/queries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"string_matches":[{"pattern":"<pattern>"}],"tag":"<tag>"}'
```

## Responses

### 200

Query inserted successfully

#### Example

```json
{
  "message": "string",
  "query_id": 0,
  "success": true
}
```

- `message` (`post_InsertDomainQuery.response.200.message`; string, required)
- `success` (`post_InsertDomainQuery.response.200.success`; boolean, required)
- `query_id` (`post_InsertDomainQuery.response.200.query_id`; integer, optional) — ID of the created or updated domain query.

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/domain-queries/methods/create/index.md
