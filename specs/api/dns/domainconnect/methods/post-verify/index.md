---
title: "Request domain connect validation"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Request domain connect validation

Path: API Reference › DNS › Domainconnect

`POST /v1/verify`

URL: `https://api.cloudflare.com/client/v4/v1/verify`

Validates a Domain Connect signed request using DNS TXT public keys.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Request body

_Required._

- `domain` (`postVerify.domain`; string, optional)
- `hash` (`postVerify.hash`; string, optional)
- `sig` (`postVerify.sig`; string, optional)

## Example request

```json
{
  "domain": "string",
  "hash": "string",
  "sig": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/v1/verify \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Ok.

#### Example

```json
{
  "status": "verified"
}
```

- `status` (`postVerify.response.200.status`; string, optional)
  - example: `"verified"`

### 400

Bad Request.

### 403

Forbidden.

### 404

Not Found.

### 417

Expectation Failed.

### 502

Bad Gateway.


Source: https://docs.cf-api-docs.workers.dev/api/dns/domainconnect/methods/post-verify/index.md
