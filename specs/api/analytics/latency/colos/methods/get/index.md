---
title: "Argo Analytics for a zone at different PoPs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Argo Analytics for a zone at different PoPs

Path: API Reference › Analytics › Latency › Colos

`GET /zones/{zone_id}/analytics/latency/colos`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/analytics/latency/colos`

Retrieves Argo Smart Routing analytics broken down by geographic points of presence (PoPs). Shows latency improvements and routing efficiency per location.

Accepted token permissions (at least one required): `Analytics Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`argo-analytics-for-geolocation-argo-analytics-for-a-zone-at-different-po-ps.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf analytics latency colos get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/analytics/latency/colos \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Argo Analytics for a zone at different PoPs response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`argo-analytics-for-geolocation-argo-analytics-for-a-zone-at-different-po-ps.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`argo-analytics-for-geolocation-argo-analytics-for-a-zone-at-different-po-ps.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`argo-analytics-for-geolocation-argo-analytics-for-a-zone-at-different-po-ps.response.200.errors.message`; string, required)
- `messages` (`argo-analytics-for-geolocation-argo-analytics-for-a-zone-at-different-po-ps.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`argo-analytics-for-geolocation-argo-analytics-for-a-zone-at-different-po-ps.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`argo-analytics-for-geolocation-argo-analytics-for-a-zone-at-different-po-ps.response.200.messages.message`; string, required)
- `result` (`argo-analytics-for-geolocation-argo-analytics-for-a-zone-at-different-po-ps.response.200.result`; object, required)
- `success` (`argo-analytics-for-geolocation-argo-analytics-for-a-zone-at-different-po-ps.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Argo Analytics for a zone at different PoPs response failure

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

- `errors` (`argo-analytics-for-geolocation-argo-analytics-for-a-zone-at-different-po-ps.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`argo-analytics-for-geolocation-argo-analytics-for-a-zone-at-different-po-ps.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`argo-analytics-for-geolocation-argo-analytics-for-a-zone-at-different-po-ps.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`argo-analytics-for-geolocation-argo-analytics-for-a-zone-at-different-po-ps.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/analytics/latency/colos/methods/get/index.md
