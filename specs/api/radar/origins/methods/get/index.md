---
title: "Get Origin details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Origin details

Path: API Reference › Radar › Origins

`GET /radar/origins/{slug}`

URL: `https://api.cloudflare.com/client/v4/radar/origins/{slug}`

Retrieves the requested origin information with its regions.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `slug` (`radar-get-origin-details.path.slug`; string, required) — Origin slug.
  - one of `"AMAZON"`, `"GOOGLE"`, `"MICROSOFT"`, `"ORACLE"` · example: `"AMAZON"`

## Query parameters

- `format` (`radar-get-origin-details.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar origins get <slug>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/origins/$SLUG \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "origin": {
      "regions": [
        {
          "region": "us-east-1"
        }
      ],
      "slug": "amazon"
    }
  },
  "success": true
}
```

- `result` (`radar-get-origin-details.response.200.result`; object, required)
  - `origin` (`radar-get-origin-details.response.200.result.origin`; object, required)
    - `regions` (`radar-get-origin-details.response.200.result.origin.regions`; array of object, required)
      - `region` (`radar-get-origin-details.response.200.result.origin.regions.region`; string, required) — The region code.
        - example: `"us-east-1"`
    - `slug` (`radar-get-origin-details.response.200.result.origin.slug`; string, required) — The origin slug.
      - example: `"amazon"`
- `success` (`radar-get-origin-details.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-origin-details.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/origins/methods/get/index.md
