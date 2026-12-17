---
title: "Close browser session."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Close browser session.

> **Deprecated.**

Path: API Reference › Browser Run › Devtools › Browser

`DELETE /accounts/{account_id}/browser-rendering/devtools/browser/{session_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/devtools/browser/{session_id}`

Closes an existing browser session.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-delete_DevtoolsBrowserDelete-browser-rendering-deprecated.path.account_id`; string, required) — Account ID.
- `session_id` (`brapi-delete_DevtoolsBrowserDelete-browser-rendering-deprecated.path.session_id`; string, required) — Browser session ID to close.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf browser-run devtools browser delete <session-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/devtools/browser/$SESSION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Browser session closing or already closed.

#### Example

```json
{
  "status": "closing"
}
```

- `status` (`brapi-delete_DevtoolsBrowserDelete-browser-rendering-deprecated.response.200.status`; string, required)
  - one of `"closing"`, `"closed"`

### 404

Browser session not found.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/devtools/browser/methods/delete-browser-rendering-deprecated/index.md
