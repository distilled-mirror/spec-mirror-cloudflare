---
title: "Create an origin cloud region mapping"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an origin cloud region mapping

> **Deprecated.**

Path: API Reference › Cache › Origin Cloud Regions

`POST /zones/{zone_id}/cache/origin_cloud_regions`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/cache/origin_cloud_regions`

Adds a single IP-to-cloud-region mapping for the zone. The IP must be a valid IPv4 or IPv6 address and is normalized to canonical form before storage (RFC 5952 for IPv6). Returns 400 (code 1145) if a mapping for that IP already exists — use PATCH to update an existing entry. The vendor and region are validated against the list from `GET /zones/{zone_id}/cache/origin_cloud_regions/supported_regions`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`origin-cloud-regions-create.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `ip` (`origin-cloud-regions-create.ip`; string, required) — Origin IP address (IPv4 or IPv6). Normalized to canonical form before storage (RFC 5952 for IPv6).
  - example: `"192.0.2.1"`
- `region` (`origin-cloud-regions-create.region`; string, required) — Cloud vendor region identifier. Must be a valid region for the specified vendor as returned by the supported_regions endpoint.
  - example: `"us-east-1"`
- `vendor` (`origin-cloud-regions-create.vendor`; string, required) — Cloud vendor hosting the origin. Must be one of the supported vendors.
  - one of `"aws"`, `"azure"`, `"gcp"`, `"oci"` · example: `"aws"`

## Example requests

### aws

```json
{
  "ip": "192.0.2.1",
  "region": "us-east-1",
  "vendor": "aws"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/cache/origin_cloud_regions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"ip":"192.0.2.1","region":"us-east-1","vendor":"aws"}'
```

## Responses

### 200

Create origin cloud region mapping response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "editable": true,
    "id": "origin_public_cloud_region",
    "modified_on": "2026-03-01T12:00:00Z",
    "value": {
      "modified_on": "2026-03-01T12:00:00Z",
      "origin-ip": "192.0.2.1",
      "region": "us-east-1",
      "vendor": "aws"
    }
  },
  "success": true
}
```

- `errors` (`origin-cloud-regions-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-create.response.200.errors.message`; string, required)
- `messages` (`origin-cloud-regions-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-create.response.200.messages.message`; string, required)
- `success` (`origin-cloud-regions-create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`origin-cloud-regions-create.response.200.result`; object, optional) — Response result for a single origin cloud region mapping.
  - `editable` (`origin-cloud-regions-create.response.200.result.editable`; boolean, required) — Whether the setting can be modified by the current user.
  - `id` (`origin-cloud-regions-create.response.200.result.id`; string, required)
    - one of `"origin_public_cloud_region"` · example: `"origin_public_cloud_region"`
  - `value` (`origin-cloud-regions-create.response.200.result.value`; object, required) — A single origin IP-to-cloud-region mapping.
    - `origin-ip` (`origin-cloud-regions-create.response.200.result.value.origin-ip`; string, required) — The origin IP address (IPv4 or IPv6, canonicalized).
      - example: `"192.0.2.1"`
    - `region` (`origin-cloud-regions-create.response.200.result.value.region`; string, required) — Cloud vendor region identifier.
      - example: `"us-east-1"`
    - `vendor` (`origin-cloud-regions-create.response.200.result.value.vendor`; string, required) — Cloud vendor hosting the origin.
      - one of `"aws"`, `"azure"`, `"gcp"`, `"oci"` · example: `"aws"`
    - `modified_on` (`origin-cloud-regions-create.response.200.result.value.modified_on`; string, optional) — Time this mapping was last modified.
      - format: `date-time`
  - `modified_on` (`origin-cloud-regions-create.response.200.result.modified_on`; string, optional) — Time the mapping was last modified.
    - format: `date-time`

### 4XX

Create origin cloud region mapping failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1145,
      "message": "Unable to create new origin_public_cloud_region setting. The zone setting already exists."
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`origin-cloud-regions-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`origin-cloud-regions-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`origin-cloud-regions-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`origin-cloud-regions-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/origin-cloud-regions/methods/create-v1/index.md
