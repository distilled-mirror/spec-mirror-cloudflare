---
title: "Get session details."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get session details.

> **Deprecated.**

Path: API Reference › Browser Run › Devtools › Session

`GET /accounts/{account_id}/browser-rendering/devtools/session/{session_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/devtools/session/{session_id}`

Get details for a specific browser session.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-get_DevtoolsSessionDetails-browser-rendering-deprecated.path.account_id`; string, required) — Account ID.
- `session_id` (`brapi-get_DevtoolsSessionDetails-browser-rendering-deprecated.path.session_id`; string, required) — Session ID.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf browser-run devtools session get <session-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/devtools/session/$SESSION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the session details.

#### Example

```json
{
  "closeReason": 0,
  "closeReasonText": "string",
  "connectionEndTime": 0,
  "connectionId": "string",
  "connectionStartTime": 0,
  "devtoolsFrontendUrl": "string",
  "endTime": 0,
  "lastUpdated": 0,
  "sessionId": "f6567dd8-e069-418e-8893-7d22fcf12459",
  "startTime": 0,
  "webSocketDebuggerUrl": "string"
}
```

- `sessionId` (`brapi-get_DevtoolsSessionDetails-browser-rendering-deprecated.response.200.sessionId`; string, required) — Session ID.
  - format: `uuid`
- `closeReason` (`brapi-get_DevtoolsSessionDetails-browser-rendering-deprecated.response.200.closeReason`; number, optional) — Reason code for session closure.
- `closeReasonText` (`brapi-get_DevtoolsSessionDetails-browser-rendering-deprecated.response.200.closeReasonText`; string, optional) — Human-readable close reason.
- `connectionEndTime` (`brapi-get_DevtoolsSessionDetails-browser-rendering-deprecated.response.200.connectionEndTime`; number, optional) — Connection end time.
- `connectionId` (`brapi-get_DevtoolsSessionDetails-browser-rendering-deprecated.response.200.connectionId`; string, optional) — Connection ID.
- `connectionStartTime` (`brapi-get_DevtoolsSessionDetails-browser-rendering-deprecated.response.200.connectionStartTime`; number, optional) — Connection start time.
- `devtoolsFrontendUrl` (`brapi-get_DevtoolsSessionDetails-browser-rendering-deprecated.response.200.devtoolsFrontendUrl`; string, optional) — DevTools frontend URL.
- `endTime` (`brapi-get_DevtoolsSessionDetails-browser-rendering-deprecated.response.200.endTime`; number, optional) — Session end time.
- `lastUpdated` (`brapi-get_DevtoolsSessionDetails-browser-rendering-deprecated.response.200.lastUpdated`; number, optional) — Last updated timestamp.
- `startTime` (`brapi-get_DevtoolsSessionDetails-browser-rendering-deprecated.response.200.startTime`; number, optional) — Session start time.
- `webSocketDebuggerUrl` (`brapi-get_DevtoolsSessionDetails-browser-rendering-deprecated.response.200.webSocketDebuggerUrl`; string, optional) — WebSocket URL for debugging this target.

### 404

Session not found.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/devtools/session/methods/get-browser-rendering-deprecated/index.md
