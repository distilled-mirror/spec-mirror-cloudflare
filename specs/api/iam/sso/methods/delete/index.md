---
title: "Delete SSO connector"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete SSO connector

Path: API Reference › IAM › SSO

`DELETE /accounts/{account_id}/sso_connectors/{sso_connector_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/sso_connectors/{sso_connector_id}`

Deletes an SSO connector from the account.

Accepted token permissions (at least one required): `SSO Connector Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete-sso-connector.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `sso_connector_id` (`delete-sso-connector.path.sso_connector_id`; string, required) — SSO Connector identifier tag.
  - maxLength: `32` · minLength: `32`

## Code samples

### cf CLI

```cf
cf iam sso delete <sso-connector-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/sso_connectors/$SSO_CONNECTOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const sso = await client.iam.sso.delete('023e105f4ecef8ad9ca31a8372d0c353', {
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
sso = client.iam.sso.delete(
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
  sso, err := client.IAM.SSO.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    iam.SSODeleteParams{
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
```

## Responses

### 200

Delete SSO connector response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  }
}
```

- `errors` (`delete-sso-connector.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`delete-sso-connector.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-sso-connector.response.200.errors.message`; string, required)
  - `documentation_url` (`delete-sso-connector.response.200.errors.documentation_url`; string, optional)
  - `source` (`delete-sso-connector.response.200.errors.source`; object, optional)
    - `pointer` (`delete-sso-connector.response.200.errors.source.pointer`; string, optional)
- `messages` (`delete-sso-connector.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`delete-sso-connector.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`delete-sso-connector.response.200.messages.message`; string, required)
  - `documentation_url` (`delete-sso-connector.response.200.messages.documentation_url`; string, optional)
  - `source` (`delete-sso-connector.response.200.messages.source`; object, optional)
    - `pointer` (`delete-sso-connector.response.200.messages.source.pointer`; string, optional)
- `success` (`delete-sso-connector.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`delete-sso-connector.response.200.result`; object, optional, nullable)
  - `id` (`delete-sso-connector.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Delete SSO connector response failure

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

- `errors` (`delete-sso-connector.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`delete-sso-connector.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`delete-sso-connector.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`delete-sso-connector.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/sso/methods/delete/index.md
