---
title: "Get all SSO connectors"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get all SSO connectors

Path: API Reference › IAM › SSO

`GET /accounts/{account_id}/sso_connectors`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/sso_connectors`

Lists all SSO connectors configured for the account.

Accepted token permissions (at least one required): `SSO Connector Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get-all-sso-connectors.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Code samples

### cf CLI

```cf
cf iam sso list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/sso_connectors \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const ssoListResponse of client.iam.sso.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(ssoListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.iam.sso.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/iam"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.IAM.SSO.List(context.TODO(), iam.SSOListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_sso_connectors" "example_sso_connectors" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get all SSO connectors response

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
    "total_count": 2000
  },
  "result": [
    {
      "created_on": "2025-01-01T12:21:02.0000Z",
      "email_domain": "example.com",
      "enabled": false,
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "updated_on": "2025-01-01T12:21:02.0000Z",
      "use_fedramp_language": false,
      "verification": {
        "code": "cloudflare_dashboard_sso=023e105f4ecef8ad9ca31a8372d0c353",
        "status": "pending"
      }
    }
  ]
}
```

- `errors` (`get-all-sso-connectors.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-all-sso-connectors.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-all-sso-connectors.response.200.errors.message`; string, required)
  - `documentation_url` (`get-all-sso-connectors.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-all-sso-connectors.response.200.errors.source`; object, optional)
    - `pointer` (`get-all-sso-connectors.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-all-sso-connectors.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-all-sso-connectors.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-all-sso-connectors.response.200.messages.message`; string, required)
  - `documentation_url` (`get-all-sso-connectors.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-all-sso-connectors.response.200.messages.source`; object, optional)
    - `pointer` (`get-all-sso-connectors.response.200.messages.source.pointer`; string, optional)
- `success` (`get-all-sso-connectors.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`get-all-sso-connectors.response.200.result_info`; object, optional)
  - `count` (`get-all-sso-connectors.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`get-all-sso-connectors.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`get-all-sso-connectors.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`get-all-sso-connectors.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`
- `result` (`get-all-sso-connectors.response.200.result`; array of object, optional)
  - `created_on` (`get-all-sso-connectors.response.200.result.created_on`; string, optional) — Timestamp for the creation of the SSO connector
    - format: `date-time` · example: `"2025-01-01T12:21:02.0000Z"`
  - `email_domain` (`get-all-sso-connectors.response.200.result.email_domain`; string, optional)
    - example: `"example.com"`
  - `enabled` (`get-all-sso-connectors.response.200.result.enabled`; boolean, optional)
    - example: `false`
  - `id` (`get-all-sso-connectors.response.200.result.id`; string, optional) — SSO Connector identifier tag.
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `updated_on` (`get-all-sso-connectors.response.200.result.updated_on`; string, optional) — Timestamp for the last update of the SSO connector
    - format: `date-time` · example: `"2025-01-01T12:21:02.0000Z"`
  - `use_fedramp_language` (`get-all-sso-connectors.response.200.result.use_fedramp_language`; boolean, optional) — Controls the display of FedRAMP language to the user during SSO login
    - default: `false` · example: `false`
  - `verification` (`get-all-sso-connectors.response.200.result.verification`; object, optional)
    - `code` (`get-all-sso-connectors.response.200.result.verification.code`; string, optional) — DNS verification code. Add this entire string to the DNS TXT record of the email domain to validate ownership.
      - example: `"cloudflare_dashboard_sso=023e105f4ecef8ad9ca31a8372d0c353"`
    - `status` (`get-all-sso-connectors.response.200.result.verification.status`; string, optional) — The status of the verification code from the verification process.
      - one of `"awaiting"`, `"pending"`, `"failed"`, `"verified"` · example: `"pending"`

### 4XX

Get all SSO connectors response failure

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

- `errors` (`get-all-sso-connectors.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-all-sso-connectors.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-all-sso-connectors.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-all-sso-connectors.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/sso/methods/list/index.md
