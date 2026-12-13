---
title: "Retrieves Security Center Insight Counts by Severity"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieves Security Center Insight Counts by Severity

Path: API Reference › Security Insights › Count

`GET /{account_or_zone}/{account_or_zone_id}/security-center/insights/severity`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/security-center/insights/severity`

Retrieves Security Center insight counts aggregated by severity level (critical, high, medium, low).

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`get-security-center-insight-counts-by-severity.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`get-security-center-insight-counts-by-severity.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `dismissed` (`get-security-center-insight-counts-by-severity.query.dismissed`; boolean, optional)
  - example: `false`
- `issue_class` (`get-security-center-insight-counts-by-severity.query.issue_class`; array of string, optional)
  - example: `["a_record_dangling","always_use_https_not_enabled"]`
- `issue_type` (`get-security-center-insight-counts-by-severity.query.issue_type`; array of string, optional)
  - example: `["compliance_violation","email_security"]`
- `product` (`get-security-center-insight-counts-by-severity.query.product`; array of string, optional)
  - example: `["access","dns"]`
- `source` (`get-security-center-insight-counts-by-severity.query.source`; array of string, optional)
  - example: `["cloudflare"]`
- `severity` (`get-security-center-insight-counts-by-severity.query.severity`; array of string, optional)
  - example: `["low","moderate"]`
- `subject` (`get-security-center-insight-counts-by-severity.query.subject`; array of string, optional)
- `issue_class~neq` (`get-security-center-insight-counts-by-severity.query.issue_class~neq`; array of string, optional)
  - example: `["a_record_dangling","always_use_https_not_enabled"]`
- `issue_type~neq` (`get-security-center-insight-counts-by-severity.query.issue_type~neq`; array of string, optional)
  - example: `["compliance_violation","email_security"]`
- `product~neq` (`get-security-center-insight-counts-by-severity.query.product~neq`; array of string, optional)
  - example: `["access","dns"]`
- `severity~neq` (`get-security-center-insight-counts-by-severity.query.severity~neq`; array of string, optional)
  - example: `["low","moderate"]`
- `subject~neq` (`get-security-center-insight-counts-by-severity.query.subject~neq`; array of string, optional)

## Code samples

### cf CLI

```cf
cf security-insights count by-severity
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/security-center/insights/severity \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const severities = await client.securityCenter.insights.severity.get({ account_id: 'account_id' });

console.log(severities);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
severities = client.security_center.insights.severity.get(
    account_id="account_id",
)
print(severities)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/security_center"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  severities, err := client.SecurityCenter.Insights.Severity.Get(context.TODO(), security_center.InsightSeverityGetParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", severities)
}

```

## Responses

### 200

The request was successful.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "count": 1,
      "value": "string"
    }
  ]
}
```

- `errors` (`get-security-center-insight-counts-by-severity.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-insight-counts-by-severity.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-insight-counts-by-severity.response.200.errors.message`; string, required)
  - `documentation_url` (`get-security-center-insight-counts-by-severity.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-security-center-insight-counts-by-severity.response.200.errors.source`; object, optional)
    - `pointer` (`get-security-center-insight-counts-by-severity.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-security-center-insight-counts-by-severity.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-insight-counts-by-severity.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-insight-counts-by-severity.response.200.messages.message`; string, required)
  - `documentation_url` (`get-security-center-insight-counts-by-severity.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-security-center-insight-counts-by-severity.response.200.messages.source`; object, optional)
    - `pointer` (`get-security-center-insight-counts-by-severity.response.200.messages.source.pointer`; string, optional)
- `success` (`get-security-center-insight-counts-by-severity.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-security-center-insight-counts-by-severity.response.200.result`; array of object, optional)
  - `count` (`get-security-center-insight-counts-by-severity.response.200.result.count`; integer, optional)
    - example: `1`
  - `value` (`get-security-center-insight-counts-by-severity.response.200.result.value`; string, optional)

### 4XX

A client error occurred.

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

- `errors` (`get-security-center-insight-counts-by-severity.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-security-center-insight-counts-by-severity.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-security-center-insight-counts-by-severity.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-security-center-insight-counts-by-severity.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-insights/count/methods/by-severity/index.md
