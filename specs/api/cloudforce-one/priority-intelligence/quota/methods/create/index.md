---
title: "Get PIR quota for an account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get PIR quota for an account

Path: API Reference › Cloudforce One › Priority Intelligence › Quota

`POST /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/quota`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/quota`

Returns the account's PIR quota. `quota` and `remaining` count active PIRs against the entitlement limit; moving a PIR to draft or deleting it frees its slot. `total_quota` and `total_remaining` count every PIR, drafts included, against five times the limit. Anniversary dates are informational.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_PirQuota.path.account_id`; string, required)
  - minLength: `1`

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence quota create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/quota \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

PIR quota information

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/quota/methods/create/index.md
