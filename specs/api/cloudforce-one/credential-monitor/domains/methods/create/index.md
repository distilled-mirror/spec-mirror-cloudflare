---
title: "Create monitored domain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create monitored domain

Path: API Reference › Cloudforce One › Credential Monitor › Domains

`POST /accounts/{account_id}/cloudforce-one/v2/credential-monitor/domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/credential-monitor/domains`

Register a domain for credential monitoring.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_DomainCreate.path.account_id`; string, required) — Account ID

## Request body

- `domain` (`post_DomainCreate.domain`; string, required) — Domain to monitor (e.g. my-company.com)

## Example request

```json
{
  "domain": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one credential-monitor domains create \
    --domain <domain>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/credential-monitor/domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"domain":"<domain>"}'
```

## Responses

### 201

Domain registered successfully

#### Example

```json
{
  "result": {
    "domain": "string",
    "id": 0
  },
  "success": true
}
```

- `result` (`post_DomainCreate.response.201.result`; object, required)
  - `domain` (`post_DomainCreate.response.201.result.domain`; string, required)
  - `id` (`post_DomainCreate.response.201.result.id`; integer, required)
    - minimum: `0`
- `success` (`post_DomainCreate.response.201.success`; boolean, required)

### 400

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

- `errors` (`post_DomainCreate.response.400.errors`; array of object, required)
  - `message` (`post_DomainCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_DomainCreate.response.400.result`; object, required)
- `success` (`post_DomainCreate.response.400.success`; boolean, required)

### 409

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

- `errors` (`post_DomainCreate.response.409.errors`; array of object, required)
  - `message` (`post_DomainCreate.response.409.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_DomainCreate.response.409.result`; object, required)
- `success` (`post_DomainCreate.response.409.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/credential-monitor/domains/methods/create/index.md
