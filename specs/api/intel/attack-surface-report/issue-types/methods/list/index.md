---
title: "Retrieves Security Center Issues Types"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieves Security Center Issues Types

Path: API Reference › Intel › Attack Surface Report › Issue Types

`GET /accounts/{account_id}/intel/attack-surface-report/issue-types`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/attack-surface-report/issue-types`

Lists all available issue types in Security Center, describing categories of security issues.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get-security-center-issue-types.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf intel attack-surface-report issue-types list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/attack-surface-report/issue-types \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const issueTypeGetResponse of client.intel.attackSurfaceReport.issueTypes.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(issueTypeGetResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.intel.attack_surface_report.issue_types.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page)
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
  page, err := client.Intel.AttackSurfaceReport.IssueTypes.Get(context.TODO(), intel.AttackSurfaceReportIssueTypeGetParams{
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
  "result": [
    "string"
  ]
}
```

- `errors` (`get-security-center-issue-types.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-issue-types.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-issue-types.response.200.errors.message`; string, required)
  - `documentation_url` (`get-security-center-issue-types.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-security-center-issue-types.response.200.errors.source`; object, optional)
    - `pointer` (`get-security-center-issue-types.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-security-center-issue-types.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-issue-types.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-issue-types.response.200.messages.message`; string, required)
  - `documentation_url` (`get-security-center-issue-types.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-security-center-issue-types.response.200.messages.source`; object, optional)
    - `pointer` (`get-security-center-issue-types.response.200.messages.source.pointer`; string, optional)
- `success` (`get-security-center-issue-types.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-security-center-issue-types.response.200.result`; array of string, optional)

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

- `errors` (`get-security-center-issue-types.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-security-center-issue-types.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-security-center-issue-types.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-security-center-issue-types.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/attack-surface-report/issue-types/methods/list/index.md
