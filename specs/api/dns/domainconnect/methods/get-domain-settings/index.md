---
title: "Provide settings if domain is served by Cloudflare"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Provide settings if domain is served by Cloudflare

Path: API Reference › DNS › Domainconnect

`GET /dns/domainconnect/v2/{domain}/settings`

URL: `https://api.cloudflare.com/client/v4/dns/domainconnect/v2/{domain}/settings`

Checks whether a domain is in Quicksilver and returns its settings.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `domain` (`getDomainSettings.path.domain`; string, required) — Domain name.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/dns/domainconnect/v2/$DOMAIN/settings \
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

- `error` (`getDomainSettings.response.404.error`; string, optional)
  - example: `"Error message"`

### 500

Internal Server Error.

#### Example

```json
{
  "error": "Error message"
}
```

- `error` (`getDomainSettings.response.500.error`; string, optional)
  - example: `"Error message"`


Source: https://docs.cf-api-docs.workers.dev/api/dns/domainconnect/methods/get-domain-settings/index.md
