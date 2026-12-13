---
title: "Updates Security Center Insight Classification"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Updates Security Center Insight Classification

Path: API Reference › Security Insights

`PATCH /{account_or_zone}/{account_or_zone_id}/security-center/insights/{issue_id}/classification`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/security-center/insights/{issue_id}/classification`

Updates the user classification for a Security Center insight. Valid values are 'false_positive' or 'accept_risk'. To reset, set classification to null. Cannot change directly between classification values - must reset to null first.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`update-security-center-insight-classification.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`update-security-center-insight-classification.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `issue_id` (`update-security-center-insight-classification.path.issue_id`; string, required)

## Request body

_Required._

- `classification` (`update-security-center-insight-classification.classification`; string, optional, nullable) — User-defined classification for the insight. Can be 'false_positive', 'accept_risk', 'other', or null.
  - one of `"false_positive"`, `"accept_risk"`, `"other"`, `null` · example: `"false_positive"`
- `rationale` (`update-security-center-insight-classification.rationale`; string, optional) — Rationale for the classification change. Required when classification is 'accept_risk' or 'other'.

## Example request

```json
{
  "classification": "false_positive",
  "rationale": "string"
}
```

## Code samples

### cf CLI

```cf
cf security-insights classify <issue-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/security-center/insights/$ISSUE_ID/classification \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"classification":"false_positive"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const classification = await client.securityCenter.insights.classification.update('issue_id', {
  account_id: 'account_id',
});

console.log(classification.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
classification = client.security_center.insights.classification.update(
    issue_id="issue_id",
    account_id="account_id",
)
print(classification.errors)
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
  classification, err := client.SecurityCenter.Insights.Classification.Update(
    context.TODO(),
    "issue_id",
    security_center.InsightClassificationUpdateParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", classification.Errors)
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

- `errors` (`update-security-center-insight-classification.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`update-security-center-insight-classification.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`update-security-center-insight-classification.response.200.errors.message`; string, required)
  - `documentation_url` (`update-security-center-insight-classification.response.200.errors.documentation_url`; string, optional)
  - `source` (`update-security-center-insight-classification.response.200.errors.source`; object, optional)
    - `pointer` (`update-security-center-insight-classification.response.200.errors.source.pointer`; string, optional)
- `messages` (`update-security-center-insight-classification.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`update-security-center-insight-classification.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`update-security-center-insight-classification.response.200.messages.message`; string, required)
  - `documentation_url` (`update-security-center-insight-classification.response.200.messages.documentation_url`; string, optional)
  - `source` (`update-security-center-insight-classification.response.200.messages.source`; object, optional)
    - `pointer` (`update-security-center-insight-classification.response.200.messages.source.pointer`; string, optional)
- `success` (`update-security-center-insight-classification.response.200.success`; boolean, required) — Whether the API call was successful.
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

- `errors` (`update-security-center-insight-classification.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`update-security-center-insight-classification.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`update-security-center-insight-classification.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`update-security-center-insight-classification.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-insights/methods/classify/index.md
