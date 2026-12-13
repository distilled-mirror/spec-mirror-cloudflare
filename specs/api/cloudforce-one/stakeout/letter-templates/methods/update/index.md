---
title: "Update letter template"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update letter template

Path: API Reference › Cloudforce One › Stakeout › Letter Templates

`PUT /accounts/{account_id}/cloudforce-one/v2/brand-protection/letter/templates/{template_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/letter/templates/{template_id}`

Update a user-defined takedown letter template. System templates cannot be modified.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`put_LetterTemplateUpdate.path.account_id`; string, required)
  - minLength: `1`
- `template_id` (`put_LetterTemplateUpdate.path.template_id`; string, required)
  - minLength: `1`

## Request body

- `body` (`put_LetterTemplateUpdate.body`; string, optional)
  - minLength: `1`
- `category` (`put_LetterTemplateUpdate.category`; string, optional)
  - maxLength: `100` · minLength: `1`
- `description` (`put_LetterTemplateUpdate.description`; string, optional, nullable)
  - maxLength: `1000`
- `name` (`put_LetterTemplateUpdate.name`; string, optional)
  - maxLength: `255` · minLength: `1`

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
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/letter/templates/$TEMPLATE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Template updated successfully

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

- `body` (`put_LetterTemplateUpdate.response.200.body`; string, required)
- `category` (`put_LetterTemplateUpdate.response.200.category`; string, required)
- `createdAt` (`put_LetterTemplateUpdate.response.200.createdAt`; string, required, nullable)
- `description` (`put_LetterTemplateUpdate.response.200.description`; string, required, nullable)
- `id` (`put_LetterTemplateUpdate.response.200.id`; string, required)
- `name` (`put_LetterTemplateUpdate.response.200.name`; string, required)
- `source` (`put_LetterTemplateUpdate.response.200.source`; string, required)
  - one of `"system"`, `"user"`
- `updatedAt` (`put_LetterTemplateUpdate.response.200.updatedAt`; string, required, nullable)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/letter-templates/methods/update/index.md
