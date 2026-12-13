---
title: "Delete the organization profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete the organization profile

Path: API Reference › Cloudforce One › Priority Intelligence › Profile

`DELETE /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/profile`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/profile`

Deletes the account's organization profile. Succeeds when the account has no profile.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_PirProfileDelete.path.account_id`; string, required)
  - minLength: `1`

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence profile delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/profile \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Organization profile deleted

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/profile/methods/delete/index.md
