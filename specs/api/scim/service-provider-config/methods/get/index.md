---
title: "Get SCIM Service Provider Config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get SCIM Service Provider Config

Path: API Reference › SCIM › Service Provider Config

`GET /accounts/{account_id}/scim/v2/ServiceProviderConfig`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/scim/v2/ServiceProviderConfig`

Returns the SCIM 2.0 Service Provider configuration (RFC 7643 Section 5). IdPs use this endpoint to auto-configure their SCIM integration with Cloudflare, discovering which optional features (patch, bulk, filter, etc.) are supported.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`, `Account Settings Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`scim-service-provider-config-get.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Code samples

### cf CLI

```cf
cf scim service-provider-config get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/scim/v2/ServiceProviderConfig \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get SCIM Service Provider Config response

#### Example

```json
{
  "authenticationSchemes": [
    {
      "description": "Authentication via OAuth 2.0 Bearer Token",
      "documentationUri": "string",
      "name": "OAuth Bearer Token",
      "primary": true,
      "specUri": "http://www.rfc-editor.org/info/rfc6750",
      "type": "oauthbearertoken"
    }
  ],
  "bulk": {
    "maxOperations": 0,
    "maxPayloadSize": 0,
    "supported": false
  },
  "changePassword": {
    "supported": true
  },
  "documentationUri": "https://developers.cloudflare.com/fundamentals/account/account-security/scim-setup/",
  "etag": {
    "supported": true
  },
  "filter": {
    "maxResults": 100,
    "supported": true
  },
  "patch": {
    "supported": true
  },
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:ServiceProviderConfig"
  ],
  "sort": {
    "supported": true
  }
}
```

- `authenticationSchemes` (`scim-service-provider-config-get.response.200.authenticationSchemes`; array of object, required)
  - `description` (`scim-service-provider-config-get.response.200.authenticationSchemes.description`; string, required) — A description of the authentication scheme.
    - example: `"Authentication via OAuth 2.0 Bearer Token"`
  - `name` (`scim-service-provider-config-get.response.200.authenticationSchemes.name`; string, required) — The common authentication scheme name.
    - example: `"OAuth Bearer Token"`
  - `type` (`scim-service-provider-config-get.response.200.authenticationSchemes.type`; string, required) — The authentication scheme type.
    - example: `"oauthbearertoken"`
  - `documentationUri` (`scim-service-provider-config-get.response.200.authenticationSchemes.documentationUri`; string, optional) — An HTTP-addressable URL pointing to the authentication scheme documentation.
  - `primary` (`scim-service-provider-config-get.response.200.authenticationSchemes.primary`; boolean, optional) — Indicates if this is the primary authentication scheme.
    - example: `true`
  - `specUri` (`scim-service-provider-config-get.response.200.authenticationSchemes.specUri`; string, optional) — An HTTP-addressable URL pointing to the authentication scheme specification.
    - example: `"http://www.rfc-editor.org/info/rfc6750"`
- `bulk` (`scim-service-provider-config-get.response.200.bulk`; object, required) — Configuration for SCIM bulk operations.
  - `maxOperations` (`scim-service-provider-config-get.response.200.bulk.maxOperations`; integer, required) — The maximum number of operations in a bulk request.
    - example: `0`
  - `maxPayloadSize` (`scim-service-provider-config-get.response.200.bulk.maxPayloadSize`; integer, required) — The maximum payload size in bytes for a bulk request.
    - example: `0`
  - `supported` (`scim-service-provider-config-get.response.200.bulk.supported`; boolean, required) — Whether bulk operations are supported.
    - example: `false`
- `changePassword` (`scim-service-provider-config-get.response.200.changePassword`; object, required) — Represents a simple supported/unsupported SCIM feature.
  - `supported` (`scim-service-provider-config-get.response.200.changePassword.supported`; boolean, required) — Whether the feature is supported.
    - example: `true`
- `etag` (`scim-service-provider-config-get.response.200.etag`; object, required) — Represents a simple supported/unsupported SCIM feature.
  - `supported` (`scim-service-provider-config-get.response.200.etag.supported`; boolean, required) — Whether the feature is supported.
    - example: `true`
- `filter` (`scim-service-provider-config-get.response.200.filter`; object, required) — Configuration for SCIM filtering operations.
  - `maxResults` (`scim-service-provider-config-get.response.200.filter.maxResults`; integer, required) — The maximum number of filter results per page.
    - example: `100`
  - `supported` (`scim-service-provider-config-get.response.200.filter.supported`; boolean, required) — Whether filtering is supported.
    - example: `true`
- `patch` (`scim-service-provider-config-get.response.200.patch`; object, required) — Represents a simple supported/unsupported SCIM feature.
  - `supported` (`scim-service-provider-config-get.response.200.patch.supported`; boolean, required) — Whether the feature is supported.
    - example: `true`
- `schemas` (`scim-service-provider-config-get.response.200.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:schemas:core:2.0:ServiceProviderConfig"]`
- `sort` (`scim-service-provider-config-get.response.200.sort`; object, required) — Represents a simple supported/unsupported SCIM feature.
  - `supported` (`scim-service-provider-config-get.response.200.sort.supported`; boolean, required) — Whether the feature is supported.
    - example: `true`
- `documentationUri` (`scim-service-provider-config-get.response.200.documentationUri`; string, optional) — An HTTP-addressable URL pointing to the service provider's human-consumable help documentation.
  - example: `"https://developers.cloudflare.com/fundamentals/account/account-security/scim-setup/"`

### 4XX

Get SCIM Service Provider Config response failure

#### Example

```json
{
  "detail": "Invalid SCIM request: userName is required",
  "schemas": [
    "urn:ietf:params:scim:api:messages:2.0:Error"
  ],
  "scimType": "uniqueness",
  "status": "400"
}
```

- `schemas` (`scim-service-provider-config-get.response.4XX.schemas`; array of string, required)
  - example: `["urn:ietf:params:scim:api:messages:2.0:Error"]`
- `status` (`scim-service-provider-config-get.response.4XX.status`; string, required) — The HTTP status code as a string.
  - example: `"400"`
- `detail` (`scim-service-provider-config-get.response.4XX.detail`; string, optional) — A human-readable message describing the error.
  - example: `"Invalid SCIM request: userName is required"`
- `scimType` (`scim-service-provider-config-get.response.4XX.scimType`; string, optional) — A SCIM detail error keyword (RFC 7644 Section 3.12). Only present for specific error conditions (e.g. `uniqueness` for duplicate member).
  - example: `"uniqueness"`


Source: https://docs.cf-api-docs.workers.dev/api/scim/service-provider-config/methods/get/index.md
