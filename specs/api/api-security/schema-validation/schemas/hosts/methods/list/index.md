---
title: "List hosts covered by uploaded schemas"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List hosts covered by uploaded schemas

Path: API Reference › API Security › Schema Validation › Schemas › Hosts

`GET /zones/{zone_id}/schema_validation/schemas/hosts`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/schema_validation/schemas/hosts`

Lists all unique hosts found in uploaded OpenAPI schemas for the zone.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`schema-validation-list-schema-hosts.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Query parameters

- `page` (`schema-validation-list-schema-hosts.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`schema-validation-list-schema-hosts.query.per_page`; integer, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`

## Code samples

### cf CLI

```cf
cf api-security schema-validation schemas hosts list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/schema_validation/schemas/hosts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Success

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "created_at": "string",
      "hosts": [
        "string"
      ],
      "name": "petstore schema",
      "schema_id": "9c37f32d-8308-4815-9b0d-83fa3c1b25f9"
    }
  ]
}
```

- `errors` (`schema-validation-list-schema-hosts.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-list-schema-hosts.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-list-schema-hosts.response.200.errors.message`; string, required)
  - `documentation_url` (`schema-validation-list-schema-hosts.response.200.errors.documentation_url`; string, optional)
  - `source` (`schema-validation-list-schema-hosts.response.200.errors.source`; object, optional)
    - `pointer` (`schema-validation-list-schema-hosts.response.200.errors.source.pointer`; string, optional)
- `messages` (`schema-validation-list-schema-hosts.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-list-schema-hosts.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-list-schema-hosts.response.200.messages.message`; string, required)
  - `documentation_url` (`schema-validation-list-schema-hosts.response.200.messages.documentation_url`; string, optional)
  - `source` (`schema-validation-list-schema-hosts.response.200.messages.source`; object, optional)
    - `pointer` (`schema-validation-list-schema-hosts.response.200.messages.source.pointer`; string, optional)
- `success` (`schema-validation-list-schema-hosts.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`schema-validation-list-schema-hosts.response.200.result`; array of object, required)
  - `created_at` (`schema-validation-list-schema-hosts.response.200.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `hosts` (`schema-validation-list-schema-hosts.response.200.result.hosts`; array of string, required) — Hosts serving the schema, e.g zone.host.com
  - `name` (`schema-validation-list-schema-hosts.response.200.result.name`; string, required) — Name of the schema
    - example: `"petstore schema"`
  - `schema_id` (`schema-validation-list-schema-hosts.response.200.result.schema_id`; string, required) — A unique identifier of this schema
    - format: `uuid` · maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `result_info` (`schema-validation-list-schema-hosts.response.200.result_info`; object, optional)
  - `count` (`schema-validation-list-schema-hosts.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`schema-validation-list-schema-hosts.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`schema-validation-list-schema-hosts.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`schema-validation-list-schema-hosts.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`schema-validation-list-schema-hosts.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

Failure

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

- `errors` (`schema-validation-list-schema-hosts.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`schema-validation-list-schema-hosts.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`schema-validation-list-schema-hosts.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`schema-validation-list-schema-hosts.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/schemas/hosts/methods/list/index.md
