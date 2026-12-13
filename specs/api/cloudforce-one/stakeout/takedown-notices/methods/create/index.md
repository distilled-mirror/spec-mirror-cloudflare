---
title: "Create takedown notice"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create takedown notice

Path: API Reference › Cloudforce One › Stakeout › Takedown Notices

`POST /accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices`

Create a new takedown notice for a domain suspected of trademark infringement.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_TakedownNoticeCreate.path.account_id`; string, required)
  - minLength: `1`

## Request body

- `domain` (`post_TakedownNoticeCreate.domain`; string, required)
  - maxLength: `253` · minLength: `1`
- `matchId` (`post_TakedownNoticeCreate.matchId`; integer, optional)
  - minimum: `0`
- `matchType` (`post_TakedownNoticeCreate.matchType`; string, optional)
  - one of `"logo"`, `"domain"`
- `queryId` (`post_TakedownNoticeCreate.queryId`; integer, optional)
  - minimum: `0`
- `status` (`post_TakedownNoticeCreate.status`; string, optional)
  - one of `"draft"`, `"sent"`, `"resolved"`, `"expired"` · default: `"draft"`

## Example request

```json
{
  "domain": "string",
  "matchId": 0,
  "matchType": "logo",
  "queryId": 0,
  "status": "draft"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/takedown-notices \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"domain":"<domain>"}'
```

## Responses

### 200

Takedown notice created successfully

#### Example

```json
{
  "createdAt": "string",
  "domain": "string",
  "id": 0,
  "matchId": 0,
  "matchType": "logo",
  "queryId": 0,
  "status": "draft",
  "updatedAt": "string"
}
```

- `createdAt` (`post_TakedownNoticeCreate.response.200.createdAt`; string, required, nullable)
- `domain` (`post_TakedownNoticeCreate.response.200.domain`; string, required)
- `id` (`post_TakedownNoticeCreate.response.200.id`; number, required)
- `matchId` (`post_TakedownNoticeCreate.response.200.matchId`; number, required, nullable)
- `matchType` (`post_TakedownNoticeCreate.response.200.matchType`; string, required, nullable)
  - one of `"logo"`, `"domain"`
- `queryId` (`post_TakedownNoticeCreate.response.200.queryId`; number, required, nullable)
- `status` (`post_TakedownNoticeCreate.response.200.status`; string, required)
  - one of `"draft"`, `"sent"`, `"resolved"`, `"expired"`
- `updatedAt` (`post_TakedownNoticeCreate.response.200.updatedAt`; string, required, nullable)

### 409

A takedown notice already exists for this domain


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/takedown-notices/methods/create/index.md
