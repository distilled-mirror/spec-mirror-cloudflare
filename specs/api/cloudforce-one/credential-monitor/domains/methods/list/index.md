---
title: "List monitored domains"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List monitored domains

Path: API Reference › Cloudforce One › Credential Monitor › Domains

`GET /accounts/{account_id}/cloudforce-one/v2/credential-monitor/domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/credential-monitor/domains`

List all domains registered for credential monitoring.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_DomainList.path.account_id`; string, required) — Account ID

## Query parameters

- `page` (`get_DomainList.query.page`; integer, optional) — Page number
  - minimum: `0` · default: `1`
- `per_page` (`get_DomainList.query.per_page`; integer, optional) — Items per page
  - maximum: `100` · minimum: `0` · default: `100`

## Code samples

### cf CLI

```cf
cf cloudforce-one credential-monitor domains list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/credential-monitor/domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of monitored domains

#### Example

```json
{
  "result": [
    {
      "created_at": "string",
      "domain": "string",
      "id": 0
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `result` (`get_DomainList.response.200.result`; array of object, required)
  - `created_at` (`get_DomainList.response.200.result.created_at`; string, required)
  - `domain` (`get_DomainList.response.200.result.domain`; string, required)
  - `id` (`get_DomainList.response.200.result.id`; integer, required)
    - minimum: `0`
- `result_info` (`get_DomainList.response.200.result_info`; object, required)
  - `count` (`get_DomainList.response.200.result_info.count`; number, required)
  - `page` (`get_DomainList.response.200.result_info.page`; number, required)
  - `per_page` (`get_DomainList.response.200.result_info.per_page`; number, required)
  - `total_count` (`get_DomainList.response.200.result_info.total_count`; number, required)
- `success` (`get_DomainList.response.200.success`; boolean, required)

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

- `errors` (`get_DomainList.response.400.errors`; array of object, required)
  - `message` (`get_DomainList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_DomainList.response.400.result`; object, required)
- `success` (`get_DomainList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/credential-monitor/domains/methods/list/index.md
