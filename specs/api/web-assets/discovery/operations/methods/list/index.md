---
title: "List discovered web and API operations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List discovered web and API operations

Path: API Reference › Web Assets › Discovery › Operations

`GET /zones/{zone_id}/api_gateway/discovery/operations`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/discovery/operations`

Returns the latest web and API operations discovered from zone traffic.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Query parameters

- `page` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.query.per_page`; integer, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `host` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.query.host`; array of string, optional) — Filter results to only include the specified hosts.
- `method` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.query.method`; array of string, optional) — Filter results to only include the specified HTTP methods.
- `endpoint` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.query.endpoint`; string, optional) — Filter results to only include endpoints containing this pattern.
  - example: `"/api/v1"`
- `direction` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.query.direction`; string, optional) — Direction to order results.
  - one of `"asc"`, `"desc"` · example: `"desc"`
- `order` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.query.order`; string, optional) — Field to order by
  - one of `"host"`, `"method"`, `"endpoint"`, `"traffic_stats.requests"`, `"traffic_stats.last_updated"` · example: `"method"`
- `diff` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.query.diff`; boolean, optional) — When `true`, only return API Discovery results that are not saved into API Shield Endpoint Management
- `origin` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.query.origin`; string, optional) — Filter results to only include discovery results sourced from a particular discovery engine * `ML` - Discovered operations that were sourced using ML API Discovery * `SessionIdentifier` - Discovered operations that were sourced using Session Identifier API Discovery
  - one of `"ML"`, `"SessionIdentifier"`, `"LabelDiscovery"`
- `state` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.query.state`; string, optional) — Filter results to only include discovery results in a particular state. States are as follows * `review` - Discovered operations that are not saved into API Shield Endpoint Management * `saved` - Discovered operations that are already saved into API Shield Endpoint Management * `ignored` - Discovered operations that have been marked as ignored
  - one of `"review"`, `"saved"`, `"ignored"`

## Code samples

### cf CLI

```cf
cf web-assets discovery operations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/discovery/operations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const discoveryOperation of client.apiGateway.discovery.operations.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(discoveryOperation.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.api_gateway.discovery.operations.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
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
  page, err := client.APIGateway.Discovery.Operations.List(context.TODO(), api_gateway.DiscoveryOperationListParams{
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
data "cloudflare_api_shield_discovery_operations" "example_api_shield_discovery_operations" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  diff = true
  direction = "desc"
  endpoint = "/api/v1"
  host = ["api.cloudflare.com"]
  method = ["GET"]
  order = "method"
  origin = "ML"
  state = "review"
}
```

## Responses

### 200

Retrieve discovered operations on a zone response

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
      "features": {
        "traffic_stats": {
          "last_updated": "string",
          "period_seconds": 3600,
          "requests": 1987.06
        }
      },
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "last_updated": "string",
      "origin": [
        "ML"
      ],
      "state": "review",
      "endpoint": "/api/v1/users/{var1}",
      "host": "www.example.com",
      "method": "GET"
    }
  ]
}
```

- `errors` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result`; array of unknown, required)
  - `id` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result.id`; string, required) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `last_updated` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result.last_updated`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `origin` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result.origin`; array of string, required) — API discovery engine(s) that discovered this operation
    - one of `"ML"`, `"SessionIdentifier"`, `"LabelDiscovery"`
  - `state` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result.state`; string, required) — State of operation in API Discovery * `review` - Operation is not saved into API Shield Endpoint Management * `saved` - Operation is saved into API Shield Endpoint Management * `ignored` - Operation is marked as ignored
    - one of `"review"`, `"saved"`, `"ignored"`
  - `endpoint` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result.endpoint`; string, required) — The endpoint which can contain path parameter templates in curly braces, each will be replaced from left to right with {varN}, starting with {var1}, during insertion. This will further be Cloudflare-normalized upon insertion. See: https://developers.cloudflare.com/rules/normalization/how-it-works/.
    - format: `uri-template` · maxLength: `4096` · pattern: `^/.*$` · example: `"/api/v1/users/{var1}"`
  - `host` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result.host`; string, required) — RFC3986-compliant host.
    - format: `hostname` · maxLength: `255` · example: `"www.example.com"`
  - `method` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result.method`; string, required) — The HTTP method used to access the endpoint.
    - one of `"GET"`, `"POST"`, `"HEAD"`, `"OPTIONS"`, `"PUT"`, `"DELETE"`, `"CONNECT"`, `"PATCH"`, `"TRACE"` · example: `"GET"`
  - `features` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result.features`; object, optional)
    - `traffic_stats` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result.features.traffic_stats`; object, optional)
      - `last_updated` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result.features.traffic_stats.last_updated`; string, required)
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
      - `period_seconds` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result.features.traffic_stats.period_seconds`; integer, required) — The period in seconds these statistics were computed over
        - example: `3600`
      - `requests` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result.features.traffic_stats.requests`; number, required) — The average number of requests seen during this period
        - format: `float` · example: `1987.06`
- `result_info` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result_info`; object, optional)
  - `count` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

Retrieve discovered operations on a zone response failure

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

- `errors` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-api-discovery-retrieve-discovered-operations-on-a-zone.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web-assets/discovery/operations/methods/list/index.md
