---
title: "Retrieves Account State"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieves Account State

Path: API Reference › Security Insights › State

`GET /accounts/{account_id}/security-center/state`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/security-center/state`

Returns account-level Security Center state: whether scans are enabled for the account and whether the account was recently reactivated from a dormant state.

Accepted token permissions (at least one required): `Account Security Center Insights Write`, `Account Security Center Insights Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get-security-center-account-state.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf security-insights state get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/security-center/state \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const state = await client.securityCenter.state.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(state.recent_dormant_reactivation);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
state = client.security_center.state.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(state.recent_dormant_reactivation)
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
  state, err := client.SecurityCenter.State.Get(context.TODO(), security_center.StateGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", state.RecentDormantReactivation)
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
    "recent_dormant_reactivation": false,
    "scans_enabled": true
  }
}
```

- `errors` (`get-security-center-account-state.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-account-state.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-account-state.response.200.errors.message`; string, required)
  - `documentation_url` (`get-security-center-account-state.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-security-center-account-state.response.200.errors.source`; object, optional)
    - `pointer` (`get-security-center-account-state.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-security-center-account-state.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-security-center-account-state.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-security-center-account-state.response.200.messages.message`; string, required)
  - `documentation_url` (`get-security-center-account-state.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-security-center-account-state.response.200.messages.source`; object, optional)
    - `pointer` (`get-security-center-account-state.response.200.messages.source.pointer`; string, optional)
- `success` (`get-security-center-account-state.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-security-center-account-state.response.200.result`; object, optional)
  - `recent_dormant_reactivation` (`get-security-center-account-state.response.200.result.recent_dormant_reactivation`; boolean, required) — Whether the account was recently reactivated from a dormant state (used to show the reactivation banner).
    - example: `false`
  - `scans_enabled` (`get-security-center-account-state.response.200.result.scans_enabled`; boolean, required) — Whether on-demand and scheduled scans are enabled for the account.
    - example: `true`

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

- `errors` (`get-security-center-account-state.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-security-center-account-state.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-security-center-account-state.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-security-center-account-state.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/security-insights/state/methods/get/index.md
