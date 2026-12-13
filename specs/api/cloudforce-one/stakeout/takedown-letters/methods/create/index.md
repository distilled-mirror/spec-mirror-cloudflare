---
title: "Create takedown letter"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create takedown letter

Path: API Reference › Cloudforce One › Stakeout › Takedown Letters

`POST /accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/{notice_id}/letters`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/{notice_id}/letters`

Generate a takedown letter for a notice and persist the rendered text. The PDF is generated lazily on download.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_TakedownLetterCreate.path.account_id`; string, required)
  - minLength: `1`
- `notice_id` (`post_TakedownLetterCreate.path.notice_id`; integer, required)
  - minimum: `0`

## Request body

- `fields` (`post_TakedownLetterCreate.fields`; object, required)
  - `discoveryDate` (`post_TakedownLetterCreate.fields.discoveryDate`; string, optional)
    - pattern: `^\d{4}-\d{2}-\d{2}$`
  - `domain` (`post_TakedownLetterCreate.fields.domain`; string, optional)
    - maxLength: `500`
  - `generationDate` (`post_TakedownLetterCreate.fields.generationDate`; string, optional)
    - pattern: `^\d{4}-\d{2}-\d{2}$`
  - `jurisdiction` (`post_TakedownLetterCreate.fields.jurisdiction`; string, optional)
    - maxLength: `500`
  - `registrantEmail` (`post_TakedownLetterCreate.fields.registrantEmail`; string, optional)
    - maxLength: `500`
  - `registrar` (`post_TakedownLetterCreate.fields.registrar`; string, optional)
    - maxLength: `500`
  - `registrarEmail` (`post_TakedownLetterCreate.fields.registrarEmail`; string, optional)
    - maxLength: `500`
  - `resolutionByDate` (`post_TakedownLetterCreate.fields.resolutionByDate`; string, optional)
    - pattern: `^\d{4}-\d{2}-\d{2}$`
  - `senderCompany` (`post_TakedownLetterCreate.fields.senderCompany`; string, optional)
    - maxLength: `500`
  - `senderEmail` (`post_TakedownLetterCreate.fields.senderEmail`; string, optional)
    - maxLength: `500`
  - `senderName` (`post_TakedownLetterCreate.fields.senderName`; string, optional)
    - maxLength: `500`
  - `senderTitle` (`post_TakedownLetterCreate.fields.senderTitle`; string, optional)
    - maxLength: `500`
  - `trademarkName` (`post_TakedownLetterCreate.fields.trademarkName`; string, optional)
    - maxLength: `500`
  - `trademarkNumber` (`post_TakedownLetterCreate.fields.trademarkNumber`; string, optional)
    - maxLength: `500`
  - `trademarkOwner` (`post_TakedownLetterCreate.fields.trademarkOwner`; string, optional)
    - maxLength: `500`
- `templateId` (`post_TakedownLetterCreate.templateId`; string, required)
  - minLength: `1`

## Example request

```json
{
  "fields": {
    "discoveryDate": "string",
    "domain": "string",
    "generationDate": "string",
    "jurisdiction": "string",
    "registrantEmail": "string",
    "registrar": "string",
    "registrarEmail": "string",
    "resolutionByDate": "string",
    "senderCompany": "string",
    "senderEmail": "string",
    "senderName": "string",
    "senderTitle": "string",
    "trademarkName": "string",
    "trademarkNumber": "string",
    "trademarkOwner": "string"
  },
  "templateId": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/takedown-notices/$NOTICE_ID/letters \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"fields":{},"templateId":"<templateId>"}'
```

## Responses

### 200

Takedown letter created successfully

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

- `createdAt` (`post_TakedownLetterCreate.response.200.createdAt`; string, required, nullable)
- `id` (`post_TakedownLetterCreate.response.200.id`; number, required)
- `letterText` (`post_TakedownLetterCreate.response.200.letterText`; string, required)
- `letterType` (`post_TakedownLetterCreate.response.200.letterType`; string, required)
- `takedownNoticeId` (`post_TakedownLetterCreate.response.200.takedownNoticeId`; number, required)
- `templateId` (`post_TakedownLetterCreate.response.200.templateId`; string, required)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/takedown-letters/methods/create/index.md
