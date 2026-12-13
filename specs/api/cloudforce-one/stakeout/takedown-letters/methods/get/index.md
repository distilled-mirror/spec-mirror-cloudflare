---
title: "Get takedown letter"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get takedown letter

Path: API Reference › Cloudforce One › Stakeout › Takedown Letters

`GET /accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/{notice_id}/letters/{letter_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/{notice_id}/letters/{letter_id}`

Get a specific takedown letter by ID, including the rendered text.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `Intel Write`, `Intel Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TakedownLetterGet.path.account_id`; string, required)
  - minLength: `1`
- `notice_id` (`get_TakedownLetterGet.path.notice_id`; integer, required)
  - minimum: `0`
- `letter_id` (`get_TakedownLetterGet.path.letter_id`; integer, required)
  - minimum: `0`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/takedown-notices/$NOTICE_ID/letters/$LETTER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Takedown letter retrieved successfully

#### Example

```json
{
  "createdAt": "string",
  "id": 0,
  "letterText": "string",
  "letterType": "string",
  "takedownNoticeId": 0,
  "templateId": "string"
}
```

- `createdAt` (`get_TakedownLetterGet.response.200.createdAt`; string, required, nullable)
- `id` (`get_TakedownLetterGet.response.200.id`; number, required)
- `letterText` (`get_TakedownLetterGet.response.200.letterText`; string, required)
- `letterType` (`get_TakedownLetterGet.response.200.letterType`; string, required)
- `takedownNoticeId` (`get_TakedownLetterGet.response.200.takedownNoticeId`; number, required)
- `templateId` (`get_TakedownLetterGet.response.200.templateId`; string, required)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/takedown-letters/methods/get/index.md
