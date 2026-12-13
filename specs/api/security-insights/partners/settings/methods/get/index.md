---
title: "Retrieves Partner Integration Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieves Partner Integration Settings

Path: API Reference › Security Insights › Partners › Settings

`GET /accounts/{account_id}/security-center/partners/{partner}/settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/security-center/partners/{partner}/settings`

Returns whether the account has enabled the selected partner integration and, if enabled, whether the account has been matched with the partner. An integration that has not been configured is returned as disabled.

Accepted token permissions (at least one required): `Account Security Insights Partner Integrations Write`, `Account Security Insights Partner Integrations Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get-security-center-partner-settings.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `partner` (`get-security-center-partner-settings.path.partner`; string, required) — The partner integration identifier.
  - one of `"riskrecon"`

## Code samples

### cf CLI

```cf
cf security-insights partners settings get <partner>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/security-center/partners/$PARTNER/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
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
    "enabled": true,
    "resolution_status": "resolved"
  }
}
```

- `errors` (`get-security-center-partner-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-partner-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-partner-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`get-security-center-partner-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-security-center-partner-settings.response.200.errors.source`; object, optional)
    - `pointer` (`get-security-center-partner-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-security-center-partner-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-partner-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-partner-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`get-security-center-partner-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-security-center-partner-settings.response.200.messages.source`; object, optional)
    - `pointer` (`get-security-center-partner-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`get-security-center-partner-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-security-center-partner-settings.response.200.result`; object, optional)
  - `enabled` (`get-security-center-partner-settings.response.200.result.enabled`; boolean, required) — Whether the partner integration is enabled for the account.
    - example: `true`
  - `resolution_status` (`get-security-center-partner-settings.response.200.result.resolution_status`; string, optional) — Whether the account has been matched with the partner. `resolved` means a match was found, `not_found` means the partner has no record of the account, `no_zones` means the account has no zones to match with the partner, and `pending` means resolution has not completed yet. Omitted when the integration is disabled.
    - one of `"resolved"`, `"not_found"`, `"no_zones"`, `"pending"` · example: `"resolved"`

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

- `errors` (`get-security-center-partner-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-security-center-partner-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-security-center-partner-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-security-center-partner-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-insights/partners/settings/methods/get/index.md
