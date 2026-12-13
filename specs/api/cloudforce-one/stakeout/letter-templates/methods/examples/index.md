---
title: "List example letter templates"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List example letter templates

Path: API Reference › Cloudforce One › Stakeout › Letter Templates

`GET /accounts/{account_id}/cloudforce-one/v2/brand-protection/letter/templates/examples`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/letter/templates/examples`

List system-provided example templates that can be used as starting points when creating custom templates. These templates cannot be used directly for letter generation.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `Intel Write`, `Intel Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_LetterTemplateExamples.path.account_id`; string, required)
  - minLength: `1`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/letter/templates/examples \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Example templates listed successfully

#### Example

```json
{
  "templates": [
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
  ]
}
```

- `templates` (`get_LetterTemplateExamples.response.200.templates`; array of object, required)
  - `body` (`get_LetterTemplateExamples.response.200.templates.body`; string, required)
  - `category` (`get_LetterTemplateExamples.response.200.templates.category`; string, required)
  - `createdAt` (`get_LetterTemplateExamples.response.200.templates.createdAt`; string, required, nullable)
  - `description` (`get_LetterTemplateExamples.response.200.templates.description`; string, required, nullable)
  - `id` (`get_LetterTemplateExamples.response.200.templates.id`; string, required)
  - `name` (`get_LetterTemplateExamples.response.200.templates.name`; string, required)
  - `source` (`get_LetterTemplateExamples.response.200.templates.source`; string, required)
    - one of `"system"`, `"user"`
  - `updatedAt` (`get_LetterTemplateExamples.response.200.templates.updatedAt`; string, required, nullable)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/letter-templates/methods/examples/index.md
