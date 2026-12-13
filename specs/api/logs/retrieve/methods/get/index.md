---
title: "Retrieve logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieve logs

Path: API Reference › Logs › Retrieve

`GET /accounts/{account_id}/logs/retrieve`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/logs/retrieve`

Returns logs stored in R2 that match the provided query parameters.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Logs Write`, `Logs Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`logpull-retrieve-logs.path.account_id`; string, required) — Cloudflare account ID (32-character hex string).
  - pattern: `^[0-9a-f]{32}$` · example: `"991fff3d2f1084b343f5a84db801fea8"`

## Query parameters

- `start` (`logpull-retrieve-logs.query.start`; string, required) — Start time in RFC3339 format.
  - format: `date-time` · example: `"2022-06-06T16:00:00Z"`
- `end` (`logpull-retrieve-logs.query.end`; string, required) — End time in RFC3339 format.
  - format: `date-time` · example: `"2022-06-06T16:00:00Z"`
- `bucket` (`logpull-retrieve-logs.query.bucket`; string, required) — R2 bucket name.
  - example: `"cloudflare-logs"`
- `prefix` (`logpull-retrieve-logs.query.prefix`; string, optional) — R2 bucket prefix logs are stored under.
  - example: `"http_requests/example.com/{DATE}"`

## Header parameters

- `R2-Access-Key-Id` (`logpull-retrieve-logs.header.R2-Access-Key-Id`; string, required)
  - example: `"29a92f1a6e6887d79f3401a41"`
- `R2-Secret-Access-Key` (`logpull-retrieve-logs.header.R2-Secret-Access-Key`; string, required)
  - example: `"869b6e19534a6715ab69a07d76492d673f8134d"`

## Code samples

### cf CLI

```cf
cf logs retrieve get \
    --start <start> \
    --end <end> \
    --bucket <bucket> \
    --r2-access-key-id <r2-access-key-id> \
    --r2-secret-access-key <r2-secret-access-key>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/logs/retrieve \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H "R2-Access-Key-Id: $R2_ACCESS_KEY_ID" \
    -H "R2-Secret-Access-Key: $R2_SECRET_ACCESS_KEY" \
    --url-query "start=$START" \
    --url-query "end=$END" \
    --url-query "bucket=$BUCKET"
```

## Responses

### 200

Newline-delimited JSON logs.

#### Example

```json
"{\"ClientIP\":\"1.1.1.1\",\"ClientRequestHost\":\"example.com\",\"ClientRequestMethod\":\"GET\",\"ClientRequestURI\":\"/\",\"EdgeEndTimestamp\":\"2022-05-11T09:59:42Z\",\"EdgeResponseBytes\":363,\"EdgeResponseStatus\":200,\"EdgeStartTimestamp\":\"2022-05-11T09:59:42Z\",\"RayID\":\"709a103c4cefe918\"}\n{\"ClientIP\":\"1.1.1.1\",\"ClientRequestHost\":\"example.com\",\"ClientRequestMethod\":\"GET\",\"ClientRequestURI\":\"/\",\"EdgeEndTimestamp\":\"2022-05-11T10:00:05Z\",\"EdgeResponseBytes\":368,\"EdgeResponseStatus\":200,\"EdgeStartTimestamp\":\"2022-05-11T10:00:05Z\",\"RayID\":\"709a10ccce7240c9\"}\n"
```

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

- `errors` (`logpull-retrieve-logs.response.400.errors`; array of object, optional)
  - `code` (`logpull-retrieve-logs.response.400.errors.code`; number, optional)
  - `message` (`logpull-retrieve-logs.response.400.errors.message`; string, optional)
    - example: `"start must be before end"`
- `messages` (`logpull-retrieve-logs.response.400.messages`; array of string, optional)
- `result` (`logpull-retrieve-logs.response.400.result`; object, optional, nullable)
- `success` (`logpull-retrieve-logs.response.400.success`; boolean, optional)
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

- `errors` (`logpull-retrieve-logs.response.401.errors`; array of object, optional)
  - `code` (`logpull-retrieve-logs.response.401.errors.code`; number, optional)
  - `message` (`logpull-retrieve-logs.response.401.errors.message`; string, optional)
    - example: `"Unable to access bucket with the provided credentials."`
- `messages` (`logpull-retrieve-logs.response.401.messages`; array of string, optional)
- `result` (`logpull-retrieve-logs.response.401.result`; object, optional, nullable)
- `success` (`logpull-retrieve-logs.response.401.success`; boolean, optional)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logs/retrieve/methods/get/index.md
