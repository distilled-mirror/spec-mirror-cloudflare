---
title: "Retrieve all operations from the schema"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieve all operations from the schema

Path: API Reference › API Security › Schema Validation › Schemas › Operations

`GET /zones/{zone_id}/schema_validation/schemas/{schema_id}/operations`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/schema_validation/schemas/{schema_id}/operations`

Retrieves all operations from the schema. Operations that already exist in API Shield Endpoint Management will be returned as full operations.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`schema-validation-extract-operations-from-schema.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `schema_id` (`schema-validation-extract-operations-from-schema.path.schema_id`; string, required) — The unique identifier of the schema
  - format: `uuid` · maxLength: `36` · minLength: `36`

## Query parameters

- `feature` (`schema-validation-extract-operations-from-schema.query.feature`; array of string, optional) — Add feature(s) to the results. The feature name that is given here corresponds to the resulting feature object. Have a look at the top-level object description for more details on the specific meaning.
  - example: `["thresholds"]`
- `host` (`schema-validation-extract-operations-from-schema.query.host`; array of string, optional) — Filter results to only include the specified hosts.
- `method` (`schema-validation-extract-operations-from-schema.query.method`; array of string, optional) — Filter results to only include the specified HTTP methods.
- `endpoint` (`schema-validation-extract-operations-from-schema.query.endpoint`; string, optional) — Filter results to only include endpoints containing this pattern.
  - example: `"/api/v1"`
- `page` (`schema-validation-extract-operations-from-schema.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`schema-validation-extract-operations-from-schema.query.per_page`; integer, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `operation_status` (`schema-validation-extract-operations-from-schema.query.operation_status`; string, optional) — Filter results by whether operations exist in Web Asset Management or not. `new` will just return operations from the schema that do not exist otherwise. `existing` will just return operations from the schema that already exist.
  - one of `"new"`, `"existing"` · example: `"new"`

## Code samples

### cf CLI

```cf
cf api-security schema-validation schemas operations list \
    --schema-id <schema-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/schema_validation/schemas/$SCHEMA_ID/operations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

All operations in the schema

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
      "endpoint": "/api/v1/users/{var1}",
      "host": "www.example.com",
      "method": "GET",
      "last_updated": "string",
      "operation_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ]
}
```

- `errors` (`schema-validation-extract-operations-from-schema.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-extract-operations-from-schema.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-extract-operations-from-schema.response.200.errors.message`; string, required)
  - `documentation_url` (`schema-validation-extract-operations-from-schema.response.200.errors.documentation_url`; string, optional)
  - `source` (`schema-validation-extract-operations-from-schema.response.200.errors.source`; object, optional)
    - `pointer` (`schema-validation-extract-operations-from-schema.response.200.errors.source.pointer`; string, optional)
- `messages` (`schema-validation-extract-operations-from-schema.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-extract-operations-from-schema.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-extract-operations-from-schema.response.200.messages.message`; string, required)
  - `documentation_url` (`schema-validation-extract-operations-from-schema.response.200.messages.documentation_url`; string, optional)
  - `source` (`schema-validation-extract-operations-from-schema.response.200.messages.source`; object, optional)
    - `pointer` (`schema-validation-extract-operations-from-schema.response.200.messages.source.pointer`; string, optional)
- `success` (`schema-validation-extract-operations-from-schema.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`schema-validation-extract-operations-from-schema.response.200.result`; array\<any of\>, required)
  - every option has:
    - `endpoint` (`<option>.endpoint`; string, required) — The endpoint which can contain path parameter templates in curly braces, each will be replaced from left to right with {varN}, starting with {var1}, during insertion. This will further be Cloudflare-normalized upon insertion. See: https://developers.cloudflare.com/rules/normalization/how-it-works/.
      - format: `uri-template` · maxLength: `4096` · pattern: `^/.*$` · example: `"/api/v1/users/{var1}"`
    - `host` (`<option>.host`; string, required) — RFC3986-compliant host.
      - format: `hostname` · maxLength: `255` · example: `"www.example.com"`
    - `method` (`<option>.method`; string, required) — The HTTP method used to access the endpoint.
      - one of `"GET"`, `"POST"`, `"HEAD"`, `"OPTIONS"`, `"PUT"`, `"DELETE"`, `"CONNECT"`, `"PATCH"`, `"TRACE"` · example: `"GET"`
  - any of the following, each adding:
    - `api-shield_operation`
      - `last_updated` (`api-shield_operation.last_updated`; string, required)
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
      - `operation_id` (`api-shield_operation.operation_id`; string, required) — UUID.
        - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
      - `features` (`api-shield_operation.features`; api-shield\_operation\_features, optional)
        - any of the following: `api-shield_operation_feature_thresholds`, `api-shield_operation_feature_parameter_schemas`, `api-shield_operation_feature_api_routing`, `api-shield_operation_feature_confidence_intervals`, `api-shield_operation_feature_schema_info`
    - `api-shield_basic_operation`
- `result_info` (`schema-validation-extract-operations-from-schema.response.200.result_info`; object, optional)
  - `count` (`schema-validation-extract-operations-from-schema.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`schema-validation-extract-operations-from-schema.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`schema-validation-extract-operations-from-schema.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`schema-validation-extract-operations-from-schema.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`schema-validation-extract-operations-from-schema.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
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

- `errors` (`schema-validation-extract-operations-from-schema.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`schema-validation-extract-operations-from-schema.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`schema-validation-extract-operations-from-schema.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`schema-validation-extract-operations-from-schema.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/schemas/operations/methods/list/index.md
