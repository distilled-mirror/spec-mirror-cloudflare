---
title: "Create a Network Quality Test authorization token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a Network Quality Test authorization token

Path: API Reference › Network Quality › Tokens

`POST /accounts/{account_id}/networkquality/token`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/networkquality/token`

Issues an authorization token for a Network Quality Test client.

Accepted token permissions (at least one required): `Network Quality Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`network-quality-create-authorization-token.path.account_id`; string, required) — Cloudflare account identifier.
  - pattern: `^[0-9a-f]{32}$` · example: `"0123456789abcdef0123456789abcdef"`

## Request body

_Required._

- `bytes` (`network-quality-create-authorization-token.bytes`; integer, required) — Customer-defined byte budget signed into the token for downstream enforcement and billing
  - maximum: `34359738368` · minimum: `0` · example: `1000000000`
- `eyeball_id` (`network-quality-create-authorization-token.eyeball_id`; string, required)
  - pattern: `^[A-Za-z0-9_.:-]{8,128}$` · example: `"eyeball-7f3a"`
- `source_ips` (`network-quality-create-authorization-token.source_ips`; array\<any of\>, optional)
  - default: `[]` · example: `["203.0.113.42","2001:db8::/32"]`
  - any of the following: `string`, `string`, `string`, `string`

## Example request

```json
{
  "bytes": 1000000000,
  "eyeball_id": "eyeball-7f3a",
  "source_ips": [
    "203.0.113.42",
    "2001:db8::/32"
  ]
}
```

## Code samples

### cf CLI

```cf
cf network-quality tokens create \
    --bytes <bytes> \
    --eyeball-id <eyeball-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/networkquality/token \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"bytes":1000000000,"eyeball_id":"eyeball-7f3a"}'
```

## Responses

### 200

Authorization token

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "token": "eyJhbGciOiJFUzI1NiIsInR5cCI6ImNmc3BlZWQrand0Iiwia2lkIjoiMDAwMDAwMDAtMDAwMC00MDAwLTgwMDAtMDAwMDAwMDAwMDAwIn0.eyJzdWIiOiIwMDAwMDAwMC0wMDAwLTQwMDAtODAwMC0wMDAwMDAwMDAwMDAiLCJleWViYWxsX2lkIjoiZXllYmFsbC03ZjNhIiwic291cmNlX2lwcyI6WyIyMDMuMC4xMTMuNDIiLCIyMDAxOmRiODo6LzMyIl0sImlzcyI6InVybjpjbG91ZGZsYXJlOmNmc3BlZWQtYXBpOnN0YWdpbmciLCJhdWQiOiJ1cm46Y2xvdWRmbGFyZTpzcGVlZHRlc3Q6c3RhZ2luZyIsImp0aSI6IjAwMDAwMDAwLTAwMDAtNDAwMC04MDAwLTAwMDAwMDAwMDAwMCIsImlhdCI6MTc2NzIyNTYwMCwiZXhwIjoxNzY3MjI2MjAwLCJieXRlcyI6MTAwMDAwMDAwMH0.AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
  },
  "success": true
}
```

- `errors` (`network-quality-create-authorization-token.response.200.errors`; array of string, required)
  - example: `[]`
- `messages` (`network-quality-create-authorization-token.response.200.messages`; array of string, required)
  - example: `[]`
- `result` (`network-quality-create-authorization-token.response.200.result`; object, required)
  - `token` (`network-quality-create-authorization-token.response.200.result.token`; string, required)
    - example: `"eyJhbGciOiJFUzI1NiIsInR5cCI6ImNmc3BlZWQrand0Iiwia2lkIjoiMDAwMDAwMDAtMDAwMC00MDAwLTgwMDAtMDAwMDAwMDAwMDAwIn0.eyJzdWIiOiIwMDAwMDAwMC0wMDAwLTQwMDAtODAwMC0wMDAwMDAwMDAwMDAiLCJleWViYWxsX2lkIjoiZXllYmFsbC03ZjNhIiwic291cmNlX2lwcyI6WyIyMDMuMC4xMTMuNDIiLCIyMDAxOmRiODo6LzMyIl0sImlzcyI6InVybjpjbG91ZGZsYXJlOmNmc3BlZWQtYXBpOnN0YWdpbmciLCJhdWQiOiJ1cm46Y2xvdWRmbGFyZTpzcGVlZHRlc3Q6c3RhZ2luZyIsImp0aSI6IjAwMDAwMDAwLTAwMDAtNDAwMC04MDAwLTAwMDAwMDAwMDAwMCIsImlhdCI6MTc2NzIyNTYwMCwiZXhwIjoxNzY3MjI2MjAwLCJieXRlcyI6MTAwMDAwMDAwMH0.AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"`
- `success` (`network-quality-create-authorization-token.response.200.success`; boolean, required)
  - one of `true`

### 400

Invalid request body

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`network-quality-create-authorization-token.response.400.errors`; array of object, required)
  - `code` (`network-quality-create-authorization-token.response.400.errors.code`; number, required)
  - `message` (`network-quality-create-authorization-token.response.400.errors.message`; string, required)
  - `path` (`network-quality-create-authorization-token.response.400.errors.path`; array of string, optional)
- `messages` (`network-quality-create-authorization-token.response.400.messages`; array of string, required)
  - example: `[]`
- `result` (`network-quality-create-authorization-token.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`network-quality-create-authorization-token.response.400.success`; boolean, required)
  - one of `false`

### 403

Account is not entitled to Network Quality Test, or has it disabled

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`network-quality-create-authorization-token.response.403.errors`; array of object, required)
  - `code` (`network-quality-create-authorization-token.response.403.errors.code`; number, required)
  - `message` (`network-quality-create-authorization-token.response.403.errors.message`; string, required)
  - `path` (`network-quality-create-authorization-token.response.403.errors.path`; array of string, optional)
- `messages` (`network-quality-create-authorization-token.response.403.messages`; array of string, required)
  - example: `[]`
- `result` (`network-quality-create-authorization-token.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`network-quality-create-authorization-token.response.403.success`; boolean, required)
  - one of `false`

### 404

Customer not found

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`network-quality-create-authorization-token.response.404.errors`; array of object, required)
  - `code` (`network-quality-create-authorization-token.response.404.errors.code`; number, required)
  - `message` (`network-quality-create-authorization-token.response.404.errors.message`; string, required)
  - `path` (`network-quality-create-authorization-token.response.404.errors.path`; array of string, optional)
- `messages` (`network-quality-create-authorization-token.response.404.messages`; array of string, required)
  - example: `[]`
- `result` (`network-quality-create-authorization-token.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`network-quality-create-authorization-token.response.404.success`; boolean, required)
  - one of `false`

### 429

Too many authorization token requests

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

Headers:

- `Retry-After` (`network-quality-create-authorization-token.response.429.header.Retry-After`; integer, optional) — Seconds remaining before another token can be issued for this eyeball

Body:

- `errors` (`network-quality-create-authorization-token.response.429.errors`; array of object, required)
  - `code` (`network-quality-create-authorization-token.response.429.errors.code`; number, required)
  - `message` (`network-quality-create-authorization-token.response.429.errors.message`; string, required)
  - `path` (`network-quality-create-authorization-token.response.429.errors.path`; array of string, optional)
- `messages` (`network-quality-create-authorization-token.response.429.messages`; array of string, required)
  - example: `[]`
- `result` (`network-quality-create-authorization-token.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`network-quality-create-authorization-token.response.429.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/network-quality/tokens/methods/create/index.md
