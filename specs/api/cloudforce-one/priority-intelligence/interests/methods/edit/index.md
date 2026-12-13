---
title: "Update an account interest for PIR Option 2"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an account interest for PIR Option 2

Path: API Reference › Cloudforce One › Priority Intelligence › Interests

`PATCH /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/interests/{interest_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/interests/{interest_id}`

Updates a structured account interest used by Priority Intelligence Option 2 evaluations. Changing the value re-resolves the interest against the current catalog.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_PirInterestUpdate.path.account_id`; string, required) — Account ID
  - minLength: `1`
- `interest_id` (`patch_PirInterestUpdate.path.interest_id`; string, required) — Interest UUID
  - format: `uuid`

## Request body

- `enabled` (`patch_PirInterestUpdate.enabled`; boolean, optional)
- `value` (`patch_PirInterestUpdate.value`; string, optional)
  - maxLength: `255` · minLength: `1`

## Example request

```json
{
  "enabled": true,
  "value": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence interests edit <interest-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/interests/$INTEREST_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Interest updated

### 404

Interest not found

### 409

Interest already exists


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/interests/methods/edit/index.md
