---
title: "Delete domain query"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete domain query

Path: API Reference › Cloudforce One › Stakeout › Domain Queries

`DELETE /accounts/{account_id}/cloudforce-one/v2/brand-protection/domain/queries/{query_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/domain/queries/{query_id}`

Deletes a saved domain query. The query stops matching new domains and generating alerts, and its matches can no longer be listed. If the query does not exist in this account or was already deleted, the request fails with error code 404.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_DeleteDomainQuery.path.account_id`; string, required)
  - minLength: `1`
- `query_id` (`delete_DeleteDomainQuery.path.query_id`; string, required) — ID of the domain query.
  - minLength: `1`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/domain/queries/$QUERY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Domain query deleted successfully

#### Example

```json
{
  "message": "string",
  "success": true
}
```

- `message` (`delete_DeleteDomainQuery.response.200.message`; string, required)
- `success` (`delete_DeleteDomainQuery.response.200.success`; boolean, required)

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/stakeout/domain-queries/methods/delete/index.md
