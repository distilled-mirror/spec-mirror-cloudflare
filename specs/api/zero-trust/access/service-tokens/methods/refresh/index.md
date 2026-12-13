---
title: "Refresh a service token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Refresh a service token

Path: API Reference › Zero Trust › Access › Service Tokens

`POST /accounts/{account_id}/access/service_tokens/{service_token_id}/refresh`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/service_tokens/{service_token_id}/refresh`

Refreshes the expiration of a service token.

Accepted token permissions (at least one required): `Access: Service Tokens Write`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `service_token_id` (`access-service-tokens-refresh-a-service-token.path.service_token_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`access-service-tokens-refresh-a-service-token.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access service-tokens refresh <service-token-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/service_tokens/$SERVICE_TOKEN_ID/refresh \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const serviceToken = await client.zeroTrust.access.serviceTokens.refresh(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(serviceToken.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
service_token = client.zero_trust.access.service_tokens.refresh(
    service_token_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(service_token.id)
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
  serviceToken, err := client.ZeroTrust.Access.ServiceTokens.Refresh(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessServiceTokenRefreshParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", serviceToken.ID)
}

```

## Responses

### 200

Refresh a service token response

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
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`access-service-tokens-refresh-a-service-token.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-service-tokens-refresh-a-service-token.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-service-tokens-refresh-a-service-token.response.200.errors.message`; string, required)
  - `documentation_url` (`access-service-tokens-refresh-a-service-token.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-service-tokens-refresh-a-service-token.response.200.errors.source`; object, optional)
    - `pointer` (`access-service-tokens-refresh-a-service-token.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-service-tokens-refresh-a-service-token.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-service-tokens-refresh-a-service-token.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-service-tokens-refresh-a-service-token.response.200.messages.message`; string, required)
  - `documentation_url` (`access-service-tokens-refresh-a-service-token.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-service-tokens-refresh-a-service-token.response.200.messages.source`; object, optional)
    - `pointer` (`access-service-tokens-refresh-a-service-token.response.200.messages.source.pointer`; string, optional)
- `success` (`access-service-tokens-refresh-a-service-token.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-service-tokens-refresh-a-service-token.response.200.result`; object, optional)
  - `client_id` (`access-service-tokens-refresh-a-service-token.response.200.result.client_id`; string, optional) — The Client ID for the service token. Access will check for this value in the `CF-Access-Client-ID` request header.
    - example: `"88bf3b6d86161464f6509f7219099e57.access.example.com"`
  - `created_at` (`access-service-tokens-refresh-a-service-token.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `duration` (`access-service-tokens-refresh-a-service-token.response.200.result.duration`; string, optional) — The duration for how long the service token will be valid. Must be in the format `300ms` or `2h45m`, or the special value `forever` for non-expiring tokens. Valid time units are: ns, us (or µs), ms, s, m, h. The default is 1 year in hours (8760h).
    - default: `"8760h"` · example: `"60m"`
  - `enabled` (`access-service-tokens-refresh-a-service-token.response.200.result.enabled`; boolean, optional) — Whether the service token is enabled. A disabled service token cannot be used to authenticate; both its current and previous `client_secret` stop being accepted, but the token itself is preserved and can be re-enabled. A service token reported as leaked is disabled automatically and cannot be re-enabled until its secret is rotated; attempting to do so returns a 409. Defaults to enabled when omitted on create.
  - `expires_at` (`access-service-tokens-refresh-a-service-token.response.200.result.expires_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`access-service-tokens-refresh-a-service-token.response.200.result.id`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `last_seen_at` (`access-service-tokens-refresh-a-service-token.response.200.result.last_seen_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `leak_report_url` (`access-service-tokens-refresh-a-service-token.response.200.result.leak_report_url`; string, optional) — Where the leaked `client_secret` was found, if provided by the reporter. Omitted if the token has not been reported as leaked.
    - format: `uri` · example: `"https://github.com/example/repo/blob/main/config.yaml"`
  - `leak_reported_at` (`access-service-tokens-refresh-a-service-token.response.200.result.leak_reported_at`; string, optional) — When a secret scanning partner reported this service token's `client_secret` as leaked. A leaked service token is disabled and must be rotated before it can be re-enabled. Cleared once the secret is rotated. Omitted if the token has not been reported as leaked.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `leak_reporter` (`access-service-tokens-refresh-a-service-token.response.200.result.leak_reporter`; string, optional) — The secret scanning partner that reported the leak. Omitted if the token has not been reported as leaked.
    - example: `"github"`
  - `name` (`access-service-tokens-refresh-a-service-token.response.200.result.name`; string, optional) — The name of the service token.
    - example: `"CI/CD token"`
  - `tags` (`access-service-tokens-refresh-a-service-token.response.200.result.tags`; map of string, optional, nullable) — Tags associated with the service token, as key-value pairs. On update, replaces all existing tags.
    - example: `{"environment":"production"}`
  - `updated_at` (`access-service-tokens-refresh-a-service-token.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Refresh a service token response failure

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

- `errors` (`access-service-tokens-refresh-a-service-token.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-service-tokens-refresh-a-service-token.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-service-tokens-refresh-a-service-token.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-service-tokens-refresh-a-service-token.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/service-tokens/methods/refresh/index.md
