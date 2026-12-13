---
title: "Retrieves Security Center Insight Context"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieves Security Center Insight Context

Path: API Reference › Security Insights › Context

`GET /accounts/{account_id}/security-center/insights/{issue_id}/context`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/security-center/insights/{issue_id}/context`

Returns the full context payload for an insight. This endpoint is used for insights with large payloads that are not included inline in the list response.

Accepted token permissions (at least one required): `Account Security Center Insights Write`, `Account Security Center Insights Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get-security-center-insight-context.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `issue_id` (`get-security-center-insight-context.path.issue_id`; string, required)

## Code samples

### cf CLI

```cf
cf security-insights context get <issue-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/security-center/insights/$ISSUE_ID/context \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const context = await client.securityCenter.insights.context.get('issue_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(context);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
context = client.security_center.insights.context.get(
    issue_id="issue_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(context)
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
  context, err := client.SecurityCenter.Insights.Context.Get(
    context.TODO(),
    "issue_id",
    security_center.InsightContextGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", context)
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
  "result": {}
}
```

- `errors` (`get-security-center-insight-context.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-insight-context.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-insight-context.response.200.errors.message`; string, required)
  - `documentation_url` (`get-security-center-insight-context.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-security-center-insight-context.response.200.errors.source`; object, optional)
    - `pointer` (`get-security-center-insight-context.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-security-center-insight-context.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-insight-context.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-insight-context.response.200.messages.message`; string, required)
  - `documentation_url` (`get-security-center-insight-context.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-security-center-insight-context.response.200.messages.source`; object, optional)
    - `pointer` (`get-security-center-insight-context.response.200.messages.source.pointer`; string, optional)
- `success` (`get-security-center-insight-context.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-security-center-insight-context.response.200.result`; object, optional)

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

- `errors` (`get-security-center-insight-context.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-security-center-insight-context.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-security-center-insight-context.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-security-center-insight-context.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-insights/context/methods/get/index.md
