---
title: "List Workers Smart Placement Regions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Workers Smart Placement Regions

Path: API Reference › Workers › Placement › Regions

`GET /accounts/{account_id}/workers/placement/regions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/placement/regions`

Returns a list of available placement regions organized by cloud provider. These regions can be used to configure Smart Placement for Workers.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Individual Workers Metadata Read-Only`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Admin`, `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-placement-list-regions.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/placement/regions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List Placement Regions response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "providers": [
      {
        "id": "aws",
        "regions": [
          {
            "id": "us-east-1"
          }
        ]
      }
    ]
  }
}
```

- `errors` (`worker-placement-list-regions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-placement-list-regions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-placement-list-regions.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-placement-list-regions.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-placement-list-regions.response.200.errors.source`; object, optional)
    - `pointer` (`worker-placement-list-regions.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-placement-list-regions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-placement-list-regions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-placement-list-regions.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-placement-list-regions.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-placement-list-regions.response.200.messages.source`; object, optional)
    - `pointer` (`worker-placement-list-regions.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-placement-list-regions.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-placement-list-regions.response.200.result`; object, required)
  - `providers` (`worker-placement-list-regions.response.200.result.providers`; array of object, required) — List of cloud providers with their available regions.
    - `id` (`worker-placement-list-regions.response.200.result.providers.id`; string, required) — The cloud provider identifier.
      - example: `"aws"`
    - `regions` (`worker-placement-list-regions.response.200.result.providers.regions`; array of object, required) — List of regions available for this provider.
      - `id` (`worker-placement-list-regions.response.200.result.providers.regions.id`; string, required) — The region identifier.
        - example: `"us-east-1"`

### 4XX

List Placement Regions response failure.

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

- `errors` (`worker-placement-list-regions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-placement-list-regions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-placement-list-regions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-placement-list-regions.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/placement/regions/methods/list/index.md
