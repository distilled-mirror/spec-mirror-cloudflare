---
title: "Preview a token validation rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Preview a token validation rule

Path: API Reference › API Security › Token Validation › Rules

`POST /zones/{zone_id}/token_validation/rules/preview`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/token_validation/rules/preview`

Returns zone operations annotated as included or excluded to preview the rule's coverage before creation.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`token-validation-rules-preview.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Query parameters

- `per_page` (`token-validation-rules-preview.query.per_page`; integer, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `page` (`token-validation-rules-preview.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `state` (`token-validation-rules-preview.query.state`; array of string, optional)
  - example: `["included,excluded"]`
- `host` (`token-validation-rules-preview.query.host`; array of string, optional) — Filter operations by host.
- `hostname` (`token-validation-rules-preview.query.hostname`; array of string, optional) — Filter operations by host.
- `method` (`token-validation-rules-preview.query.method`; array of string, optional) — Filter operations by method.
- `endpoint` (`token-validation-rules-preview.query.endpoint`; array of string, optional) — Filter operations by endpoint. Allows substring matching.

## Request body

_Required._

- `exclude` (`token-validation-rules-preview.exclude`; array of object, optional, nullable) — Ignore operations that were otherwise included by `include`.
  - `operation_ids` (`token-validation-rules-preview.exclude.operation_ids`; array of unknown, optional) — Excluded operation IDs.
    - maxLength: `36` · minLength: `36` · example: `["f9c5615e-fe15-48ce-bec6-cfc1946f1bec","56828eae-035a-4396-ba07-51c66d680a04"]`
- `include` (`token-validation-rules-preview.include`; array of object, optional, nullable) — Select all matching operations.
  - `host` (`token-validation-rules-preview.include.host`; array of string, optional) — Included hostnames.
    - format: `hostname` · maxLength: `255` · example: `["v1.example.com","v2.example.com"]`

## Example request

```json
{
  "exclude": [
    {
      "operation_ids": [
        "f9c5615e-fe15-48ce-bec6-cfc1946f1bec",
        "56828eae-035a-4396-ba07-51c66d680a04"
      ]
    }
  ],
  "include": [
    {
      "host": [
        "v1.example.com",
        "v2.example.com"
      ]
    }
  ]
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/token_validation/rules/preview \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

OK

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
  "result": {
    "available_hosts": [
      "www.example.com"
    ],
    "excluded": 40,
    "ignored": 10,
    "included": 50,
    "operations": [
      {
        "endpoint": "/api/v1/users/{var1}",
        "host": "www.example.com",
        "last_updated": "string",
        "method": "GET",
        "operation_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "state": "included"
      }
    ],
    "selected_hosts": [
      "www.example.com"
    ],
    "total": 100
  }
}
```

- `errors` (`token-validation-rules-preview.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-rules-preview.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-rules-preview.response.200.errors.message`; string, required)
  - `documentation_url` (`token-validation-rules-preview.response.200.errors.documentation_url`; string, optional)
  - `source` (`token-validation-rules-preview.response.200.errors.source`; object, optional)
    - `pointer` (`token-validation-rules-preview.response.200.errors.source.pointer`; string, optional)
- `messages` (`token-validation-rules-preview.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-rules-preview.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-rules-preview.response.200.messages.message`; string, required)
  - `documentation_url` (`token-validation-rules-preview.response.200.messages.documentation_url`; string, optional)
  - `source` (`token-validation-rules-preview.response.200.messages.source`; object, optional)
    - `pointer` (`token-validation-rules-preview.response.200.messages.source.pointer`; string, optional)
- `success` (`token-validation-rules-preview.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`token-validation-rules-preview.response.200.result`; object, required)
  - `available_hosts` (`token-validation-rules-preview.response.200.result.available_hosts`; array of string, optional) — All hostnames on zone used by operations
    - format: `hostname` · maxLength: `255`
  - `excluded` (`token-validation-rules-preview.response.200.result.excluded`; integer, optional) — Number of operations with `excluded` `state`
    - example: `40`
  - `ignored` (`token-validation-rules-preview.response.200.result.ignored`; integer, optional) — Number of operations with `ignored` `state`
    - example: `10`
  - `included` (`token-validation-rules-preview.response.200.result.included`; integer, optional) — Number of operations with `included` `state`
    - example: `50`
  - `operations` (`token-validation-rules-preview.response.200.result.operations`; array of object, optional)
    - `endpoint` (`token-validation-rules-preview.response.200.result.operations.endpoint`; string, optional) — The endpoint which can contain path parameter templates in curly braces, each will be replaced from left to right with {varN}, starting with {var1}, during insertion. This will further be Cloudflare-normalized upon insertion. See: https://developers.cloudflare.com/rules/normalization/how-it-works/.
      - format: `uri-template` · maxLength: `4096` · pattern: `^/.*$` · example: `"/api/v1/users/{var1}"`
    - `host` (`token-validation-rules-preview.response.200.result.operations.host`; string, optional) — RFC3986-compliant host.
      - format: `hostname` · maxLength: `255` · example: `"www.example.com"`
    - `last_updated` (`token-validation-rules-preview.response.200.result.operations.last_updated`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `method` (`token-validation-rules-preview.response.200.result.operations.method`; string, optional) — The HTTP method used to access the endpoint.
      - one of `"GET"`, `"POST"`, `"HEAD"`, `"OPTIONS"`, `"PUT"`, `"DELETE"`, `"CONNECT"`, `"PATCH"`, `"TRACE"` · example: `"GET"`
    - `operation_id` (`token-validation-rules-preview.response.200.result.operations.operation_id`; string, optional) — UUID.
      - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `state` (`token-validation-rules-preview.response.200.result.operations.state`; string, optional) — Details how `selector` interacted with an operation: - `included` operations are included by `selector` and will be covered by the Token Validation Rule - `excluded` operations are excluded by `selector` and will not be covered by the Token Validation Rule - `ignored` operations are not included by `selector` and will not be covered by the Token Validation Rule
      - one of `"included"`, `"excluded"`, `"ignored"` · example: `"included"`
  - `selected_hosts` (`token-validation-rules-preview.response.200.result.selected_hosts`; array of string, optional) — Hostnames of `included` operations
    - format: `hostname` · maxLength: `255`
  - `total` (`token-validation-rules-preview.response.200.result.total`; integer, optional) — Number of operations on zone
    - example: `100`
- `result_info` (`token-validation-rules-preview.response.200.result_info`; object, optional)
  - `count` (`token-validation-rules-preview.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`token-validation-rules-preview.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`token-validation-rules-preview.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`token-validation-rules-preview.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`token-validation-rules-preview.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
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

- `errors` (`token-validation-rules-preview.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`token-validation-rules-preview.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`token-validation-rules-preview.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`token-validation-rules-preview.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/token-validation/rules/methods/preview/index.md
