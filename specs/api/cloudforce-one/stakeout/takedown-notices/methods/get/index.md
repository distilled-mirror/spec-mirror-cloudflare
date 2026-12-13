---
title: "Get takedown notice"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get takedown notice

Path: API Reference › Cloudforce One › Stakeout › Takedown Notices

`GET /accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/{notice_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/{notice_id}`

Get a specific takedown notice by ID.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `Intel Write`, `Intel Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TakedownNoticeGet.path.account_id`; string, required)
  - minLength: `1`
- `notice_id` (`get_TakedownNoticeGet.path.notice_id`; integer, required)
  - minimum: `0`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/takedown-notices/$NOTICE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Takedown notice retrieved successfully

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

- `createdAt` (`get_TakedownNoticeGet.response.200.createdAt`; string, required, nullable)
- `domain` (`get_TakedownNoticeGet.response.200.domain`; string, required)
- `id` (`get_TakedownNoticeGet.response.200.id`; number, required)
- `matchId` (`get_TakedownNoticeGet.response.200.matchId`; number, required, nullable)
- `matchType` (`get_TakedownNoticeGet.response.200.matchType`; string, required, nullable)
  - one of `"logo"`, `"domain"`
- `queryId` (`get_TakedownNoticeGet.response.200.queryId`; number, required, nullable)
- `status` (`get_TakedownNoticeGet.response.200.status`; string, required)
  - one of `"draft"`, `"sent"`, `"resolved"`, `"expired"`
- `updatedAt` (`get_TakedownNoticeGet.response.200.updatedAt`; string, required, nullable)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/takedown-notices/methods/get/index.md
