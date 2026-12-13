---
title: "List takedown notices"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List takedown notices

Path: API Reference › Cloudforce One › Stakeout › Takedown Notices

`GET /accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices`

List all takedown notices for the account.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `Intel Write`, `Intel Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TakedownNoticeList.path.account_id`; string, required)
  - minLength: `1`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/takedown-notices \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Takedown notices listed successfully

#### Example

```json
{
  "notices": [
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
  ]
}
```

- `notices` (`get_TakedownNoticeList.response.200.notices`; array of object, required)
  - `createdAt` (`get_TakedownNoticeList.response.200.notices.createdAt`; string, required, nullable)
  - `domain` (`get_TakedownNoticeList.response.200.notices.domain`; string, required)
  - `id` (`get_TakedownNoticeList.response.200.notices.id`; number, required)
  - `matchId` (`get_TakedownNoticeList.response.200.notices.matchId`; number, required, nullable)
  - `matchType` (`get_TakedownNoticeList.response.200.notices.matchType`; string, required, nullable)
    - one of `"logo"`, `"domain"`
  - `queryId` (`get_TakedownNoticeList.response.200.notices.queryId`; number, required, nullable)
  - `status` (`get_TakedownNoticeList.response.200.notices.status`; string, required)
    - one of `"draft"`, `"sent"`, `"resolved"`, `"expired"`
  - `updatedAt` (`get_TakedownNoticeList.response.200.notices.updatedAt`; string, required, nullable)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/takedown-notices/methods/list/index.md
