---
title: "Create letter template"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create letter template

Path: API Reference › Cloudforce One › Stakeout › Letter Templates

`POST /accounts/{account_id}/cloudforce-one/v2/brand-protection/letter/templates`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/letter/templates`

Create a new user-defined takedown letter template

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_LetterTemplateCreate.path.account_id`; string, required)
  - minLength: `1`

## Request body

- `body` (`post_LetterTemplateCreate.body`; string, required)
  - minLength: `1`
- `category` (`post_LetterTemplateCreate.category`; string, required)
  - maxLength: `100` · minLength: `1`
- `name` (`post_LetterTemplateCreate.name`; string, required)
  - maxLength: `255` · minLength: `1`
- `description` (`post_LetterTemplateCreate.description`; string, optional)
  - maxLength: `1000`

## Example request

```json
{
  "body": "string",
  "category": "string",
  "description": "string",
  "name": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/letter/templates \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"body":"<body>","category":"<category>","name":"<name>"}'
```

## Responses

### 200

Template created successfully

#### Example

```json
{
  "body": "string",
  "category": "string",
  "createdAt": "string",
  "description": "string",
  "id": "string",
  "name": "string",
  "source": "system",
  "updatedAt": "string"
}
```

- `body` (`post_LetterTemplateCreate.response.200.body`; string, required)
- `category` (`post_LetterTemplateCreate.response.200.category`; string, required)
- `createdAt` (`post_LetterTemplateCreate.response.200.createdAt`; string, required, nullable)
- `description` (`post_LetterTemplateCreate.response.200.description`; string, required, nullable)
- `id` (`post_LetterTemplateCreate.response.200.id`; string, required)
- `name` (`post_LetterTemplateCreate.response.200.name`; string, required)
- `source` (`post_LetterTemplateCreate.response.200.source`; string, required)
  - one of `"system"`, `"user"`
- `updatedAt` (`post_LetterTemplateCreate.response.200.updatedAt`; string, required, nullable)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/letter-templates/methods/create/index.md
