---
title: "Updates Partner Integration Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Updates Partner Integration Settings

Path: API Reference › Security Insights › Partners › Settings

`POST /accounts/{account_id}/security-center/partners/{partner}/settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/security-center/partners/{partner}/settings`

Enables or disables the selected partner integration for the account.
Enabling the integration for the first time also schedules an account scan for that partner.
Disabling the integration will purge all partner integration-related data, including partner insights, shadow zones, and shadow hosts.

Accepted token permissions (at least one required): `Account Security Insights Partner Integrations Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`update-security-center-partner-settings.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `partner` (`update-security-center-partner-settings.path.partner`; string, required) — The partner integration identifier.
  - one of `"riskrecon"`

## Request body

_Required._

- `enabled` (`update-security-center-partner-settings.enabled`; boolean, required) — Whether the partner integration is enabled for the account. Enabling the integration for the first time also schedules an account scan for that partner. Disabling the integration will purge all partner integration-related data, including partner insights, shadow zones, and shadow hosts.
  - example: `true`

## Example request

```json
{
  "enabled": true
}
```

## Code samples

### cf CLI

```cf
cf security-insights partners settings update <partner> \
    --enabled
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/security-center/partners/$PARTNER/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true}'
```

## Responses

### 200

The request was successful.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "enabled": true
  }
}
```

- `errors` (`update-security-center-partner-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`update-security-center-partner-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`update-security-center-partner-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`update-security-center-partner-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`update-security-center-partner-settings.response.200.errors.source`; object, optional)
    - `pointer` (`update-security-center-partner-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`update-security-center-partner-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`update-security-center-partner-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`update-security-center-partner-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`update-security-center-partner-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`update-security-center-partner-settings.response.200.messages.source`; object, optional)
    - `pointer` (`update-security-center-partner-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`update-security-center-partner-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`update-security-center-partner-settings.response.200.result`; object, optional)
  - `enabled` (`update-security-center-partner-settings.response.200.result.enabled`; boolean, required) — Whether the partner integration is enabled for the account. Enabling the integration for the first time also schedules an account scan for that partner. Disabling the integration will purge all partner integration-related data, including partner insights, shadow zones, and shadow hosts.
    - example: `true`

### 4XX

A client error occurred.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`update-security-center-partner-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`update-security-center-partner-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`update-security-center-partner-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`update-security-center-partner-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-insights/partners/settings/methods/update/index.md
