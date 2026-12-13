---
title: "List Hostname Associations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Hostname Associations

Path: API Reference › SSL › Origin TLS Client Auth › Hostname Associations

`GET /zones/{zone_id}/origin_tls_client_auth/hostnames`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/origin_tls_client_auth/hostnames`

List certificate ID - hostname associations for the given zone. Shows which hostnames are associated to which certificates for authenticated origin pulls.

Accepted token permissions (at least one required): `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`per-hostname-authenticated-origin-pull-list-hostname-associations.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`per-hostname-authenticated-origin-pull-list-hostname-associations.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`per-hostname-authenticated-origin-pull-list-hostname-associations.query.per_page`; number, optional) — Number of associations per page.
  - maximum: `1000` · minimum: `1` · default: `50`
- `status` (`per-hostname-authenticated-origin-pull-list-hostname-associations.query.status`; string, optional) — Filter associations by status. Use comma-separated values to filter by multiple statuses, or "all" to include every status. Defaults to "active" if not provided.
  - one of `"active"`, `"pending_deployment"`, `"pending_deletion"`, `"deleted"`, `"deployment_timed_out"`, `"deletion_timed_out"`, `"all"` · example: `"active"`

## Code samples

### cf CLI

```cf
cf ssl origin-tls-client-auth hostname-associations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/origin_tls_client_auth/hostnames \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List Hostname Associations response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 50,
    "total_count": 1,
    "total_pages": 1
  },
  "result": [
    {
      "cert_id": "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60",
      "created_at": "2100-01-01T05:20:00Z",
      "enabled": true,
      "hostname": "app.example.com",
      "status": "active",
      "updated_at": "2100-01-01T05:20:00Z"
    }
  ]
}
```

- `errors` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.errors.message`; string, required)
  - `documentation_url` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.errors.documentation_url`; string, optional)
  - `source` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.errors.source`; object, optional)
    - `pointer` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.errors.source.pointer`; string, optional)
- `messages` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.messages.message`; string, required)
  - `documentation_url` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.messages.documentation_url`; string, optional)
  - `source` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.messages.source`; object, optional)
    - `pointer` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.messages.source.pointer`; string, optional)
- `success` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.result_info`; object, optional)
  - `count` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.result_info.count`; number, optional) — Total results returned based on your search parameters.
    - example: `1`
  - `page` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `50`
  - `total_count` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `1`
  - `total_pages` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.result_info.total_pages`; number, optional) — Total pages available of results.
    - example: `1`
- `result` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.result`; array of object, optional)
  - `cert_id` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.result.cert_id`; string, optional) — Certificate identifier tag.
    - maxLength: `36` · example: `"2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"`
  - `created_at` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.result.created_at`; string, optional) — The time when the certificate was created.
    - format: `date-time` · example: `"2100-01-01T05:20:00Z"`
  - `enabled` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.result.enabled`; boolean, optional, nullable) — Indicates whether hostname-level authenticated origin pulls is enabled. A null value voids the association.
    - example: `true`
  - `hostname` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.result.hostname`; string, optional) — The hostname on the origin for which the client certificate uploaded will be used.
    - maxLength: `255` · example: `"app.example.com"`
  - `status` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.result.status`; string, optional) — Status of the certificate or the association.
    - one of `"initializing"`, `"pending_deployment"`, `"pending_deletion"`, `"active"`, `"deleted"`, `"deployment_timed_out"`, `"deletion_timed_out"` · example: `"active"`
  - `updated_at` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.200.result.updated_at`; string, optional) — The time when the certificate was updated.
    - format: `date-time` · example: `"2100-01-01T05:20:00Z"`

### 4XX

List Hostname Associations response failure.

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 50,
    "total_count": 1,
    "total_pages": 1
  },
  "result": null
}
```

- `errors` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.4XX.result_info`; object, optional)
  - `count` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.4XX.result_info.count`; number, optional) — Total results returned based on your search parameters.
    - example: `1`
  - `page` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `50`
  - `total_count` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `1`
  - `total_pages` (`per-hostname-authenticated-origin-pull-list-hostname-associations.response.4XX.result_info.total_pages`; number, optional) — Total pages available of results.
    - example: `1`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/origin-tls-client-auth/hostname-associations/methods/list/index.md
