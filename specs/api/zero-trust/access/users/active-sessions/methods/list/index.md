---
title: "Get active sessions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get active sessions

Path: API Reference › Zero Trust › Access › Users › Active Sessions

`GET /accounts/{account_id}/access/users/{user_id}/active_sessions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/users/{user_id}/active_sessions`

Get active sessions for a single user.

Accepted token permissions (at least one required): `Access: Users Write`, `Access: Users Read`, `Access: Audit Logs Read`, `Zero Trust Read`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `user_id` (`zero-trust-users-get-active-sessions.path.user_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`zero-trust-users-get-active-sessions.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access users active-sessions list \
    --user-id <user-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/users/$USER_ID/active_sessions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const activeSessionListResponse of client.zeroTrust.access.users.activeSessions.list(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(activeSessionListResponse.expiration);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.users.active_sessions.list(
    user_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.expiration)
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
  page, err := client.ZeroTrust.Access.Users.ActiveSessions.List(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessUserActiveSessionListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Get active sessions response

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
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "expiration": 1694813506,
      "metadata": {
        "apps": {
          "property1": {
            "hostname": "test.example.com",
            "name": "app name",
            "type": "self_hosted",
            "uid": "cc2a8145-0128-4429-87f3-872c4d380c4e"
          },
          "property2": {
            "hostname": "test.example.com",
            "name": "app name",
            "type": "self_hosted",
            "uid": "cc2a8145-0128-4429-87f3-872c4d380c4e"
          }
        },
        "expires": 1694813506,
        "iat": 1694791905,
        "nonce": "X1aXj1lFVcqqyoXF",
        "ttl": 21600
      },
      "name": "string"
    }
  ]
}
```

- `errors` (`zero-trust-users-get-active-sessions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-users-get-active-sessions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-users-get-active-sessions.response.200.errors.message`; string, required)
  - `documentation_url` (`zero-trust-users-get-active-sessions.response.200.errors.documentation_url`; string, optional)
  - `source` (`zero-trust-users-get-active-sessions.response.200.errors.source`; object, optional)
    - `pointer` (`zero-trust-users-get-active-sessions.response.200.errors.source.pointer`; string, optional)
- `messages` (`zero-trust-users-get-active-sessions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-users-get-active-sessions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-users-get-active-sessions.response.200.messages.message`; string, required)
  - `documentation_url` (`zero-trust-users-get-active-sessions.response.200.messages.documentation_url`; string, optional)
  - `source` (`zero-trust-users-get-active-sessions.response.200.messages.source`; object, optional)
    - `pointer` (`zero-trust-users-get-active-sessions.response.200.messages.source.pointer`; string, optional)
- `success` (`zero-trust-users-get-active-sessions.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`zero-trust-users-get-active-sessions.response.200.result_info`; object, optional)
  - `count` (`zero-trust-users-get-active-sessions.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`zero-trust-users-get-active-sessions.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`zero-trust-users-get-active-sessions.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`zero-trust-users-get-active-sessions.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`zero-trust-users-get-active-sessions.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`zero-trust-users-get-active-sessions.response.200.result`; array of object, optional)
  - `expiration` (`zero-trust-users-get-active-sessions.response.200.result.expiration`; integer, optional)
    - example: `1694813506`
  - `metadata` (`zero-trust-users-get-active-sessions.response.200.result.metadata`; object, optional)
    - `apps` (`zero-trust-users-get-active-sessions.response.200.result.metadata.apps`; map of object, optional)
    - `expires` (`zero-trust-users-get-active-sessions.response.200.result.metadata.expires`; integer, optional)
      - example: `1694813506`
    - `iat` (`zero-trust-users-get-active-sessions.response.200.result.metadata.iat`; integer, optional)
      - example: `1694791905`
    - `nonce` (`zero-trust-users-get-active-sessions.response.200.result.metadata.nonce`; string, optional)
      - example: `"X1aXj1lFVcqqyoXF"`
    - `ttl` (`zero-trust-users-get-active-sessions.response.200.result.metadata.ttl`; integer, optional)
      - example: `21600`
  - `name` (`zero-trust-users-get-active-sessions.response.200.result.name`; string, optional)

### 4XX

Get active sessions response failure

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

- `errors` (`zero-trust-users-get-active-sessions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-users-get-active-sessions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-users-get-active-sessions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-users-get-active-sessions.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/users/active-sessions/methods/list/index.md
