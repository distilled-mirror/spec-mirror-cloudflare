---
title: "Resolve an MCP server OAuth redirect URI"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Resolve an MCP server OAuth redirect URI

Path: API Reference › MCP › Portals

`GET /accounts/{account_id}/access/ai-controls/mcp/portals/{portal_id}/servers/{server_id}/effective-redirect-uri`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/ai-controls/mcp/portals/{portal_id}/servers/{server_id}/effective-redirect-uri`

Resolves the OAuth redirect URI to register for a portal and server based on the server's current shared callback setting. Use the returned value when setting up a new manual OAuth registration. This value is for display only: existing manual OAuth registrations continue using their stored redirect URI, so changing callback settings can make this result differ from the URI used at runtime.

Accepted token permissions (at least one required): `MCP Portals Write`, `MCP Portals Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `portal_id` (`mcp-portals-api-effective-redirect-uri.path.portal_id`; string, required) — Unique identifier for the MCP portal.
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-mcp-portal"`
- `server_id` (`mcp-portals-api-effective-redirect-uri.path.server_id`; string, required) — Unique identifier for the MCP server.
  - maxLength: `32` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-mcp-server"`
- `account_id` (`mcp-portals-api-effective-redirect-uri.path.account_id`; string, required)
  - example: `"a86a8f5c339544d7bdc89926de14fb8c"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/ai-controls/mcp/portals/$PORTAL_ID/servers/$SERVER_ID/effective-redirect-uri \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the effective redirect URI and its source.

#### Example

```json
{
  "result": {
    "redirect_uri": "http://example.com",
    "source": "per_portal"
  },
  "success": true
}
```

- `result` (`mcp-portals-api-effective-redirect-uri.response.200.result`; object, required)
  - `redirect_uri` (`mcp-portals-api-effective-redirect-uri.response.200.result.redirect_uri`; string, required)
    - format: `uri`
  - `source` (`mcp-portals-api-effective-redirect-uri.response.200.result.source`; string, required)
    - one of `"per_portal"`, `"shared_mcp22"`
- `success` (`mcp-portals-api-effective-redirect-uri.response.200.success`; boolean, required)

### 404

Not Found

#### Example

```json
{
  "errors": [
    {
      "code": 7002,
      "message": "Not Found"
    }
  ],
  "success": false
}
```

- `errors` (`mcp-portals-api-effective-redirect-uri.response.404.errors`; array of object, required)
  - `code` (`mcp-portals-api-effective-redirect-uri.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`mcp-portals-api-effective-redirect-uri.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`mcp-portals-api-effective-redirect-uri.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/mcp/portals/methods/resolve-oauth-redirect-uri/index.md
