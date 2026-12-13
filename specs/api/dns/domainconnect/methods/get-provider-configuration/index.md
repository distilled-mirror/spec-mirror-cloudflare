---
title: "Serve a provider configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Serve a provider configuration

Path: API Reference › DNS › Domainconnect

`GET /v2/provconf/{provider}/{service}/{account}`

URL: `https://api.cloudflare.com/client/v4/v2/provconf/{provider}/{service}/{account}`

Provides Stratus with extra information about domain connect provider(s).

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `provider` (`getProviderConfiguration.path.provider`; string, required) — Provider ID.
- `service` (`getProviderConfiguration.path.service`; string, required) — Service ID.
- `account` (`getProviderConfiguration.path.account`; string, required) — Account ID.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/v2/provconf/$PROVIDER/$SERVICE/$ACCOUNT \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Ok.

#### Example

```json
{
  "logo": "string",
  "template": {},
  "template_spec": {
    "accountTags": [
      "string"
    ],
    "proxied": true,
    "status": 0
  }
}
```

- `logo` (`getProviderConfiguration.response.200.logo`; string, optional)
- `template` (`getProviderConfiguration.response.200.template`; object, optional)
- `template_spec` (`getProviderConfiguration.response.200.template_spec`; object, optional)
  - `accountTags` (`getProviderConfiguration.response.200.template_spec.accountTags`; array of string, optional)
  - `proxied` (`getProviderConfiguration.response.200.template_spec.proxied`; boolean, optional)
  - `status` (`getProviderConfiguration.response.200.template_spec.status`; integer, optional)

### 400

Bad Request.

#### Example

```json
{
  "error": "Error message"
}
```

- `error` (`getProviderConfiguration.response.400.error`; string, optional)
  - example: `"Error message"`

### 403

Forbidden.

#### Example

```json
{
  "error": "Error message"
}
```

- `error` (`getProviderConfiguration.response.403.error`; string, optional)
  - example: `"Error message"`

### 404

Not Found.

#### Example

```json
{
  "error": "Error message"
}
```

- `error` (`getProviderConfiguration.response.404.error`; string, optional)
  - example: `"Error message"`


Source: https://docs.cf-api-docs.workers.dev/api/dns/domainconnect/methods/get-provider-configuration/index.md
