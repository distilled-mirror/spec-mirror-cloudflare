---
title: "Delete a priority intelligence requirement"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a priority intelligence requirement

Path: API Reference › Cloudforce One › Priority Intelligence

`DELETE /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/{priority_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/{priority_id}`

Soft-deletes a PIR. The PIR will no longer count against quota.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_PirDelete.path.account_id`; string, required)
  - minLength: `1`
- `priority_id` (`delete_PirDelete.path.priority_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence delete <priority-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/$PRIORITY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

PIR deleted successfully

### 404

PIR not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/methods/delete/index.md
