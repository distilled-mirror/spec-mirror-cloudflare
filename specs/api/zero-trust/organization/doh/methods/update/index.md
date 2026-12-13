---
title: "Update your Zero Trust organization DoH settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update your Zero Trust organization DoH settings

Path: API Reference › Zero Trust › Organization › Doh

`PUT /accounts/{account_id}/access/organizations/doh`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/organizations/doh`

Updates the DoH settings for your Zero Trust organization.

Accepted token permissions (at least one required): `Access: Organizations Write`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `doh_jwt_duration` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.doh_jwt_duration`; string, optional) — The duration the DoH JWT is valid for. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h. Note that the maximum duration for this setting is the same as the key rotation period on the account. Default expiration is 24h
  - example: `"800h"`
- `service_token_id` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.service_token_id`; string, optional) — The uuid of the service token you want to use for DoH authentication
  - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Example request

```json
{
  "doh_jwt_duration": "800h",
  "service_token_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust organization doh update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/organizations/doh \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"doh_jwt_duration":"800h","service_token_id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const doh = await client.zeroTrust.organizations.doh.update({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(doh.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
doh = client.zero_trust.organizations.doh.update(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(doh.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  doh, err := client.ZeroTrust.Organizations.DOH.Update(context.TODO(), zero_trust.OrganizationDOHUpdateParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", doh.ID)
}

```

## Responses

### 201

Update your Zero Trust organization DoH settings response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "client_id": "88bf3b6d86161464f6509f7219099e57.access.example.com",
    "created_at": "2014-01-01T05:20:00.12345Z",
    "duration": "60m",
    "enabled": true,
    "expires_at": "2014-01-01T05:20:00.12345Z",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "last_seen_at": "2014-01-01T05:20:00.12345Z",
    "leak_report_url": "https://github.com/example/repo/blob/main/config.yaml",
    "leak_reported_at": "2014-01-01T05:20:00.12345Z",
    "leak_reporter": "github",
    "name": "CI/CD token",
    "tags": {
      "environment": "production"
    },
    "updated_at": "2014-01-01T05:20:00.12345Z",
    "doh_jwt_duration": "800h"
  }
}
```

- `errors` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.errors.message`; string, required)
  - `documentation_url` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.errors.documentation_url`; string, optional)
  - `source` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.errors.source`; object, optional)
    - `pointer` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.errors.source.pointer`; string, optional)
- `messages` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.messages.message`; string, required)
  - `documentation_url` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.messages.documentation_url`; string, optional)
  - `source` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.messages.source`; object, optional)
    - `pointer` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.messages.source.pointer`; string, optional)
- `success` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.result`; object, optional)
  - `doh_jwt_duration` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.201.result.doh_jwt_duration`; string, optional) — The duration the DoH JWT is valid for. Must be in the format `300ms` or `2h45m`. Valid time units are: ns, us (or µs), ms, s, m, h. Note that the maximum duration for this setting is the same as the key rotation period on the account. Default expiration is 24h
    - example: `"800h"`

### 4XX

Update your Zero Trust organization DoH settings response failure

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

- `errors` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-organization-update-your-zero-trust-organization-doh-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/organization/doh/methods/update/index.md
