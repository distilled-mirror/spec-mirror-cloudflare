---
title: "Batch create or update origin cloud region mappings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Batch create or update origin cloud region mappings

> **Deprecated.**

Path: API Reference › Cache › Origin Cloud Regions

`PATCH /zones/{zone_id}/cache/origin_cloud_regions/batch`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/cache/origin_cloud_regions/batch`

Adds or updates up to 100 IP-to-cloud-region mappings in a single request. Each item is validated independently — valid items are applied and invalid items are returned in the `failed` array. The vendor and region for every item are validated against the list from `GET /zones/{zone_id}/cache/origin_cloud_regions/supported_regions`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`origin-cloud-regions-batch-upsert.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `ip` (`origin-cloud-regions-batch-upsert.ip`; string, required) — Origin IP address (IPv4 or IPv6). Normalized to canonical form before storage (RFC 5952 for IPv6).
  - example: `"192.0.2.1"`
- `region` (`origin-cloud-regions-batch-upsert.region`; string, required) — Cloud vendor region identifier. Must be a valid region for the specified vendor as returned by the supported_regions endpoint.
  - example: `"us-east-1"`
- `vendor` (`origin-cloud-regions-batch-upsert.vendor`; string, required) — Cloud vendor hosting the origin. Must be one of the supported vendors.
  - one of `"aws"`, `"azure"`, `"gcp"`, `"oci"` · example: `"aws"`

## Example requests

### batch_patch

```json
[
  {
    "ip": "192.0.2.1",
    "region": "us-east-1",
    "vendor": "aws"
  },
  {
    "ip": "2001:db8::1",
    "region": "us-central1",
    "vendor": "gcp"
  }
]
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/cache/origin_cloud_regions/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"ip":"192.0.2.1","region":"us-east-1","vendor":"aws"},{"ip":"2001:db8::1","region":"us-central1","vendor":"gcp"}]'
```

## Responses

### 200

Batch create or update origin cloud region mappings successful.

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
      "failed": [],
      "succeeded": [
        {
          "origin-ip": "192.0.2.1",
          "region": "us-east-1",
          "vendor": "aws"
        },
        {
          "origin-ip": "2001:db8::1",
          "region": "us-central1",
          "vendor": "gcp"
        }
      ]
    }
  },
  "success": true
}
```

- `errors` (`origin-cloud-regions-batch-upsert.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-batch-upsert.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-batch-upsert.response.200.errors.message`; string, required)
- `messages` (`origin-cloud-regions-batch-upsert.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-batch-upsert.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-batch-upsert.response.200.messages.message`; string, required)
- `success` (`origin-cloud-regions-batch-upsert.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`origin-cloud-regions-batch-upsert.response.200.result`; object, optional) — Response result for a batch origin cloud region operation.
  - `editable` (`origin-cloud-regions-batch-upsert.response.200.result.editable`; boolean, required) — Whether the setting can be modified by the current user.
  - `id` (`origin-cloud-regions-batch-upsert.response.200.result.id`; string, required)
    - one of `"origin_public_cloud_region"` · example: `"origin_public_cloud_region"`
  - `value` (`origin-cloud-regions-batch-upsert.response.200.result.value`; object, required)
    - `failed` (`origin-cloud-regions-batch-upsert.response.200.result.value.failed`; array of object, required) — Items that could not be applied, with error details.
      - `origin-ip` (`origin-cloud-regions-batch-upsert.response.200.result.value.failed.origin-ip`; string, required) — The origin IP address for this item.
        - example: `"192.0.2.1"`
      - `error` (`origin-cloud-regions-batch-upsert.response.200.result.value.failed.error`; string, optional) — Error message explaining why the item failed. Present only on failed items.
      - `region` (`origin-cloud-regions-batch-upsert.response.200.result.value.failed.region`; string, optional) — Cloud vendor region identifier. Present on succeeded items for patch operations.
        - example: `"us-east-1"`
      - `vendor` (`origin-cloud-regions-batch-upsert.response.200.result.value.failed.vendor`; string, optional) — Cloud vendor identifier. Present on succeeded items for patch operations.
        - example: `"aws"`
    - `succeeded` (`origin-cloud-regions-batch-upsert.response.200.result.value.succeeded`; array of object, required) — Items that were successfully applied.
      - `origin-ip` (`origin-cloud-regions-batch-upsert.response.200.result.value.succeeded.origin-ip`; string, required) — The origin IP address for this item.
        - example: `"192.0.2.1"`
      - `error` (`origin-cloud-regions-batch-upsert.response.200.result.value.succeeded.error`; string, optional) — Error message explaining why the item failed. Present only on failed items.
      - `region` (`origin-cloud-regions-batch-upsert.response.200.result.value.succeeded.region`; string, optional) — Cloud vendor region identifier. Present on succeeded items for patch operations.
        - example: `"us-east-1"`
      - `vendor` (`origin-cloud-regions-batch-upsert.response.200.result.value.succeeded.vendor`; string, optional) — Cloud vendor identifier. Present on succeeded items for patch operations.
        - example: `"aws"`
  - `modified_on` (`origin-cloud-regions-batch-upsert.response.200.result.modified_on`; string, optional, nullable) — Time the mapping set was last modified. Null when no items were successfully applied.
    - format: `date-time`

### 4XX

Batch create or update origin cloud region mappings failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1164,
      "message": "Maximum number of IP mappings configured for zone."
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`origin-cloud-regions-batch-upsert.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`origin-cloud-regions-batch-upsert.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`origin-cloud-regions-batch-upsert.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`origin-cloud-regions-batch-upsert.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

Batch create or update origin cloud region mappings internal error.

#### Example

```json
{
  "errors": [
    {
      "code": 1140,
      "message": "Unable to update origin_public_cloud_region setting value. Internal error."
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`origin-cloud-regions-batch-upsert.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`origin-cloud-regions-batch-upsert.response.5XX.messages`; array of object, required)
  - example: `[]`
- `result` (`origin-cloud-regions-batch-upsert.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`origin-cloud-regions-batch-upsert.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/origin-cloud-regions/methods/bulk-edit-v1/index.md
