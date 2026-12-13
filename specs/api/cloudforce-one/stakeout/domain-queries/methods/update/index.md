---
title: "Update domain query"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update domain query

Path: API Reference › Cloudforce One › Stakeout › Domain Queries

`PATCH /accounts/{account_id}/cloudforce-one/v2/brand-protection/domain/queries/{query_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/domain/queries/{query_id}`

Replaces a saved domain query's tag and patterns. `tag` and `string_matches` are required, and the patterns you send replace the existing ones, so include every pattern you want to keep. Changing the patterns starts a new set of matches for the query: matches listed before the change are no longer returned, and newly observed domains that match the new patterns are listed. Sending the same patterns in any order (for example, to change only `tag`) keeps the existing matches. If the new patterns are identical to a set already used in this account, such as the query's earlier patterns, matches already found for that set are listed as well. Omitting both `scan_matches` and its alias `scan` resets scanning to `false`. If both are supplied, `scan_matches` takes precedence. When edit-triggered lookback is enabled for the account and the patterns change, the match list usually refreshes within seconds (if that refresh fails, the scheduled query sync updates it later) and, unless `search_lookback` is `false`, domains observed in the last 7 days are also searched for the new patterns. New matches from that search can take several minutes or longer to appear. Edit-triggered lookback is being rolled out gradually. `min_time` and `max_time` are ignored on update. If the query does not exist in this account, the request fails with error code 404.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_UpdateDomainQuery.path.account_id`; string, required)
  - minLength: `1`
- `query_id` (`patch_UpdateDomainQuery.path.query_id`; string, required) — ID of the domain query.
  - minLength: `1`

## Request body

- `string_matches` (`patch_UpdateDomainQuery.string_matches`; array of object, required) — Patterns to match against domain names, 1 to 100 per query. Each `pattern` is a brand name or keyword of up to 200 characters. Matching also catches close variants such as typos and look-alike characters; patterns are not regular expressions. On update, this list replaces the query's existing patterns.
  - `pattern` (`patch_UpdateDomainQuery.string_matches.pattern`; string, required)
    - maxLength: `200` · minLength: `1`
- `tag` (`patch_UpdateDomainQuery.tag`; string, required) — Name of the query. Must be unique among the account's domain queries.
  - minLength: `1`
- `max_time` (`patch_UpdateDomainQuery.max_time`; string, optional) — Not currently used. Accepted and ignored.
- `min_time` (`patch_UpdateDomainQuery.min_time`; string, optional) — Not currently used. Accepted and ignored.
- `scan` (`patch_UpdateDomainQuery.scan`; boolean, optional) — Alias for `scan_matches`. If both are set, `scan_matches` takes precedence.
- `scan_matches` (`patch_UpdateDomainQuery.scan_matches`; boolean, optional)
- `search_lookback` (`patch_UpdateDomainQuery.search_lookback`; boolean, optional) — Search domains observed in the last 7 days for matches. On create, applies when `true`. On update, when edit-triggered lookback is enabled for the account, applies only when the patterns change and only to the lookback itself; the match list still refreshes independently. Edit-triggered lookback is being rolled out gradually. Defaults to `true`.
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
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/domain/queries/$QUERY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"string_matches":[{"pattern":"<pattern>"}],"tag":"<tag>"}'
```

## Responses

### 200

Domain query updated successfully

#### Example

```json
{
  "message": "string",
  "query_id": 0,
  "success": true
}
```

- `message` (`patch_UpdateDomainQuery.response.200.message`; string, required)
- `success` (`patch_UpdateDomainQuery.response.200.success`; boolean, required)
- `query_id` (`patch_UpdateDomainQuery.response.200.query_id`; integer, optional) — ID of the created or updated domain query.

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/domain-queries/methods/update/index.md
