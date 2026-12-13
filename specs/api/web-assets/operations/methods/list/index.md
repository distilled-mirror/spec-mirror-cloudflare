---
title: "List web and API operations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List web and API operations

Path: API Reference › Web Assets › Operations

`GET /zones/{zone_id}/api_gateway/operations`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/operations`

Lists web and API operations tracked for the zone, including each operation's method, path, and feature configuration.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Query parameters

- `page` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.query.per_page`; integer, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `order` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.query.order`; string, optional) — Field to order by. When requesting a feature, the feature keys are available for ordering as well, e.g., `thresholds.suggested_threshold`.
  - one of `"method"`, `"host"`, `"endpoint"`, `"thresholds.$key"` · example: `"method"`
- `direction` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.query.direction`; string, optional) — Direction to order results.
  - one of `"asc"`, `"desc"` · example: `"desc"`
- `host` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.query.host`; array of string, optional) — Filter results to only include the specified hosts.
- `method` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.query.method`; array of string, optional) — Filter results to only include the specified HTTP methods.
- `endpoint` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.query.endpoint`; string, optional) — Filter results to only include endpoints containing this pattern.
  - example: `"/api/v1"`
- `feature` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.query.feature`; array of string, optional) — Add feature(s) to the results. The feature name that is given here corresponds to the resulting feature object. Have a look at the top-level object description for more details on the specific meaning.
  - example: `["thresholds"]`

## Code samples

### cf CLI

```cf
cf web-assets operations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/operations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const operationListResponse of client.apiGateway.operations.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(operationListResponse.operation_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.api_gateway.operations.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.operation_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/api_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.APIGateway.Operations.List(context.TODO(), api_gateway.OperationListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_api_shield_operation" "example_api_shield_operation" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  operation_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  feature = ["thresholds"]
  with_schemas = true
}

data "cloudflare_api_shield_operations" "example_api_shield_operations" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  direction = "desc"
  endpoint = "/api/v1"
  feature = ["thresholds"]
  host = ["api.cloudflare.com"]
  method = ["GET"]
  order = "method"
}
```

## Responses

### 200

Retrieve information about all operations on a zone response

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

