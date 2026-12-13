---
title: "Delete monitored domain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete monitored domain

Path: API Reference › Cloudforce One › Credential Monitor › Domains

`DELETE /accounts/{account_id}/cloudforce-one/v2/credential-monitor/domains/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/credential-monitor/domains/{id}`

Remove a domain from credential monitoring.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete_DomainDelete.path.account_id`; string, required) — Account ID
- `id` (`delete_DomainDelete.path.id`; integer, required) — Domain ID
  - minimum: `0`

## Code samples

### cf CLI

```cf
cf cloudforce-one credential-monitor domains delete <id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/credential-monitor/domains/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Domain deleted successfully

#### Example

```json
{
  "result": {
    "deleted": true,
    "domain": "string",
    "id": 0
  },
  "success": true
}
```

- `result` (`delete_DomainDelete.response.200.result`; object, required)
  - `deleted` (`delete_DomainDelete.response.200.result.deleted`; boolean, required)
    - one of `true`
  - `domain` (`delete_DomainDelete.response.200.result.domain`; string, required)
  - `id` (`delete_DomainDelete.response.200.result.id`; integer, required)
    - minimum: `0`
- `success` (`delete_DomainDelete.response.200.success`; boolean, required)

### 404

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`delete_DomainDelete.response.404.errors`; array of object, required)
  - `message` (`delete_DomainDelete.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`delete_DomainDelete.response.404.result`; object, required)
- `success` (`delete_DomainDelete.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/credential-monitor/domains/methods/delete/index.md
