---
title: "List Origins"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Origins

Path: API Reference › Radar › Origins

`GET /radar/origins`

URL: `https://api.cloudflare.com/client/v4/radar/origins`

Retrieves a list of origins with their regions.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `limit` (`radar-get-origins.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `offset` (`radar-get-origins.query.offset`; integer, optional) — Skips the specified number of objects before fetching the results.
  - minimum: `0` · example: `0`
- `format` (`radar-get-origins.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar origins list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/origins \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "origins": [
      {
        "regions": [
          {
            "region": "us-east-1"
          }
        ],
        "slug": "amazon"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-origins.response.200.result`; object, required)
  - `origins` (`radar-get-origins.response.200.result.origins`; array of object, required)
    - `regions` (`radar-get-origins.response.200.result.origins.regions`; array of object, required)
      - `region` (`radar-get-origins.response.200.result.origins.regions.region`; string, required) — The region code.
        - example: `"us-east-1"`
    - `slug` (`radar-get-origins.response.200.result.origins.slug`; string, required) — The origin slug.
      - example: `"amazon"`
- `success` (`radar-get-origins.response.200.success`; boolean, required)
  - example: `true`

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`radar-get-origins.response.400.errors`; array of object, required)
  - `message` (`radar-get-origins.response.400.errors.message`; string, required)
- `result` (`radar-get-origins.response.400.result`; object, required)
- `success` (`radar-get-origins.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/origins/methods/list/index.md
