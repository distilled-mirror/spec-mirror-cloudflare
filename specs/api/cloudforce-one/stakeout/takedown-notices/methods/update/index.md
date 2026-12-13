---
title: "Update takedown notice"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update takedown notice

Path: API Reference › Cloudforce One › Stakeout › Takedown Notices

`PUT /accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/{notice_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/{notice_id}`

Update a takedown notice (e.g. change status to sent, resolved, etc.).

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`put_TakedownNoticeUpdate.path.account_id`; string, required)
  - minLength: `1`
- `notice_id` (`put_TakedownNoticeUpdate.path.notice_id`; integer, required)
  - minimum: `0`

## Request body

- `domain` (`put_TakedownNoticeUpdate.domain`; string, optional)
  - maxLength: `253` · minLength: `1`
- `matchId` (`put_TakedownNoticeUpdate.matchId`; integer, optional, nullable)
  - minimum: `0`
- `matchType` (`put_TakedownNoticeUpdate.matchType`; string, optional, nullable)
  - one of `"logo"`, `"domain"`
- `queryId` (`put_TakedownNoticeUpdate.queryId`; integer, optional, nullable)
  - minimum: `0`
- `status` (`put_TakedownNoticeUpdate.status`; string, optional)
  - one of `"draft"`, `"sent"`, `"resolved"`, `"expired"`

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
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/takedown-notices/$NOTICE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Takedown notice updated successfully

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

- `createdAt` (`put_TakedownNoticeUpdate.response.200.createdAt`; string, required, nullable)
- `domain` (`put_TakedownNoticeUpdate.response.200.domain`; string, required)
- `id` (`put_TakedownNoticeUpdate.response.200.id`; number, required)
- `matchId` (`put_TakedownNoticeUpdate.response.200.matchId`; number, required, nullable)
- `matchType` (`put_TakedownNoticeUpdate.response.200.matchType`; string, required, nullable)
  - one of `"logo"`, `"domain"`
- `queryId` (`put_TakedownNoticeUpdate.response.200.queryId`; number, required, nullable)
- `status` (`put_TakedownNoticeUpdate.response.200.status`; string, required)
  - one of `"draft"`, `"sent"`, `"resolved"`, `"expired"`
- `updatedAt` (`put_TakedownNoticeUpdate.response.200.updatedAt`; string, required, nullable)

### 409

A takedown notice already exists for the target domain


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/takedown-notices/methods/update/index.md
