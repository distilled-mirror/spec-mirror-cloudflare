---
title: "Get letter template"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get letter template

Path: API Reference › Cloudforce One › Stakeout › Letter Templates

`GET /accounts/{account_id}/cloudforce-one/v2/brand-protection/letter/templates/{template_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/letter/templates/{template_id}`

Get a specific user-defined takedown letter template by ID. System example templates are available via the /templates/examples endpoint.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `Intel Write`, `Intel Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_LetterTemplateGet.path.account_id`; string, required)
  - minLength: `1`
- `template_id` (`get_LetterTemplateGet.path.template_id`; string, required)
  - minLength: `1`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/letter/templates/$TEMPLATE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Template retrieved successfully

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

- `body` (`get_LetterTemplateGet.response.200.body`; string, required)
- `category` (`get_LetterTemplateGet.response.200.category`; string, required)
- `createdAt` (`get_LetterTemplateGet.response.200.createdAt`; string, required, nullable)
- `description` (`get_LetterTemplateGet.response.200.description`; string, required, nullable)
- `id` (`get_LetterTemplateGet.response.200.id`; string, required)
- `name` (`get_LetterTemplateGet.response.200.name`; string, required)
- `source` (`get_LetterTemplateGet.response.200.source`; string, required)
  - one of `"system"`, `"user"`
- `updatedAt` (`get_LetterTemplateGet.response.200.updatedAt`; string, required, nullable)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/letter-templates/methods/get/index.md
