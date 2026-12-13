---
title: "Delete letter template"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete letter template

Path: API Reference › Cloudforce One › Stakeout › Letter Templates

`DELETE /accounts/{account_id}/cloudforce-one/v2/brand-protection/letter/templates/{template_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/letter/templates/{template_id}`

Delete a user-defined takedown letter template. System templates cannot be deleted.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_LetterTemplateDelete.path.account_id`; string, required)
  - minLength: `1`
- `template_id` (`delete_LetterTemplateDelete.path.template_id`; string, required)
  - minLength: `1`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/letter/templates/$TEMPLATE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Template deleted successfully

#### Example

```json
{
  "message": "string",
  "success": true
}
```

- `message` (`delete_LetterTemplateDelete.response.200.message`; string, required)
- `success` (`delete_LetterTemplateDelete.response.200.success`; boolean, required)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/letter-templates/methods/delete/index.md
