---
title: "List origin cloud region mappings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List origin cloud region mappings

> **Deprecated.**

Path: API Reference › Cache › Origin Cloud Regions

`GET /zones/{zone_id}/cache/origin_cloud_regions`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/cache/origin_cloud_regions`

Returns all IP-to-cloud-region mappings configured for the zone. Each mapping tells Cloudflare which cloud vendor and region hosts the origin at that IP, enabling the edge to route via the nearest Tiered Cache upper-tier co-located with that cloud provider. Returns an empty array when no mappings exist.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`origin-cloud-regions-list.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/cache/origin_cloud_regions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List origin cloud region mappings response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "editable": true,
    "id": "origin_public_cloud_region",
    "modified_on": null,
    "value": []
  },
  "success": true
}
```

- `errors` (`origin-cloud-regions-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-list.response.200.errors.message`; string, required)
- `messages` (`origin-cloud-regions-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-list.response.200.messages.message`; string, required)
- `success` (`origin-cloud-regions-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`origin-cloud-regions-list.response.200.result`; object, optional) — Response result for a list of origin cloud region mappings.
  - `editable` (`origin-cloud-regions-list.response.200.result.editable`; boolean, required) — Whether the setting can be modified by the current user.
  - `id` (`origin-cloud-regions-list.response.200.result.id`; string, required)
    - one of `"origin_public_cloud_region"` · example: `"origin_public_cloud_region"`
  - `value` (`origin-cloud-regions-list.response.200.result.value`; array of object, required)
    - `origin-ip` (`origin-cloud-regions-list.response.200.result.value.origin-ip`; string, required) — The origin IP address (IPv4 or IPv6, canonicalized).
      - example: `"192.0.2.1"`
    - `region` (`origin-cloud-regions-list.response.200.result.value.region`; string, required) — Cloud vendor region identifier.
      - example: `"us-east-1"`
    - `vendor` (`origin-cloud-regions-list.response.200.result.value.vendor`; string, required) — Cloud vendor hosting the origin.
      - one of `"aws"`, `"azure"`, `"gcp"`, `"oci"` · example: `"aws"`
    - `modified_on` (`origin-cloud-regions-list.response.200.result.value.modified_on`; string, optional) — Time this mapping was last modified.
      - format: `date-time`
  - `modified_on` (`origin-cloud-regions-list.response.200.result.modified_on`; string, optional, nullable) — Time the mapping set was last modified. Null when no mappings exist.
    - format: `date-time`

### 4XX

List origin cloud region mappings failure.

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

- `errors` (`origin-cloud-regions-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`origin-cloud-regions-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`origin-cloud-regions-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`origin-cloud-regions-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/origin-cloud-regions/methods/list-v1/index.md
