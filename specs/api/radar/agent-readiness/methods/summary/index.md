---
title: "Get agent readiness summary"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get agent readiness summary

Path: API Reference › Radar › Agent Readiness

`GET /radar/agent_readiness/summary/{dimension}`

URL: `https://api.cloudflare.com/client/v4/radar/agent_readiness/summary/{dimension}`

Returns a summary of AI agent readiness scores across scanned domains, grouped by the specified dimension. Data is sourced from weekly bulk scans. All values are raw domain counts.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `dimension` (`radar-get-agent-readiness-summary.path.dimension`; string, required) — Specifies the agent readiness data dimension by which to group the results.
  - one of `"CHECK"`

## Query parameters

- `date` (`radar-get-agent-readiness-summary.query.date`; string, optional) — Filters results by the specified date.
  - format: `date` · example: `"2024-09-19"`
- `domainCategory` (`radar-get-agent-readiness-summary.query.domainCategory`; array of string, optional) — Filters results by domain category.
  - example: `["News & Media"]`
- `name` (`radar-get-agent-readiness-summary.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `format` (`radar-get-agent-readiness-summary.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar agent-readiness summary <dimension>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/agent_readiness/summary/$DIMENSION \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.agentReadiness.summary('CHECK');

console.log(response.meta);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.agent_readiness.summary(
    dimension="CHECK",
)
print(response.meta)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/radar"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Radar.AgentReadiness.Summary(
    context.TODO(),
    radar.AgentReadinessSummaryParamsDimensionCheck,
    radar.AgentReadinessSummaryParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Meta)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "meta": {
      "date": "2026-03-24",
      "domainCategories": [
        {
          "name": "News & Media",
          "value": 0
        }
      ],
      "lastUpdated": "2019-08-24T14:15:22Z",
      "normalization": "PERCENTAGE",
      "successfulDomains": 0,
      "totalDomains": 0,
      "units": [
        {
          "name": "*",
          "value": "requests"
        }
      ]
    },
    "summary_0": {
      "markdownNegotiation": "45000",
      "robotsTxt": "280000"
    }
  },
  "success": true
}
```

- `result` (`radar-get-agent-readiness-summary.response.200.result`; object, required)
  - `meta` (`radar-get-agent-readiness-summary.response.200.result.meta`; object, required)
    - `date` (`radar-get-agent-readiness-summary.response.200.result.meta.date`; string, required) — Date of the returned scan (YYYY-MM-DD). May differ from the requested date if no scan exists for that exact date.
      - format: `date` · example: `"2026-03-24"`
    - `domainCategories` (`radar-get-agent-readiness-summary.response.200.result.meta.domainCategories`; array of object, required) — Available domain sub-categories with their scan counts. Use as filter options for the domainCategory parameter.
      - `name` (`radar-get-agent-readiness-summary.response.200.result.meta.domainCategories.name`; string, required) — Sub-category name.
        - example: `"News & Media"`
      - `value` (`radar-get-agent-readiness-summary.response.200.result.meta.domainCategories.value`; integer, required) — Number of successfully scanned domains in this sub-category.
    - `lastUpdated` (`radar-get-agent-readiness-summary.response.200.result.meta.lastUpdated`; string, required) — Timestamp of the last dataset update.
      - format: `date-time`
    - `normalization` (`radar-get-agent-readiness-summary.response.200.result.meta.normalization`; string, required) — Normalization method applied to the results. Refer to [Normalization methods](https://developers.cloudflare.com/radar/concepts/normalization/).
      - one of `"PERCENTAGE"`, `"MIN0_MAX"`, `"MIN_MAX"`, `"RAW_VALUES"`, `"PERCENTAGE_CHANGE"`, `"ROLLING_AVERAGE"`, `"OVERLAPPED_PERCENTAGE"`, `"RATIO"`
    - `successfulDomains` (`radar-get-agent-readiness-summary.response.200.result.meta.successfulDomains`; integer, required) — Domains successfully scanned (excludes errors).
    - `totalDomains` (`radar-get-agent-readiness-summary.response.200.result.meta.totalDomains`; integer, required) — Total domains attempted in the scan.
    - `units` (`radar-get-agent-readiness-summary.response.200.result.meta.units`; array of object, required) — Measurement units for the results.
      - `name` (`radar-get-agent-readiness-summary.response.200.result.meta.units.name`; string, required)
        - example: `"*"`
      - `value` (`radar-get-agent-readiness-summary.response.200.result.meta.units.value`; string, required)
        - example: `"requests"`
  - `summary_0` (`radar-get-agent-readiness-summary.response.200.result.summary_0`; map of string, required)
    - example: `{"markdownNegotiation":"45000","robotsTxt":"280000"}`
- `success` (`radar-get-agent-readiness-summary.response.200.success`; boolean, required)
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

- `errors` (`radar-get-agent-readiness-summary.response.400.errors`; array of object, required)
  - `message` (`radar-get-agent-readiness-summary.response.400.errors.message`; string, required)
- `result` (`radar-get-agent-readiness-summary.response.400.result`; object, required)
- `success` (`radar-get-agent-readiness-summary.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/agent-readiness/methods/summary/index.md
