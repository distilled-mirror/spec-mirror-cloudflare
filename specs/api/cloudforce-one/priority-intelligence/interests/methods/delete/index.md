---
title: "Delete an account interest for PIR Option 2"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an account interest for PIR Option 2

Path: API Reference › Cloudforce One › Priority Intelligence › Interests

`DELETE /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/interests/{interest_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/interests/{interest_id}`

Deletes a structured account interest so later Priority Intelligence Option 2 evaluations no longer include it.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_PirInterestDelete.path.account_id`; string, required) — Account ID
  - minLength: `1`
- `interest_id` (`delete_PirInterestDelete.path.interest_id`; string, required) — Interest UUID
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence interests delete <interest-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/interests/$INTEREST_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Interest deleted

### 404

Interest not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/interests/methods/delete/index.md
