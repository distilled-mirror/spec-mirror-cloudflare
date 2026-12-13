---
title: "Get total query count"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get total query count

Path: API Reference › Brand Protection

`GET /accounts/{account_id}/cloudforce-one/v2/brand-protection/total-queries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/total-queries`

Returns the number of saved domain and logo queries in the account. This is the count checked against the account's Brand Protection query limit.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `Intel Write`, `Intel Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TotalQueries.path.account_id`; string, required)
  - minLength: `1`

## Code samples

### cf CLI

```cf
cf brand-protection url-info
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/total-queries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successfully retrieved total query count

#### Example

```json
[
  {
    "total_queries": 0
  }
]
```

- `total_queries` (`get_TotalQueries.response.200.total_queries`; integer, required) — Number of saved domain and logo queries in the account.
  - minimum: `0`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/methods/url-info/index.md
