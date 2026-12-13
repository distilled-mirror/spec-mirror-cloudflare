---
title: "Bulk dismiss or undismiss matches"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Bulk dismiss or undismiss matches

Path: API Reference › Brand Protection › Matches

`POST /accounts/{account_id}/cloudforce-one/v2/brand-protection/domain/matches/bulk-dismiss`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/domain/matches/bulk-dismiss`

Dismisses or undismisses up to 100 domain matches in one request and returns a result for each item. Send `matches` as (`query_id`, `domain_id`) pairs to change each match for one query. The legacy `match_ids` format is still accepted, but it changes each match for every query that shares it; prefer `matches`.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_BulkDismissMatches.path.account_id`; string, required)
  - minLength: `1`

## Request body

- `action` (`post_BulkDismissMatches.action`; string, required) — `dismiss` to dismiss the matches, or `undismiss` to restore them.
  - one of `"dismiss"`, `"undismiss"`
- `match_ids` (`post_BulkDismissMatches.match_ids`; array of integer, optional) — Legacy format; prefer `matches`. Match IDs to update. Each ID changes the match for every query that shares it, not just one query. 1 to 100 items; duplicate IDs are rejected.
  - minimum: `0`
- `matches` (`post_BulkDismissMatches.matches`; array of object, optional) — Matches to update, as (`query_id`, `domain_id`) pairs. Each pair changes the match for that query only. 1 to 100 items; duplicate pairs are rejected. Send only one format. If both are supplied, `match_ids` takes precedence and `matches` is ignored.
  - `domain_id` (`post_BulkDismissMatches.matches.domain_id`; integer, required) — ID of the matched domain, as returned in `domain_id` by List domain matches with `include_domain_id=true`.
    - minimum: `0`
  - `query_id` (`post_BulkDismissMatches.matches.query_id`; integer, required) — ID of the domain query.
    - minimum: `0`

## Example request

```json
{
  "action": "dismiss",
  "match_ids": [
    0
  ],
  "matches": [
    {
      "domain_id": 0,
      "query_id": 0
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf brand-protection matches bulk-dismiss \
    --action <action>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/domain/matches/bulk-dismiss \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action":"dismiss"}'
```

## Responses

### 200

Bulk dismiss/undismiss results

#### Example

```json
{
  "result": {
    "results": [
      {
        "domain_id": 0,
        "error": "string",
        "query_id": 0,
        "success": true
      }
    ]
  },
  "success": true
}
```

Every option has:

- `success` (`<option>.success`; boolean, required)

Any of the following, each adding:

- `object` (`post_BulkDismissMatches.response.200.1`)
  - `result` (`post_BulkDismissMatches.response.200.1.result`; object, required)
    - `results` (`post_BulkDismissMatches.response.200.1.result.results`; array of object, required)
      - `domain_id` (`post_BulkDismissMatches.response.200.1.result.results.domain_id`; integer, required)
      - `query_id` (`post_BulkDismissMatches.response.200.1.result.results.query_id`; integer, required)
      - `success` (`post_BulkDismissMatches.response.200.1.result.results.success`; boolean, required) — Whether this item succeeded. Items already in the requested state succeed.
      - `error` (`post_BulkDismissMatches.response.200.1.result.results.error`; string, optional) — Why this item failed, such as `Query not found` or `Match not found`.
- `object` (`post_BulkDismissMatches.response.200.2`)
  - `result` (`post_BulkDismissMatches.response.200.2.result`; object, required)
    - `results` (`post_BulkDismissMatches.response.200.2.result.results`; array of object, required)
      - `match_id` (`post_BulkDismissMatches.response.200.2.result.results.match_id`; integer, required)
      - `success` (`post_BulkDismissMatches.response.200.2.result.results.success`; boolean, required)
      - `error` (`post_BulkDismissMatches.response.200.2.result.results.error`; string, optional)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/matches/methods/bulk-dismiss/index.md
