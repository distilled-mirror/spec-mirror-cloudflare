---
title: "Lookup takedown notices by domains"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Lookup takedown notices by domains

Path: API Reference › Cloudforce One › Stakeout › Takedown Notices

`POST /accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/lookup`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/lookup`

Bulk lookup of takedown notices by domain names. Returns an array of { domain, queryId, notice } entries (notice is null when no match exists). Supports optional queryId or queryIds to scope lookups per query. Uses POST to avoid URL length limits when looking up many domains. This endpoint is read-only. Domains are normalized (trimmed, lowercased) and deduplicated.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_TakedownNoticeLookup.path.account_id`; string, required)
  - minLength: `1`

## Request body

- `domains` (`post_TakedownNoticeLookup.domains`; array of string, required)
  - maxLength: `253` · minLength: `1`
- `queryId` (`post_TakedownNoticeLookup.queryId`; integer, optional)
  - minimum: `0`
- `queryIds` (`post_TakedownNoticeLookup.queryIds`; array of integer, optional)
  - minimum: `0`

## Example request

```json
{
  "domains": [
    "string"
  ],
  "queryId": 0,
  "queryIds": [
    0
  ]
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/takedown-notices/lookup \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"domains":["<value>"]}'
```

## Responses

### 200

Takedown notice lookup results

#### Example

```json
{
  "notices": [
    {
      "domain": "string",
      "notice": {
        "createdAt": "string",
        "domain": "string",
        "id": 0,
        "matchId": 0,
        "matchType": "logo",
        "queryId": 0,
        "status": "draft",
        "updatedAt": "string"
      },
      "queryId": 0
    }
  ]
}
```

- `notices` (`post_TakedownNoticeLookup.response.200.notices`; array of object, required)
  - `domain` (`post_TakedownNoticeLookup.response.200.notices.domain`; string, required)
  - `notice` (`post_TakedownNoticeLookup.response.200.notices.notice`; object, required, nullable)
    - `createdAt` (`post_TakedownNoticeLookup.response.200.notices.notice.createdAt`; string, required, nullable)
    - `domain` (`post_TakedownNoticeLookup.response.200.notices.notice.domain`; string, required)
    - `id` (`post_TakedownNoticeLookup.response.200.notices.notice.id`; number, required)
    - `matchId` (`post_TakedownNoticeLookup.response.200.notices.notice.matchId`; number, required, nullable)
    - `matchType` (`post_TakedownNoticeLookup.response.200.notices.notice.matchType`; string, required, nullable)
      - one of `"logo"`, `"domain"`
    - `queryId` (`post_TakedownNoticeLookup.response.200.notices.notice.queryId`; number, required, nullable)
    - `status` (`post_TakedownNoticeLookup.response.200.notices.notice.status`; string, required)
      - one of `"draft"`, `"sent"`, `"resolved"`, `"expired"`
    - `updatedAt` (`post_TakedownNoticeLookup.response.200.notices.notice.updatedAt`; string, required, nullable)
  - `queryId` (`post_TakedownNoticeLookup.response.200.notices.queryId`; number, required, nullable)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/takedown-notices/methods/lookup/index.md
