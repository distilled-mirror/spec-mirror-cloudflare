---
title: "Serve a provider template"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Serve a provider template

Path: API Reference › DNS › Domainconnect

`GET /dns/domainconnect/v2/domainTemplates/providers/{provider}/services/{service}`

URL: `https://api.cloudflare.com/client/v4/dns/domainconnect/v2/domainTemplates/providers/{provider}/services/{service}`

Providers are the external parties that are configured to interact with Cloudflare.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `provider` (`getProviderTemplate.path.provider`; string, required) — Provider name.
- `service` (`getProviderTemplate.path.service`; string, required) — Service name.

## Query parameters

- `dump` (`getProviderTemplate.query.dump`; string, optional) — Dump raw template.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/dns/domainconnect/v2/domainTemplates/providers/$PROVIDER/services/$SERVICE \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Ok.

#### Example

```json
{}
```

### 404

Not Found.

#### Example

```json
{
  "error": "Error message"
}
```

- `error` (`getProviderTemplate.response.404.error`; string, optional)
  - example: `"Error message"`


Source: https://docs.cf-api-docs.workers.dev/api/dns/domainconnect/methods/get-provider-template/index.md
