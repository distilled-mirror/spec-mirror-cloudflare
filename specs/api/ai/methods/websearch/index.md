---
title: "Search the web through AI Gateway"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search the web through AI Gateway

Path: API Reference › AI

`POST /accounts/{account_id}/ai/websearch`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/websearch`

Run a web search through a configured AI Gateway.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`, `Workers AI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-ai-gateway-web-search.path.account_id`; string, required)
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `options` (`workers-ai-ai-gateway-web-search.options`; object, required)
  - `gateway` (`workers-ai-ai-gateway-web-search.options.gateway`; object, required)
    - `id` (`workers-ai-ai-gateway-web-search.options.gateway.id`; string, required)
      - minLength: `1`
- `query` (`workers-ai-ai-gateway-web-search.query`; string, required)
  - minLength: `1`
- `byokAlias` (`workers-ai-ai-gateway-web-search.byokAlias`; string, optional)
  - pattern: `^[A-Za-z0-9_-]{1,64}$`
- `limit` (`workers-ai-ai-gateway-web-search.limit`; integer, optional)
  - maximum: `10` · minimum: `1`
- `provider` (`workers-ai-ai-gateway-web-search.provider`; string, optional)
  - maxLength: `1024` · minLength: `1`

## Example request

```json
{
  "byokAlias": "string",
  "limit": 1,
  "options": {
    "gateway": {
      "id": "string"
    }
  },
  "provider": "string",
  "query": "string"
}
```

## Code samples

### cf CLI

```cf
cf ai websearch \
    --options-gateway-id <options-gateway-id> \
    --query <query>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/websearch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"options":{"gateway":{"id":"<id>"}},"query":"<query>"}'
```

## Responses

### 200

Web search results

#### Example

```json
{
  "items": [
    {
      "description": "string",
      "faviconUrl": "http://example.com",
      "imageUrl": "http://example.com",
      "lastModifiedDate": "2019-08-24T14:15:22Z",
      "title": "string",
      "url": "http://example.com"
    }
  ],
  "metadata": {
    "latencyMs": 0,
    "query": "string",
    "requestId": "string"
  }
}
```

- `items` (`workers-ai-ai-gateway-web-search.response.200.items`; array of object, required)
  - `title` (`workers-ai-ai-gateway-web-search.response.200.items.title`; string, required)
  - `url` (`workers-ai-ai-gateway-web-search.response.200.items.url`; string, required)
    - format: `uri`
  - `description` (`workers-ai-ai-gateway-web-search.response.200.items.description`; string, optional)
  - `faviconUrl` (`workers-ai-ai-gateway-web-search.response.200.items.faviconUrl`; string, optional)
    - format: `uri`
  - `imageUrl` (`workers-ai-ai-gateway-web-search.response.200.items.imageUrl`; string, optional)
    - format: `uri`
  - `lastModifiedDate` (`workers-ai-ai-gateway-web-search.response.200.items.lastModifiedDate`; string, optional)
    - format: `date-time`
- `metadata` (`workers-ai-ai-gateway-web-search.response.200.metadata`; object, required)
  - `latencyMs` (`workers-ai-ai-gateway-web-search.response.200.metadata.latencyMs`; number, required)
  - `query` (`workers-ai-ai-gateway-web-search.response.200.metadata.query`; string, required)
  - `requestId` (`workers-ai-ai-gateway-web-search.response.200.metadata.requestId`; string, required)

### 400

Invalid request or gateway configuration

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "result": {},
  "success": false
}
```

Any of the following:

- `object`
  - `errors` (`workers-ai-ai-gateway-web-search.response.400.1.errors`; array of object, required)
    - `code` (`workers-ai-ai-gateway-web-search.response.400.1.errors.code`; number, required)
    - `message` (`workers-ai-ai-gateway-web-search.response.400.1.errors.message`; string, required)
  - `messages` (`workers-ai-ai-gateway-web-search.response.400.1.messages`; array of object, required)
  - `result` (`workers-ai-ai-gateway-web-search.response.400.1.result`; object, required, nullable)
  - `success` (`workers-ai-ai-gateway-web-search.response.400.1.success`; boolean, required)
    - one of `false`
- `object`
  - `error` (`workers-ai-ai-gateway-web-search.response.400.2.error`; object, required)
    - `category` (`workers-ai-ai-gateway-web-search.response.400.2.error.category`; string, required)
      - one of `"gateway"`, `"credential"`, `"provider"`, `"internal"`
    - `code` (`workers-ai-ai-gateway-web-search.response.400.2.error.code`; string, required)
    - `gatewayRequestId` (`workers-ai-ai-gateway-web-search.response.400.2.error.gatewayRequestId`; string, required)
    - `retryable` (`workers-ai-ai-gateway-web-search.response.400.2.error.retryable`; boolean, required)
    - `status` (`workers-ai-ai-gateway-web-search.response.400.2.error.status`; integer, required)
  - `ok` (`workers-ai-ai-gateway-web-search.response.400.2.ok`; boolean, required)
    - one of `false`

### 403

Web search is not enabled

#### Example

```json
{
  "error": {
    "category": "gateway",
    "code": "string",
    "gatewayRequestId": "string",
    "retryable": true,
    "status": 0
  },
  "ok": false
}
```

- `error` (`workers-ai-ai-gateway-web-search.response.403.error`; object, required)
  - `category` (`workers-ai-ai-gateway-web-search.response.403.error.category`; string, required)
    - one of `"gateway"`, `"credential"`, `"provider"`, `"internal"`
  - `code` (`workers-ai-ai-gateway-web-search.response.403.error.code`; string, required)
  - `gatewayRequestId` (`workers-ai-ai-gateway-web-search.response.403.error.gatewayRequestId`; string, required)
  - `retryable` (`workers-ai-ai-gateway-web-search.response.403.error.retryable`; boolean, required)
  - `status` (`workers-ai-ai-gateway-web-search.response.403.error.status`; integer, required)
- `ok` (`workers-ai-ai-gateway-web-search.response.403.ok`; boolean, required)
  - one of `false`

### 502

Web search provider failure

#### Example

```json
{
  "error": {
    "category": "gateway",
    "code": "string",
    "gatewayRequestId": "string",
    "retryable": true,
    "status": 0
  },
  "ok": false
}
```

- `error` (`workers-ai-ai-gateway-web-search.response.502.error`; object, required)
  - `category` (`workers-ai-ai-gateway-web-search.response.502.error.category`; string, required)
    - one of `"gateway"`, `"credential"`, `"provider"`, `"internal"`
  - `code` (`workers-ai-ai-gateway-web-search.response.502.error.code`; string, required)
  - `gatewayRequestId` (`workers-ai-ai-gateway-web-search.response.502.error.gatewayRequestId`; string, required)
  - `retryable` (`workers-ai-ai-gateway-web-search.response.502.error.retryable`; boolean, required)
  - `status` (`workers-ai-ai-gateway-web-search.response.502.error.status`; integer, required)
- `ok` (`workers-ai-ai-gateway-web-search.response.502.ok`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai/methods/websearch/index.md
