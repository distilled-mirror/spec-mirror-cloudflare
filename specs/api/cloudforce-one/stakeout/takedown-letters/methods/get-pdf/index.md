---
title: "Download takedown letter PDF"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Download takedown letter PDF

Path: API Reference › Cloudforce One › Stakeout › Takedown Letters

`GET /accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/{notice_id}/letters/{letter_id}/pdf`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/takedown-notices/{notice_id}/letters/{letter_id}/pdf`

Download the PDF for a stored takedown letter. If no PDF exists yet, it is generated from the stored letter text and cached for future downloads.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `Intel Write`, `Intel Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TakedownLetterPdfGet.path.account_id`; string, required)
  - minLength: `1`
- `notice_id` (`get_TakedownLetterPdfGet.path.notice_id`; integer, required)
  - minimum: `0`
- `letter_id` (`get_TakedownLetterPdfGet.path.letter_id`; integer, required)
  - minimum: `0`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/takedown-notices/$NOTICE_ID/letters/$LETTER_ID/pdf \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Takedown letter PDF downloaded successfully

#### Example

```text
string
```

#### Body (application/pdf)

Type: `string`

- format: `binary`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/takedown-letters/methods/get-pdf/index.md
