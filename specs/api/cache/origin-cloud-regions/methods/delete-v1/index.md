---
title: "Delete an origin cloud region mapping"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an origin cloud region mapping

> **Deprecated.**

Path: API Reference › Cache › Origin Cloud Regions

`DELETE /zones/{zone_id}/cache/origin_cloud_regions/{origin_ip}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/cache/origin_cloud_regions/{origin_ip}`

Removes the cloud region mapping for a single origin IP address. The IP path parameter is normalized before lookup. Returns the deleted entry on success. Returns 404 (code 1163) if no mapping exists for the specified IP. When the last mapping for the zone is removed the underlying rule record is also deleted.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`origin-cloud-regions-delete.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `origin_ip` (`origin-cloud-regions-delete.path.origin_ip`; string, required) — Origin IP address whose mapping should be deleted.
  - example: `"192.0.2.1"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/cache/origin_cloud_regions/$ORIGIN_IP \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete origin cloud region mapping response.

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

- `errors` (`origin-cloud-regions-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-delete.response.200.errors.message`; string, required)
- `messages` (`origin-cloud-regions-delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-delete.response.200.messages.message`; string, required)
- `success` (`origin-cloud-regions-delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`origin-cloud-regions-delete.response.200.result`; object, optional) — Response result for a single origin cloud region mapping.
  - `editable` (`origin-cloud-regions-delete.response.200.result.editable`; boolean, required) — Whether the setting can be modified by the current user.
  - `id` (`origin-cloud-regions-delete.response.200.result.id`; string, required)
    - one of `"origin_public_cloud_region"` · example: `"origin_public_cloud_region"`
  - `value` (`origin-cloud-regions-delete.response.200.result.value`; object, required) — A single origin IP-to-cloud-region mapping.
    - `origin-ip` (`origin-cloud-regions-delete.response.200.result.value.origin-ip`; string, required) — The origin IP address (IPv4 or IPv6, canonicalized).
      - example: `"192.0.2.1"`
    - `region` (`origin-cloud-regions-delete.response.200.result.value.region`; string, required) — Cloud vendor region identifier.
      - example: `"us-east-1"`
    - `vendor` (`origin-cloud-regions-delete.response.200.result.value.vendor`; string, required) — Cloud vendor hosting the origin.
      - one of `"aws"`, `"azure"`, `"gcp"`, `"oci"` · example: `"aws"`
    - `modified_on` (`origin-cloud-regions-delete.response.200.result.value.modified_on`; string, optional) — Time this mapping was last modified.
      - format: `date-time`
  - `modified_on` (`origin-cloud-regions-delete.response.200.result.modified_on`; string, optional) — Time the mapping was last modified.
    - format: `date-time`

### 4XX

Delete origin cloud region mapping failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1142,
      "message": "Unable to retrieve origin_public_cloud_region setting value. The zone setting does not exist."
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`origin-cloud-regions-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`origin-cloud-regions-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`origin-cloud-regions-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`origin-cloud-regions-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/origin-cloud-regions/methods/delete-v1/index.md
