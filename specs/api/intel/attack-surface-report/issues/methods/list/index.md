---
title: "Retrieves Security Center Issues"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieves Security Center Issues

> **Deprecated.**

Path: API Reference › Intel › Attack Surface Report › Issues

`GET /accounts/{account_id}/intel/attack-surface-report/issues`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/attack-surface-report/issues`

Lists all Security Center issues for the account, showing active security problems requiring attention.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get-security-center-issues.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `dismissed` (`get-security-center-issues.query.dismissed`; boolean, optional)
  - example: `false`
- `issue_class` (`get-security-center-issues.query.issue_class`; array of string, optional)
  - example: `["a_record_dangling","always_use_https_not_enabled"]`
- `issue_type` (`get-security-center-issues.query.issue_type`; array of string, optional)
  - example: `["compliance_violation","email_security"]`
- `product` (`get-security-center-issues.query.product`; array of string, optional)
  - example: `["access","dns"]`
- `source` (`get-security-center-issues.query.source`; array of string, optional)
  - example: `["cloudflare"]`
- `severity` (`get-security-center-issues.query.severity`; array of string, optional)
  - example: `["low","moderate"]`
- `subject` (`get-security-center-issues.query.subject`; array of string, optional)
- `issue_class~neq` (`get-security-center-issues.query.issue_class~neq`; array of string, optional)
  - example: `["a_record_dangling","always_use_https_not_enabled"]`
- `issue_type~neq` (`get-security-center-issues.query.issue_type~neq`; array of string, optional)
  - example: `["compliance_violation","email_security"]`
- `product~neq` (`get-security-center-issues.query.product~neq`; array of string, optional)
  - example: `["access","dns"]`
- `severity~neq` (`get-security-center-issues.query.severity~neq`; array of string, optional)
  - example: `["low","moderate"]`
- `subject~neq` (`get-security-center-issues.query.subject~neq`; array of string, optional)
- `page` (`get-security-center-issues.query.page`; integer, optional) — Specifies the current page within paginated list of results.
  - default: `1`
- `per_page` (`get-security-center-issues.query.per_page`; integer, optional) — Sets the number of results per page of results.
  - maximum: `1000` · minimum: `1` · default: `25`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/attack-surface-report/issues \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const issueListResponse of client.intel.attackSurfaceReport.issues.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(issueListResponse.count);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.intel.attack_surface_report.issues.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result.items[0]
print(page.count)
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
  page, err := client.Intel.AttackSurfaceReport.Issues.List(context.TODO(), intel.AttackSurfaceReportIssueListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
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
  "result": {
    "count": 1,
    "issues": [
      {
        "dismissed": false,
        "has_extended_context": false,
        "id": "string",
        "issue_class": "always_use_https_not_enabled",
        "issue_type": "compliance_violation",
        "payload": {
          "detection_method": "We detected security rules referencing multiple IP addresses directly in the rules.",
          "zone_tag": "string"
        },
        "resolve_link": "string",
        "resolve_text": "string",
        "severity": "Low",
        "since": "2019-08-24T14:15:22Z",
        "source": "cloudflare",
        "status": "active",
        "subject": "example.com",
        "timestamp": "2019-08-24T14:15:22Z",
        "user_classification": "false_positive"
      }
    ],
    "page": 1,
    "per_page": 25
  }
}
```

- `errors` (`get-security-center-issues.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-issues.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-issues.response.200.errors.message`; string, required)
  - `documentation_url` (`get-security-center-issues.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-security-center-issues.response.200.errors.source`; object, optional)
    - `pointer` (`get-security-center-issues.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-security-center-issues.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-issues.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-issues.response.200.messages.message`; string, required)
  - `documentation_url` (`get-security-center-issues.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-security-center-issues.response.200.messages.source`; object, optional)
    - `pointer` (`get-security-center-issues.response.200.messages.source.pointer`; string, optional)
- `success` (`get-security-center-issues.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-security-center-issues.response.200.result`; object, optional)
  - `count` (`get-security-center-issues.response.200.result.count`; integer, optional) — Indicates the total number of results.
    - example: `1`
  - `issues` (`get-security-center-issues.response.200.result.issues`; array of object, optional)
    - `dismissed` (`get-security-center-issues.response.200.result.issues.dismissed`; boolean, optional)
      - example: `false`
    - `has_extended_context` (`get-security-center-issues.response.200.result.issues.has_extended_context`; boolean, optional) — Indicates whether the insight has a large payload that requires fetching via the context endpoint.
      - example: `false`
    - `id` (`get-security-center-issues.response.200.result.issues.id`; string, optional)
    - `issue_class` (`get-security-center-issues.response.200.result.issues.issue_class`; string, optional)
      - example: `"always_use_https_not_enabled"`
    - `issue_type` (`get-security-center-issues.response.200.result.issues.issue_type`; string, optional)
      - one of `"compliance_violation"`, `"email_security"`, `"exposed_infrastructure"`, `"insecure_configuration"`, `"weak_authentication"`, `"configuration_suggestion"`
    - `payload` (`get-security-center-issues.response.200.result.issues.payload`; object, optional)
      - `detection_method` (`get-security-center-issues.response.200.result.issues.payload.detection_method`; string, optional) — Describes the method used to detect insight.
        - example: `"We detected security rules referencing multiple IP addresses directly in the rules."`
      - `zone_tag` (`get-security-center-issues.response.200.result.issues.payload.zone_tag`; string, optional)
    - `resolve_link` (`get-security-center-issues.response.200.result.issues.resolve_link`; string, optional)
    - `resolve_text` (`get-security-center-issues.response.200.result.issues.resolve_text`; string, optional)
    - `severity` (`get-security-center-issues.response.200.result.issues.severity`; string, optional)
      - one of `"Low"`, `"Moderate"`, `"Critical"`
    - `since` (`get-security-center-issues.response.200.result.issues.since`; string, optional)
      - format: `date-time`
    - `source` (`get-security-center-issues.response.200.result.issues.source`; string, optional) — Who generated the insight. `cloudflare` for Cloudflare-generated insights, otherwise the partner.
      - one of `"cloudflare"`, `"riskrecon"` · example: `"cloudflare"`
    - `status` (`get-security-center-issues.response.200.result.issues.status`; string, optional) — The current status of the insight.
      - one of `"active"`, `"resolved"` · example: `"active"`
    - `subject` (`get-security-center-issues.response.200.result.issues.subject`; string, optional)
      - example: `"example.com"`
    - `timestamp` (`get-security-center-issues.response.200.result.issues.timestamp`; string, optional)
      - format: `date-time`
    - `user_classification` (`get-security-center-issues.response.200.result.issues.user_classification`; string, optional, nullable) — User-defined classification for the insight. Can be 'false_positive', 'accept_risk', 'other', or null.
      - one of `"false_positive"`, `"accept_risk"`, `"other"`, `null` · example: `"false_positive"`
  - `page` (`get-security-center-issues.response.200.result.page`; integer, optional) — Specifies the current page within paginated list of results.
    - example: `1`
  - `per_page` (`get-security-center-issues.response.200.result.per_page`; integer, optional) — Sets the number of results per page of results.
    - maximum: `1000` · minimum: `1` · example: `25`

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

- `errors` (`get-security-center-issues.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-security-center-issues.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-security-center-issues.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-security-center-issues.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/attack-surface-report/issues/methods/list/index.md
