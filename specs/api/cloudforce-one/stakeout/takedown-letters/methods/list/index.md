---
title: "List takedown letters"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List takedown letters

Path: API Reference › Cloudforce One › Stakeout › Takedown Letters

`GET /accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/{notice_id}/letters`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/{notice_id}/letters`

List all letters for a specific takedown notice.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `Intel Write`, `Intel Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TakedownLetterList.path.account_id`; string, required)
  - minLength: `1`
- `notice_id` (`get_TakedownLetterList.path.notice_id`; integer, required)
  - minimum: `0`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/takedown-notices/$NOTICE_ID/letters \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Takedown letters listed successfully

#### Example

```json
{
  "letters": [
    {
      "createdAt": "string",
      "id": 0,
      "letterType": "string",
      "takedownNoticeId": 0,
      "templateId": "string"
    }
  ]
}
```

- `letters` (`get_TakedownLetterList.response.200.letters`; array of object, required)
  - `createdAt` (`get_TakedownLetterList.response.200.letters.createdAt`; string, required, nullable)
  - `id` (`get_TakedownLetterList.response.200.letters.id`; number, required)
  - `letterType` (`get_TakedownLetterList.response.200.letters.letterType`; string, required)
  - `takedownNoticeId` (`get_TakedownLetterList.response.200.letters.takedownNoticeId`; number, required)
  - `templateId` (`get_TakedownLetterList.response.200.letters.templateId`; string, required)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/takedown-letters/methods/list/index.md
