---
title: "Generate takedown letter"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Generate takedown letter

Path: API Reference › Cloudforce One › Stakeout › Takedown Letters

`POST /accounts/{account_id}/cloudforce-one/v2/brand-protection/letter/generate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/letter/generate`

Generate a takedown letter from a template. Returns V4 JSON for text format or a PDF binary for pdf format.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_LetterGenerate.path.account_id`; string, required)
  - minLength: `1`

## Request body

- `fields` (`post_LetterGenerate.fields`; object, required)
  - `discoveryDate` (`post_LetterGenerate.fields.discoveryDate`; string, optional)
    - pattern: `^\d{4}-\d{2}-\d{2}$`
  - `domain` (`post_LetterGenerate.fields.domain`; string, optional)
    - maxLength: `500`
  - `generationDate` (`post_LetterGenerate.fields.generationDate`; string, optional)
    - pattern: `^\d{4}-\d{2}-\d{2}$`
  - `jurisdiction` (`post_LetterGenerate.fields.jurisdiction`; string, optional)
    - maxLength: `500`
  - `registrantEmail` (`post_LetterGenerate.fields.registrantEmail`; string, optional)
    - maxLength: `500`
  - `registrar` (`post_LetterGenerate.fields.registrar`; string, optional)
    - maxLength: `500`
  - `registrarEmail` (`post_LetterGenerate.fields.registrarEmail`; string, optional)
    - maxLength: `500`
  - `resolutionByDate` (`post_LetterGenerate.fields.resolutionByDate`; string, optional)
    - pattern: `^\d{4}-\d{2}-\d{2}$`
  - `senderCompany` (`post_LetterGenerate.fields.senderCompany`; string, optional)
    - maxLength: `500`
  - `senderEmail` (`post_LetterGenerate.fields.senderEmail`; string, optional)
    - maxLength: `500`
  - `senderName` (`post_LetterGenerate.fields.senderName`; string, optional)
    - maxLength: `500`
  - `senderTitle` (`post_LetterGenerate.fields.senderTitle`; string, optional)
    - maxLength: `500`
  - `trademarkName` (`post_LetterGenerate.fields.trademarkName`; string, optional)
    - maxLength: `500`
  - `trademarkNumber` (`post_LetterGenerate.fields.trademarkNumber`; string, optional)
    - maxLength: `500`
  - `trademarkOwner` (`post_LetterGenerate.fields.trademarkOwner`; string, optional)
    - maxLength: `500`
- `templateId` (`post_LetterGenerate.templateId`; string, required)
  - minLength: `1`
- `createNotice` (`post_LetterGenerate.createNotice`; boolean, optional)
  - default: `false`
- `format` (`post_LetterGenerate.format`; string, optional)
  - one of `"text"`, `"pdf"` · default: `"text"`
- `noticeParams` (`post_LetterGenerate.noticeParams`; object, optional)
  - `domain` (`post_LetterGenerate.noticeParams.domain`; string, required)
    - maxLength: `253` · minLength: `1`
  - `queryId` (`post_LetterGenerate.noticeParams.queryId`; integer, optional)
    - minimum: `0`
  - `status` (`post_LetterGenerate.noticeParams.status`; string, optional)
    - one of `"draft"`, `"sent"`, `"resolved"`, `"expired"` · default: `"sent"`

## Example request

```json
{
  "createNotice": false,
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
  "format": "text",
  "noticeParams": {
    "domain": "string",
    "queryId": 0,
    "status": "draft"
  },
  "templateId": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/letter/generate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"fields":{},"templateId":"<templateId>"}'
```

## Responses

### 200

Letter generated successfully. When format=text, returns V4 JSON with { result: { letter: string } }. When format=pdf, returns binary with Content-Type: application/pdf.

#### Body (application/json)

- `letter` (`post_LetterGenerate.response.200.letter`; string, required)
- `letterId` (`post_LetterGenerate.response.200.letterId`; integer, optional)
  - minimum: `0`
- `notice` (`post_LetterGenerate.response.200.notice`; object, optional)
  - `createdAt` (`post_LetterGenerate.response.200.notice.createdAt`; string, required, nullable)
  - `domain` (`post_LetterGenerate.response.200.notice.domain`; string, required)
  - `id` (`post_LetterGenerate.response.200.notice.id`; number, required)
  - `matchId` (`post_LetterGenerate.response.200.notice.matchId`; number, required, nullable)
  - `matchType` (`post_LetterGenerate.response.200.notice.matchType`; string, required, nullable)
    - one of `"logo"`, `"domain"`
  - `queryId` (`post_LetterGenerate.response.200.notice.queryId`; number, required, nullable)
  - `status` (`post_LetterGenerate.response.200.notice.status`; string, required)
    - one of `"draft"`, `"sent"`, `"resolved"`, `"expired"`
  - `updatedAt` (`post_LetterGenerate.response.200.notice.updatedAt`; string, required, nullable)

##### Example

```json
{
  "letter": "string",
  "letterId": 0,
  "notice": {
    "createdAt": "string",
    "domain": "string",
    "id": 0,
    "matchId": 0,
    "matchType": "logo",
    "queryId": 0,
    "status": "draft",
    "updatedAt": "string"
  }
}
```

#### Body (application/pdf)

Type: `string`

- format: `binary`

##### Example

```text
string
```

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/takedown-letters/methods/generate/index.md
