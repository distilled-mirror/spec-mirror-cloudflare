---
title: "Get network recording data."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get network recording data.

> **Deprecated.**

Path: API Reference › Browser Run › Recording › Network

`GET /accounts/{account_id}/browser-rendering/recording/{session_id}/network`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/recording/{session_id}/network`

Returns network recording events for the requested target ID. Use ?format=har for a HAR JSON document.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`, `Browser Run Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-get_RecordingNetwork-browser-rendering-deprecated.path.account_id`; string, required) — Account ID.
- `session_id` (`brapi-get_RecordingNetwork-browser-rendering-deprecated.path.session_id`; string, required) — Session ID.
  - minLength: `1`

## Query parameters

- `target` (`brapi-get_RecordingNetwork-browser-rendering-deprecated.query.target`; string, required) — Target ID to include in the response.
  - minLength: `1`
- `format` (`brapi-get_RecordingNetwork-browser-rendering-deprecated.query.format`; string, optional) — Set to `har` to return a HAR JSON document.

## Code samples

### cf CLI

```cf
cf browser-run recording network get <session-id> \
    --target <target>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/recording/$SESSION_ID/network \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "target=$TARGET"
```

## Responses

### 200

Returns network recording events for the requested target ID, or HAR JSON when format=har.

#### Example

```json
{
  "property1": {},
  "property2": {}
}
```

Type: `map<object>`

### 404

Network recording not found

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_RecordingNetwork-browser-rendering-deprecated.response.404.success`; boolean, required) — Response status.
- `errors` (`brapi-get_RecordingNetwork-browser-rendering-deprecated.response.404.errors`; array of object, optional)
  - `code` (`brapi-get_RecordingNetwork-browser-rendering-deprecated.response.404.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_RecordingNetwork-browser-rendering-deprecated.response.404.errors.message`; string, required) — Error message.

### 500

Internal server error

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_RecordingNetwork-browser-rendering-deprecated.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-get_RecordingNetwork-browser-rendering-deprecated.response.500.errors`; array of object, optional)
  - `code` (`brapi-get_RecordingNetwork-browser-rendering-deprecated.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_RecordingNetwork-browser-rendering-deprecated.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/recording/network/methods/get-browser-rendering-deprecated/index.md
