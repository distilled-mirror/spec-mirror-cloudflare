---
title: "List credential matches"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List credential matches

Path: API Reference › Cloudforce One › Credential Monitor › Matches

`GET /accounts/{account_id}/cloudforce-one/v2/credential-monitor/matches`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/credential-monitor/matches`

Get credential matches for the account's monitored domains.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_MatchList.path.account_id`; string, required) — Account ID

## Query parameters

- `domain` (`get_MatchList.query.domain`; string, optional) — Filter by domain (exact match)
- `username` (`get_MatchList.query.username`; string, optional) — Filter by username (partial match)
- `page` (`get_MatchList.query.page`; integer, optional) — Page number
  - minimum: `0` · default: `1`
- `per_page` (`get_MatchList.query.per_page`; integer, optional) — Items per page
  - maximum: `1000` · minimum: `0` · default: `100`

## Code samples

### cf CLI

```cf
cf cloudforce-one credential-monitor matches list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/credential-monitor/matches \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of credential matches

#### Example

```json
{
  "result": [
    {
      "domain": "string",
      "id": 0,
      "matched_at": "string",
      "username": "string"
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

- `result` (`get_MatchList.response.200.result`; array of object, required)
  - `domain` (`get_MatchList.response.200.result.domain`; string, required)
  - `id` (`get_MatchList.response.200.result.id`; integer, required)
    - minimum: `0`
  - `matched_at` (`get_MatchList.response.200.result.matched_at`; string, required)
  - `username` (`get_MatchList.response.200.result.username`; string, required)
- `result_info` (`get_MatchList.response.200.result_info`; object, required)
  - `count` (`get_MatchList.response.200.result_info.count`; integer, required)
  - `page` (`get_MatchList.response.200.result_info.page`; integer, required)
  - `per_page` (`get_MatchList.response.200.result_info.per_page`; integer, required)
  - `total_count` (`get_MatchList.response.200.result_info.total_count`; integer, required)
- `success` (`get_MatchList.response.200.success`; boolean, required)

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

- `errors` (`get_MatchList.response.400.errors`; array of object, required)
  - `message` (`get_MatchList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_MatchList.response.400.result`; object, required)
- `success` (`get_MatchList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/credential-monitor/matches/methods/list/index.md
