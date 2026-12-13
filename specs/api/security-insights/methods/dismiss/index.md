---
title: "Archives Security Center Insight"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Archives Security Center Insight

Path: API Reference › Security Insights

`PUT /{account_or_zone}/{account_or_zone_id}/security-center/insights/{issue_id}/dismiss`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/security-center/insights/{issue_id}/dismiss`

Archives a Security Center insight for an account or zone, removing it from the active insights list while preserving historical data.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`archive-security-center-insight.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`archive-security-center-insight.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `issue_id` (`archive-security-center-insight.path.issue_id`; string, required)

## Request body

_Required._

- `dismiss` (`archive-security-center-insight.dismiss`; boolean, optional)
  - default: `true`

## Example request

```json
{
  "dismiss": true
}
```

## Code samples

### cf CLI

```cf
cf security-insights dismiss <issue-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/security-center/insights/$ISSUE_ID/dismiss \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.securityCenter.insights.dismiss('issue_id', {
  account_id: 'account_id',
});

console.log(response.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.security_center.insights.dismiss(
    issue_id="issue_id",
    account_id="account_id",
)
print(response.errors)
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
  response, err := client.SecurityCenter.Insights.Dismiss(
    context.TODO(),
    "issue_id",
    security_center.InsightDismissParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Errors)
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
  "success": true
}
```

- `errors` (`archive-security-center-insight.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`archive-security-center-insight.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`archive-security-center-insight.response.200.errors.message`; string, required)
  - `documentation_url` (`archive-security-center-insight.response.200.errors.documentation_url`; string, optional)
  - `source` (`archive-security-center-insight.response.200.errors.source`; object, optional)
    - `pointer` (`archive-security-center-insight.response.200.errors.source.pointer`; string, optional)
- `messages` (`archive-security-center-insight.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`archive-security-center-insight.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`archive-security-center-insight.response.200.messages.message`; string, required)
  - `documentation_url` (`archive-security-center-insight.response.200.messages.documentation_url`; string, optional)
  - `source` (`archive-security-center-insight.response.200.messages.source`; object, optional)
    - `pointer` (`archive-security-center-insight.response.200.messages.source.pointer`; string, optional)
- `success` (`archive-security-center-insight.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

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

- `errors` (`archive-security-center-insight.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`archive-security-center-insight.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`archive-security-center-insight.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`archive-security-center-insight.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-insights/methods/dismiss/index.md
