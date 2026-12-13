---
title: "Begin SSO connector verification"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Begin SSO connector verification

Path: API Reference › IAM › SSO

`POST /accounts/{account_id}/sso_connectors/{sso_connector_id}/begin_verification`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/sso_connectors/{sso_connector_id}/begin_verification`

Validates the user has added the DNS TXT record required for validating ownership of the domain they are trying to set up a connector for.

Accepted token permissions (at least one required): `SSO Connector Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`begin-sso-connector-verification.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `sso_connector_id` (`begin-sso-connector-verification.path.sso_connector_id`; string, required) — SSO Connector identifier tag.
  - maxLength: `32` · minLength: `32`

## Code samples

### cf CLI

```cf
cf iam sso begin-verification <sso-connector-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/sso_connectors/$SSO_CONNECTOR_ID/begin_verification \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.iam.sso.beginVerification('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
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
response = client.iam.sso.begin_verification(
    sso_connector_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/iam"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.IAM.SSO.BeginVerification(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    iam.SSOBeginVerificationParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

Begin SSO connector verification process response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`begin-sso-connector-verification.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`begin-sso-connector-verification.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`begin-sso-connector-verification.response.200.errors.message`; string, required)
  - `documentation_url` (`begin-sso-connector-verification.response.200.errors.documentation_url`; string, optional)
  - `source` (`begin-sso-connector-verification.response.200.errors.source`; object, optional)
    - `pointer` (`begin-sso-connector-verification.response.200.errors.source.pointer`; string, optional)
- `messages` (`begin-sso-connector-verification.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`begin-sso-connector-verification.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`begin-sso-connector-verification.response.200.messages.message`; string, required)
  - `documentation_url` (`begin-sso-connector-verification.response.200.messages.documentation_url`; string, optional)
  - `source` (`begin-sso-connector-verification.response.200.messages.source`; object, optional)
    - `pointer` (`begin-sso-connector-verification.response.200.messages.source.pointer`; string, optional)
- `success` (`begin-sso-connector-verification.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Begin SSO connector verification process response failure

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

- `errors` (`begin-sso-connector-verification.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`begin-sso-connector-verification.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`begin-sso-connector-verification.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`begin-sso-connector-verification.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/sso/methods/begin-verification/index.md
