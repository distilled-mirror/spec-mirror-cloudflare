---
title: "Retrieves Security Center Issue Counts by Severity"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieves Security Center Issue Counts by Severity

> **Deprecated.**

Path: API Reference › Intel › Attack Surface Report › Issues

`GET /accounts/{account_id}/intel/attack-surface-report/issues/severity`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/attack-surface-report/issues/severity`

Retrieves Security Center issue counts aggregated by severity level.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get-security-center-issue-counts-by-severity.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `dismissed` (`get-security-center-issue-counts-by-severity.query.dismissed`; boolean, optional)
  - example: `false`
- `issue_class` (`get-security-center-issue-counts-by-severity.query.issue_class`; array of string, optional)
  - example: `["a_record_dangling","always_use_https_not_enabled"]`
- `issue_type` (`get-security-center-issue-counts-by-severity.query.issue_type`; array of string, optional)
  - example: `["compliance_violation","email_security"]`
- `product` (`get-security-center-issue-counts-by-severity.query.product`; array of string, optional)
  - example: `["access","dns"]`
- `source` (`get-security-center-issue-counts-by-severity.query.source`; array of string, optional)
  - example: `["cloudflare"]`
- `severity` (`get-security-center-issue-counts-by-severity.query.severity`; array of string, optional)
  - example: `["low","moderate"]`
- `subject` (`get-security-center-issue-counts-by-severity.query.subject`; array of string, optional)
- `issue_class~neq` (`get-security-center-issue-counts-by-severity.query.issue_class~neq`; array of string, optional)
  - example: `["a_record_dangling","always_use_https_not_enabled"]`
- `issue_type~neq` (`get-security-center-issue-counts-by-severity.query.issue_type~neq`; array of string, optional)
  - example: `["compliance_violation","email_security"]`
- `product~neq` (`get-security-center-issue-counts-by-severity.query.product~neq`; array of string, optional)
  - example: `["access","dns"]`
- `severity~neq` (`get-security-center-issue-counts-by-severity.query.severity~neq`; array of string, optional)
  - example: `["low","moderate"]`
- `subject~neq` (`get-security-center-issue-counts-by-severity.query.subject~neq`; array of string, optional)

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/attack-surface-report/issues/severity \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.intel.attackSurfaceReport.issues.severity({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.intel.attack_surface_report.issues.severity(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/intel"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Intel.AttackSurfaceReport.Issues.Severity(context.TODO(), intel.AttackSurfaceReportIssueSeverityParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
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

- `errors` (`get-security-center-issue-counts-by-severity.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-issue-counts-by-severity.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-issue-counts-by-severity.response.200.errors.message`; string, required)
  - `documentation_url` (`get-security-center-issue-counts-by-severity.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-security-center-issue-counts-by-severity.response.200.errors.source`; object, optional)
    - `pointer` (`get-security-center-issue-counts-by-severity.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-security-center-issue-counts-by-severity.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-issue-counts-by-severity.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-issue-counts-by-severity.response.200.messages.message`; string, required)
  - `documentation_url` (`get-security-center-issue-counts-by-severity.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-security-center-issue-counts-by-severity.response.200.messages.source`; object, optional)
    - `pointer` (`get-security-center-issue-counts-by-severity.response.200.messages.source.pointer`; string, optional)
- `success` (`get-security-center-issue-counts-by-severity.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-security-center-issue-counts-by-severity.response.200.result`; array of object, optional)
  - `count` (`get-security-center-issue-counts-by-severity.response.200.result.count`; integer, optional)
    - example: `1`
  - `value` (`get-security-center-issue-counts-by-severity.response.200.result.value`; string, optional)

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

- `errors` (`get-security-center-issue-counts-by-severity.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-security-center-issue-counts-by-severity.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-security-center-issue-counts-by-severity.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-security-center-issue-counts-by-severity.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/attack-surface-report/issues/methods/severity/index.md
