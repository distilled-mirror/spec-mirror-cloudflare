---
title: "Get single SSO connector"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get single SSO connector

Path: API Reference › IAM › SSO

`GET /accounts/{account_id}/sso_connectors/{sso_connector_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/sso_connectors/{sso_connector_id}`

Retrieves details for a specific SSO connector.

Accepted token permissions (at least one required): `SSO Connector Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get-sso-connector.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `sso_connector_id` (`get-sso-connector.path.sso_connector_id`; string, required) — SSO Connector identifier tag.
  - maxLength: `32` · minLength: `32`

## Code samples

### cf CLI

```cf
cf iam sso get <sso-connector-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/sso_connectors/$SSO_CONNECTOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const sso = await client.iam.sso.get('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(sso.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
sso = client.iam.sso.get(
    sso_connector_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(sso.id)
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
  sso, err := client.IAM.SSO.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    iam.SSOGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", sso.ID)
}

```

### Terraform

```terraform
resource "cloudflare_sso_connector" "example_sso_connector" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  email_domain = "example.com"
  begin_verification = true
  use_fedramp_language = false
}

# Import an existing cloudflare_sso_connector:
# terraform import cloudflare_sso_connector.example '<account_id>/<sso_connector_id>'

data "cloudflare_sso_connector" "example_sso_connector" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  sso_connector_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get SSO connector response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
}
```

- `errors` (`get-sso-connector.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-sso-connector.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-sso-connector.response.200.errors.message`; string, required)
  - `documentation_url` (`get-sso-connector.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-sso-connector.response.200.errors.source`; object, optional)
    - `pointer` (`get-sso-connector.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-sso-connector.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-sso-connector.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-sso-connector.response.200.messages.message`; string, required)
  - `documentation_url` (`get-sso-connector.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-sso-connector.response.200.messages.source`; object, optional)
    - `pointer` (`get-sso-connector.response.200.messages.source.pointer`; string, optional)
- `success` (`get-sso-connector.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-sso-connector.response.200.result`; object, optional)
  - `created_on` (`get-sso-connector.response.200.result.created_on`; string, optional) — Timestamp for the creation of the SSO connector
    - format: `date-time` · example: `"2025-01-01T12:21:02.0000Z"`
  - `email_domain` (`get-sso-connector.response.200.result.email_domain`; string, optional)
    - example: `"example.com"`
  - `enabled` (`get-sso-connector.response.200.result.enabled`; boolean, optional)
    - example: `false`
  - `id` (`get-sso-connector.response.200.result.id`; string, optional) — SSO Connector identifier tag.
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `updated_on` (`get-sso-connector.response.200.result.updated_on`; string, optional) — Timestamp for the last update of the SSO connector
    - format: `date-time` · example: `"2025-01-01T12:21:02.0000Z"`
  - `use_fedramp_language` (`get-sso-connector.response.200.result.use_fedramp_language`; boolean, optional) — Controls the display of FedRAMP language to the user during SSO login
    - default: `false` · example: `false`
  - `verification` (`get-sso-connector.response.200.result.verification`; object, optional)
    - `code` (`get-sso-connector.response.200.result.verification.code`; string, optional) — DNS verification code. Add this entire string to the DNS TXT record of the email domain to validate ownership.
      - example: `"cloudflare_dashboard_sso=023e105f4ecef8ad9ca31a8372d0c353"`
    - `status` (`get-sso-connector.response.200.result.verification.status`; string, optional) — The status of the verification code from the verification process.
      - one of `"awaiting"`, `"pending"`, `"failed"`, `"verified"` · example: `"pending"`

### 4XX

Get SSO connector response failure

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

- `errors` (`get-sso-connector.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-sso-connector.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-sso-connector.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-sso-connector.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/sso/methods/get/index.md
