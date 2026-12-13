---
title: "Undismiss a domain match"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Undismiss a domain match

Path: API Reference › Brand Protection › Queries

`POST /accounts/{account_id}/cloudforce-one/v2/brand-protection/queries/{query_id}/matches/{domain_id}/undismiss`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/queries/{query_id}/matches/{domain_id}/undismiss`

Removes the dismissed status from a matched domain for one domain query. Undismissing a domain in one query does not affect other queries. Get `domain_id` from List domain matches with `include_domain_id=true`. Undismissing a match that is not dismissed succeeds. If the query or match does not exist, the request fails with error code 404.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_UndismissMatch.path.account_id`; string, required)
  - minLength: `1`
- `query_id` (`post_UndismissMatch.path.query_id`; integer, required) — ID of the domain query that the match belongs to.
  - minimum: `0`
- `domain_id` (`post_UndismissMatch.path.domain_id`; integer, required) — ID of the matched domain, as returned in `domain_id` by List domain matches with `include_domain_id=true`.
  - minimum: `0`

## Code samples

### cf CLI

```cf
cf brand-protection queries undismiss <domain-id> \
    --query-id <query-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/queries/$QUERY_ID/matches/$DOMAIN_ID/undismiss \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Match undismissed successfully

#### Example

```json
{
  "result": {
    "dismissed": true,
    "domain_id": 0,
    "query_id": 0
  },
  "success": true
}
```

- `result` (`post_UndismissMatch.response.200.result`; object, required)
  - `dismissed` (`post_UndismissMatch.response.200.result.dismissed`; boolean, required)
  - `domain_id` (`post_UndismissMatch.response.200.result.domain_id`; integer, required)
  - `query_id` (`post_UndismissMatch.response.200.result.query_id`; integer, required)
- `success` (`post_UndismissMatch.response.200.success`; boolean, required)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/queries/methods/undismiss/index.md
