---
title: "List account interests for PIR Option 2"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List account interests for PIR Option 2

Path: API Reference › Cloudforce One › Priority Intelligence › Interests

`GET /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/interests`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/interests`

Lists structured account interests for Priority Intelligence Option 2. Filter by enabled state and paginate results.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_PirInterestList.path.account_id`; string, required) — Account ID
  - minLength: `1`

## Query parameters

- `page` (`get_PirInterestList.query.page`; integer, optional)
  - minimum: `1` · default: `1`
- `per_page` (`get_PirInterestList.query.per_page`; integer, optional)
  - maximum: `100` · minimum: `1` · default: `20`
- `enabled` (`get_PirInterestList.query.enabled`; string, optional)
  - one of `"true"`, `"false"`

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence interests list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/interests \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Interest list

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/interests/methods/list/index.md
