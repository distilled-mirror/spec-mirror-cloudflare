---
title: "List log files"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List log files

Path: API Reference › Logs › List

`GET /accounts/{account_id}/logs/list`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/logs/list`

Lists R2 objects containing logs matching the provided query parameters.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Logs Write`, `Logs Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`logpull-list-log-files.path.account_id`; string, required) — Cloudflare account ID (32-character hex string).
  - pattern: `^[0-9a-f]{32}$` · example: `"991fff3d2f1084b343f5a84db801fea8"`

## Query parameters

- `start` (`logpull-list-log-files.query.start`; string, required) — Start time in RFC3339 format.
  - format: `date-time` · example: `"2022-06-06T16:00:00Z"`
- `end` (`logpull-list-log-files.query.end`; string, required) — End time in RFC3339 format.
  - format: `date-time` · example: `"2022-06-06T16:00:00Z"`
- `bucket` (`logpull-list-log-files.query.bucket`; string, required) — R2 bucket name.
  - example: `"cloudflare-logs"`
- `prefix` (`logpull-list-log-files.query.prefix`; string, optional) — R2 bucket prefix logs are stored under.
  - example: `"http_requests/example.com/{DATE}"`
- `limit` (`logpull-list-log-files.query.limit`; integer, optional) — Maximum number of results to return.
  - maximum: `1000` · minimum: `1` · example: `1000`

## Header parameters

- `R2-Access-Key-Id` (`logpull-list-log-files.header.R2-Access-Key-Id`; string, required)
  - example: `"29a92f1a6e6887d79f3401a41"`
- `R2-Secret-Access-Key` (`logpull-list-log-files.header.R2-Secret-Access-Key`; string, required)
  - example: `"869b6e19534a6715ab69a07d76492d673f8134d"`

## Code samples

### cf CLI

```cf
cf logs list get \
    --start <start> \
    --end <end> \
    --bucket <bucket> \
    --r2-access-key-id <r2-access-key-id> \
    --r2-secret-access-key <r2-secret-access-key>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/logs/list \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H "R2-Access-Key-Id: $R2_ACCESS_KEY_ID" \
    -H "R2-Secret-Access-Key: $R2_SECRET_ACCESS_KEY" \
    --url-query "start=$START" \
    --url-query "end=$END" \
    --url-query "bucket=$BUCKET"
```

## Responses

### 200

List of keys matching query.

#### Example

```json
{
  "errors": [
    "string"
  ],
  "messages": [
    "string"
  ],
  "result": {
    "keys": [
      "http_requests/20220501/20220501T000000Z_20220501T000130Z_921f59f6.log.gz",
      "http_requests/20220501/20220501T000000Z_20220501T000130Z_921f59f6.log.gz"
    ]
  },
  "success": true
}
```

- `errors` (`logpull-list-log-files.response.200.errors`; array of string, optional)
- `messages` (`logpull-list-log-files.response.200.messages`; array of string, optional)
- `result` (`logpull-list-log-files.response.200.result`; object, optional)
  - `keys` (`logpull-list-log-files.response.200.result.keys`; array of string, optional) — Array of object keys containing logs that match the query.
    - example: `["http_requests/20220501/20220501T000000Z_20220501T000130Z_921f59f6.log.gz","http_requests/20220501/20220501T000000Z_20220501T000130Z_921f59f6.log.gz"]`
- `success` (`logpull-list-log-files.response.200.success`; boolean, optional)

### 400

Error message detailing issue with request.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "start must be before end"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "success": false
}
```

- `errors` (`logpull-list-log-files.response.400.errors`; array of object, optional)
  - `code` (`logpull-list-log-files.response.400.errors.code`; number, optional)
  - `message` (`logpull-list-log-files.response.400.errors.message`; string, optional)
    - example: `"start must be before end"`
- `messages` (`logpull-list-log-files.response.400.messages`; array of string, optional)
- `result` (`logpull-list-log-files.response.400.result`; object, optional, nullable)
- `success` (`logpull-list-log-files.response.400.success`; boolean, optional)
  - example: `false`

### 401

Authentication credentials are missing or invalid.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "Unable to access bucket with the provided credentials."
    }
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "success": false
}
```

- `errors` (`logpull-list-log-files.response.401.errors`; array of object, optional)
  - `code` (`logpull-list-log-files.response.401.errors.code`; number, optional)
  - `message` (`logpull-list-log-files.response.401.errors.message`; string, optional)
    - example: `"Unable to access bucket with the provided credentials."`
- `messages` (`logpull-list-log-files.response.401.messages`; array of string, optional)
- `result` (`logpull-list-log-files.response.401.result`; object, optional, nullable)
- `success` (`logpull-list-log-files.response.401.success`; boolean, optional)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logs/list/methods/get/index.md
