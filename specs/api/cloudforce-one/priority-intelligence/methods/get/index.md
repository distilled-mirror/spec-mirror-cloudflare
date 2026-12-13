---
title: "Get a priority intelligence requirement by ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a priority intelligence requirement by ID

Path: API Reference › Cloudforce One › Priority Intelligence

`GET /accounts/{account_id}/cloudforce-one/v2/priority-intelligence/{priority_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/priority-intelligence/{priority_id}`

Returns a single Priority Intelligence Requirement for the authenticated account. For a structured PIR, `resolved` has its current generated requirement and event query, which follow later topic and profile changes.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_PirGet.path.account_id`; string, required)
  - minLength: `1`
- `priority_id` (`get_PirGet.path.priority_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one priority-intelligence get <priority-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/priority-intelligence/$PRIORITY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

PIR details

### 404

PIR not found


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/priority-intelligence/methods/get/index.md
