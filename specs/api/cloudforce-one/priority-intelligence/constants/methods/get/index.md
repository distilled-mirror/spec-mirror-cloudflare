---
title: "Get PIR constants (methods, dimensions, and TLP values)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get PIR constants (methods, dimensions, and TLP values)

Path: API Reference › Cloudforce One › Priority Intelligence › Constants

`GET /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/constants`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/constants`

Requirements is the existing free-form PIR method. Interests is the experimental structured-interest method, evaluated independently from requirements.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_PirConstants.path.account_id`; string, required)
  - minLength: `1`

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence constants get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/constants \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

PIR constants

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/constants/methods/get/index.md
