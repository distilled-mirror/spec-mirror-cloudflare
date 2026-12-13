---
title: "List supported cloud vendors and regions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List supported cloud vendors and regions

> **Deprecated.**

Path: API Reference › Cache › Origin Cloud Regions

`GET /zones/{zone_id}/cache/origin_cloud_regions/supported_regions`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/cache/origin_cloud_regions/supported_regions`

Returns the cloud vendors and regions that are valid values for origin cloud region mappings. Each region includes the Tiered Cache upper-tier colocation codes that will be used for cache routing when a mapping targeting that region is active. Requires the zone to have Tiered Cache enabled.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`origin-cloud-regions-supported-regions.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/cache/origin_cloud_regions/supported_regions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List supported cloud vendors and regions response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "obtained_codes": true,
    "vendors": {
      "aws": [
        {
          "name": "us-east-1",
          "upper_tier_colos": [
            "IAD",
            "EWR"
          ]
        },
        {
          "name": "us-west-2",
          "upper_tier_colos": [
            "SEA"
          ]
        }
      ],
      "gcp": [
        {
          "name": "us-central1",
          "upper_tier_colos": [
            "ORD"
          ]
        }
      ]
    }
  },
  "success": true
}
```

- `errors` (`origin-cloud-regions-supported-regions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-supported-regions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-supported-regions.response.200.errors.message`; string, required)
- `messages` (`origin-cloud-regions-supported-regions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`origin-cloud-regions-supported-regions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`origin-cloud-regions-supported-regions.response.200.messages.message`; string, required)
- `success` (`origin-cloud-regions-supported-regions.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`origin-cloud-regions-supported-regions.response.200.result`; object, optional) — Cloud vendors and their supported regions for origin cloud region mappings.
  - `obtained_codes` (`origin-cloud-regions-supported-regions.response.200.result.obtained_codes`; boolean, required) — Whether Cloudflare airport codes (IATA colo identifiers) were successfully resolved for the `upper_tier_colos` field on each region. When `false`, the `upper_tier_colos` arrays may be empty or incomplete.
  - `vendors` (`origin-cloud-regions-supported-regions.response.200.result.vendors`; map of array\<object\>, required) — Map of vendor name to list of supported regions.

### 4XX

List supported cloud vendors and regions failure.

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

- `errors` (`origin-cloud-regions-supported-regions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`origin-cloud-regions-supported-regions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`origin-cloud-regions-supported-regions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`origin-cloud-regions-supported-regions.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/cache/origin-cloud-regions/methods/supported-regions-v1/index.md
