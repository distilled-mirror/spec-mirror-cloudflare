---
title: "List priority intelligence requirements for an account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List priority intelligence requirements for an account

Path: API Reference › Cloudforce One › Priority Intelligence

`GET /accounts/{account_id}/cloudforce-one/v2/priority-intelligence`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence`

Lists free-form Priority Intelligence Requirements for the account. Results are scoped to the authenticated account.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_PirList.path.account_id`; string, required)
  - minLength: `1`

## Query parameters

- `page` (`get_PirList.query.page`; integer, optional)
  - minimum: `1` · default: `1`
- `per_page` (`get_PirList.query.per_page`; integer, optional)
  - maximum: `100` · minimum: `1` · default: `20`

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of PIRs

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/methods/list/index.md
