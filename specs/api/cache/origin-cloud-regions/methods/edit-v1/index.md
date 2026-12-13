---
title: "Create or update an origin cloud region mapping"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create or update an origin cloud region mapping

> **Deprecated.**

Path: API Reference › Cache › Origin Cloud Regions

`PATCH /zones/{zone_id}/cache/origin_cloud_regions`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/cache/origin_cloud_regions`

Adds or updates a single IP-to-cloud-region mapping for the zone. Unlike POST, this operation is idempotent — if a mapping for the IP already exists it is overwritten. Returns the complete updated list of all mappings for the zone. Returns 403 (code 1164) when the zone has reached the limit of 3,500 IP mappings.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`origin-cloud-regions-upsert.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `ip` (`origin-cloud-regions-upsert.ip`; string, required) — Origin IP address (IPv4 or IPv6). Normalized to canonical form before storage (RFC 5952 for IPv6).
  - example: `"192.0.2.1"`
- `region` (`origin-cloud-regions-upsert.region`; string, required) — Cloud vendor region identifier. Must be a valid region for the specified vendor as returned by the supported_regions endpoint.
  - example: `"us-east-1"`
- `vendor` (`origin-cloud-regions-upsert.vendor`; string, required) — Cloud vendor hosting the origin. Must be one of the supported vendors.
  - one of `"aws"`, `"azure"`, `"gcp"`, `"oci"` · example: `"aws"`

## Example requests

### gcp

```json
{
  "ip": "2001:db8::1",
  "region": "us-central1",
  "vendor": "gcp"
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/cache/origin_cloud_regions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"ip":"2001:db8::1","region":"us-central1","vendor":"gcp"}'
```

## Responses

### 200

Create or update origin cloud region mapping response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "editable": true,
    "id": "origin_public_cloud_region",
    "modified_on": "2026-03-01T12:00:00Z",
    "value": [
      {
        "modified_on": "2026-03-01T12:00:00Z",
        "origin-ip": "192.0.2.1",
        "region": "us-east-1",
        "vendor": "aws"
      },
      {
        "modified_on": "2026-03-01T12:00:00Z",
        "origin-ip": "2001:db8::1",
        "region": "us-central1",
        "vendor": "gcp"
      }
    ]
  },
  "success": true
}
```

- `errors` (`origin-cloud-regions-upsert.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-upsert.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-upsert.response.200.errors.message`; string, required)
- `messages` (`origin-cloud-regions-upsert.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-upsert.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-upsert.response.200.messages.message`; string, required)
- `success` (`origin-cloud-regions-upsert.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`origin-cloud-regions-upsert.response.200.result`; object, optional) — Response result for a list of origin cloud region mappings.
  - `editable` (`origin-cloud-regions-upsert.response.200.result.editable`; boolean, required) — Whether the setting can be modified by the current user.
  - `id` (`origin-cloud-regions-upsert.response.200.result.id`; string, required)
    - one of `"origin_public_cloud_region"` · example: `"origin_public_cloud_region"`
  - `value` (`origin-cloud-regions-upsert.response.200.result.value`; array of object, required)
    - `origin-ip` (`origin-cloud-regions-upsert.response.200.result.value.origin-ip`; string, required) — The origin IP address (IPv4 or IPv6, canonicalized).
      - example: `"192.0.2.1"`
    - `region` (`origin-cloud-regions-upsert.response.200.result.value.region`; string, required) — Cloud vendor region identifier.
      - example: `"us-east-1"`
    - `vendor` (`origin-cloud-regions-upsert.response.200.result.value.vendor`; string, required) — Cloud vendor hosting the origin.
      - one of `"aws"`, `"azure"`, `"gcp"`, `"oci"` · example: `"aws"`
    - `modified_on` (`origin-cloud-regions-upsert.response.200.result.value.modified_on`; string, optional) — Time this mapping was last modified.
      - format: `date-time`
  - `modified_on` (`origin-cloud-regions-upsert.response.200.result.modified_on`; string, optional, nullable) — Time the mapping set was last modified. Null when no mappings exist.
    - format: `date-time`

### 4XX

Create or update origin cloud region mapping failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1157,
      "message": "The vendor provided doesn't exist or the region provided does not exist for the specified cloud vendor"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`origin-cloud-regions-upsert.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`origin-cloud-regions-upsert.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`origin-cloud-regions-upsert.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`origin-cloud-regions-upsert.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/origin-cloud-regions/methods/edit-v1/index.md