- `errors` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.result`; array of unknown, required)
  - `endpoint` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.result.endpoint`; string, required) — The endpoint which can contain path parameter templates in curly braces, each will be replaced from left to right with {varN}, starting with {var1}, during insertion. This will further be Cloudflare-normalized upon insertion. See: https://developers.cloudflare.com/rules/normalization/how-it-works/.
    - format: `uri-template` · maxLength: `4096` · pattern: `^/.*$` · example: `"/api/v1/users/{var1}"`
  - `host` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.result.host`; string, required) — RFC3986-compliant host.
    - format: `hostname` · maxLength: `255` · example: `"www.example.com"`
  - `method` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.result.method`; string, required) — The HTTP method used to access the endpoint.
    - one of `"GET"`, `"POST"`, `"HEAD"`, `"OPTIONS"`, `"PUT"`, `"DELETE"`, `"CONNECT"`, `"PATCH"`, `"TRACE"` · example: `"GET"`
  - `last_updated` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.result.last_updated`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `operation_id` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.result.operation_id`; string, required) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `features` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.result.features`; api-shield\_operation\_features, optional)
    - any of the following:
      - `api-shield_operation_feature_thresholds`
        - `thresholds` (`api-shield_operation_feature_thresholds.thresholds`; object, optional)
          - `auth_id_tokens` (`api-shield_operation_feature_thresholds.thresholds.auth_id_tokens`; integer, optional) — The total number of auth-ids seen across this calculation.
          - `data_points` (`api-shield_operation_feature_thresholds.thresholds.data_points`; integer, optional) — The number of data points used for the threshold suggestion calculation.
          - `last_updated` (`api-shield_operation_feature_thresholds.thresholds.last_updated`; string, optional)
            - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
          - `p50` (`api-shield_operation_feature_thresholds.thresholds.p50`; integer, optional) — The p50 quantile of requests (in period_seconds).
          - `p90` (`api-shield_operation_feature_thresholds.thresholds.p90`; integer, optional) — The p90 quantile of requests (in period_seconds).
          - `p99` (`api-shield_operation_feature_thresholds.thresholds.p99`; integer, optional) — The p99 quantile of requests (in period_seconds).
          - `period_seconds` (`api-shield_operation_feature_thresholds.thresholds.period_seconds`; integer, optional) — The period over which this threshold is suggested.
          - `requests` (`api-shield_operation_feature_thresholds.thresholds.requests`; integer, optional) — The estimated number of requests covered by these calculations.
          - `suggested_threshold` (`api-shield_operation_feature_thresholds.thresholds.suggested_threshold`; integer, optional) — The suggested threshold in requests done by the same auth_id or period_seconds.
      - `api-shield_operation_feature_parameter_schemas`
        - `parameter_schemas` (`api-shield_operation_feature_parameter_schemas.parameter_schemas`; object, required)
          - `last_updated` (`api-shield_operation_feature_parameter_schemas.parameter_schemas.last_updated`; string, optional)
            - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
          - `parameter_schemas` (`api-shield_operation_feature_parameter_schemas.parameter_schemas.parameter_schemas`; object, optional) — An operation schema object containing a response.
            - example: `{"parameters":[{"description":"Sufficient requests have been observed for this parameter to provide high confidence in this parameter schema.","in":"path","name":"var1","required":true,"schema":{"type":"integer","maximum":10,"minimum":1}}],"responses":null}`
            - `parameters` (`api-shield_operation_feature_parameter_schemas.parameter_schemas.parameter_schemas.parameters`; array of object, optional) — An array containing the learned parameter schemas.
              - example: `[{"description":"Sufficient requests have been observed for this parameter to provide high confidence in this parameter schema.","in":"path","name":"var1","required":true,"schema":{"type":"integer","maximum":10,"minimum":1}}]`
            - `responses` (`api-shield_operation_feature_parameter_schemas.parameter_schemas.parameter_schemas.responses`; object, optional, nullable) — An empty response object. This field is required to yield a valid operation schema.
      - `api-shield_operation_feature_api_routing`
        - `api_routing` (`api-shield_operation_feature_api_routing.api_routing`; object, optional) — API Routing settings on endpoint.
          - `last_updated` (`api-shield_operation_feature_api_routing.api_routing.last_updated`; string, optional)
            - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
          - `route` (`api-shield_operation_feature_api_routing.api_routing.route`; string, optional) — Target route.
            - example: `"https://api.example.com/api/service"`
      - `api-shield_operation_feature_confidence_intervals`
        - `confidence_intervals` (`api-shield_operation_feature_confidence_intervals.confidence_intervals`; object, optional)
          - `last_updated` (`api-shield_operation_feature_confidence_intervals.confidence_intervals.last_updated`; string, optional)
            - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
          - `suggested_threshold` (`api-shield_operation_feature_confidence_intervals.confidence_intervals.suggested_threshold`; object, optional)
            - `confidence_intervals` (`api-shield_operation_feature_confidence_intervals.confidence_intervals.suggested_threshold.confidence_intervals`; object, optional)
              - `p90` (`api-shield_operation_feature_confidence_intervals.confidence_intervals.suggested_threshold.confidence_intervals.p90`; object, optional) — Upper and lower bound for percentile estimate
                - `lower` (`api-shield_operation_feature_confidence_intervals.confidence_intervals.suggested_threshold.confidence_intervals.p90.lower`; number, optional) — Lower bound for percentile estimate
                  - example: `20.5`
                - `upper` (`api-shield_operation_feature_confidence_intervals.confidence_intervals.suggested_threshold.confidence_intervals.p90.upper`; number, optional) — Upper bound for percentile estimate
                  - example: `30.4`
              - `p95` (`api-shield_operation_feature_confidence_intervals.confidence_intervals.suggested_threshold.confidence_intervals.p95`; object, optional) — Upper and lower bound for percentile estimate
                - `lower` (`api-shield_operation_feature_confidence_intervals.confidence_intervals.suggested_threshold.confidence_intervals.p95.lower`; number, optional) — Lower bound for percentile estimate
                  - example: `20.5`
                - `upper` (`api-shield_operation_feature_confidence_intervals.confidence_intervals.suggested_threshold.confidence_intervals.p95.upper`; number, optional) — Upper bound for percentile estimate
                  - example: `30.4`
              - `p99` (`api-shield_operation_feature_confidence_intervals.confidence_intervals.suggested_threshold.confidence_intervals.p99`; object, optional) — Upper and lower bound for percentile estimate
                - `lower` (`api-shield_operation_feature_confidence_intervals.confidence_intervals.suggested_threshold.confidence_intervals.p99.lower`; number, optional) — Lower bound for percentile estimate
                  - example: `20.5`
                - `upper` (`api-shield_operation_feature_confidence_intervals.confidence_intervals.suggested_threshold.confidence_intervals.p99.upper`; number, optional) — Upper bound for percentile estimate
                  - example: `30.4`
            - `mean` (`api-shield_operation_feature_confidence_intervals.confidence_intervals.suggested_threshold.mean`; number, optional) — Suggested threshold.
              - example: `25.5`
      - `api-shield_operation_feature_schema_info`
        - `schema_info` (`api-shield_operation_feature_schema_info.schema_info`; object, optional)
          - `active_schema` (`api-shield_operation_feature_schema_info.schema_info.active_schema`; object, optional) — Schema active on endpoint.
            - `created_at` (`api-shield_operation_feature_schema_info.schema_info.active_schema.created_at`; string, optional)
              - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
            - `id` (`api-shield_operation_feature_schema_info.schema_info.active_schema.id`; string, optional) — UUID.
              - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
            - `name` (`api-shield_operation_feature_schema_info.schema_info.active_schema.name`; string, optional) — Schema file name.
              - example: `"api-endpoints-8694824bf5c04d019edcbf399c03c103-api-discovery.example.com-thresholds.json"`
          - `mitigation_action` (`api-shield_operation_feature_schema_info.schema_info.mitigation_action`; string, optional, nullable) — Action taken on requests failing validation.
            - one of `"none"`, `"log"`, `"block"` · example: `"block"`
- `result_info` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.result_info`; object, optional)
  - `count` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

Retrieve information about all operations on a zone response failure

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

- `errors` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-endpoint-management-retrieve-information-about-all-operations-on-a-zone.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web-assets/operations/methods/list/index.md
