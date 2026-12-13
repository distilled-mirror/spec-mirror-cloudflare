---
title: "Test Access policies"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Test Access policies

Path: API Reference › Zero Trust › Access › Applications › User Policy Checks

`GET /{account_or_zone}/{account_or_zone_id}/access/apps/{app_id}/user_policy_checks`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/apps/{app_id}/user_policy_checks`

Tests if a specific user has permission to access an application.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-applications-test-access-policies.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `app_id` (`access-applications-test-access-policies.path.app_id`; any of, required)
  - any of the following: `access_identifier`, `access_uuid`
- `account_or_zone_id` (`access-applications-test-access-policies.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access applications user-policy-checks list \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/apps/$APP_ID/user_policy_checks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const userPolicyChecks = await client.zeroTrust.access.applications.userPolicyChecks.list(
  '023e105f4ecef8ad9ca31a8372d0c353',
  { account_id: 'account_id' },
);

console.log(userPolicyChecks.user_identity);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
user_policy_checks = client.zero_trust.access.applications.user_policy_checks.list(
    app_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="account_id",
)
print(user_policy_checks.user_identity)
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
  userPolicyChecks, err := client.ZeroTrust.Access.Applications.UserPolicyChecks.List(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    zero_trust.AccessApplicationUserPolicyCheckListParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", userPolicyChecks.UserIdentity)
}

```

## Responses

### 200

Test Access policies response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "app_state": {
      "app_uid": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "aud": "737646a56ab1df6ec9bddc7e5ca84eaf3b0768850f3ffb5d74f1534911fe389",
      "hostname": "test.com",
      "name": "Test App",
      "policies": [
        {
          "decision": "allow",
          "exclude": [],
          "include": [
            {
              "_type": "email",
              "email": "testuser@gmail.com"
            }
          ],
          "precedence": 1,
          "require": [],
          "status": "Success"
        }
      ],
      "status": "Success"
    },
    "user_identity": {
      "account_id": "41ecfbb341f033e52b46742756aabb8b",
      "device_sessions": {},
      "email": "testuser@gmail.com",
      "geo": {
        "country": "US"
      },
      "iat": 0,
      "id": "1164449231815010287495",
      "is_gateway": false,
      "is_warp": false,
      "name": "Test User",
      "user_uuid": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "version": 0
    }
  }
}
```

- `errors` (`access-applications-test-access-policies.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-applications-test-access-policies.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-applications-test-access-policies.response.200.errors.message`; string, required)
  - `documentation_url` (`access-applications-test-access-policies.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-applications-test-access-policies.response.200.errors.source`; object, optional)
    - `pointer` (`access-applications-test-access-policies.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-applications-test-access-policies.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-applications-test-access-policies.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-applications-test-access-policies.response.200.messages.message`; string, required)
  - `documentation_url` (`access-applications-test-access-policies.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-applications-test-access-policies.response.200.messages.source`; object, optional)
    - `pointer` (`access-applications-test-access-policies.response.200.messages.source.pointer`; string, optional)
- `success` (`access-applications-test-access-policies.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-applications-test-access-policies.response.200.result`; object, optional)
  - `app_state` (`access-applications-test-access-policies.response.200.result.app_state`; object, optional)
    - `app_uid` (`access-applications-test-access-policies.response.200.result.app_state.app_uid`; string, optional) — UUID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `aud` (`access-applications-test-access-policies.response.200.result.app_state.aud`; string, optional)
      - example: `"737646a56ab1df6ec9bddc7e5ca84eaf3b0768850f3ffb5d74f1534911fe389"`
    - `hostname` (`access-applications-test-access-policies.response.200.result.app_state.hostname`; string, optional)
      - example: `"test.com"`
    - `name` (`access-applications-test-access-policies.response.200.result.app_state.name`; string, optional)
      - example: `"Test App"`
    - `policies` (`access-applications-test-access-policies.response.200.result.app_state.policies`; array of object, optional)
      - example: `[{"decision":"allow","exclude":[],"include":[{"_type":"email","email":"testuser@gmail.com"}],"precedence":1,"require":[],"status":"Success"}]`
    - `status` (`access-applications-test-access-policies.response.200.result.app_state.status`; string, optional)
      - example: `"Success"`
  - `user_identity` (`access-applications-test-access-policies.response.200.result.user_identity`; object, optional)
    - `account_id` (`access-applications-test-access-policies.response.200.result.user_identity.account_id`; string, optional)
      - example: `"41ecfbb341f033e52b46742756aabb8b"`
    - `device_sessions` (`access-applications-test-access-policies.response.200.result.user_identity.device_sessions`; object, optional)
      - example: `{}`
    - `email` (`access-applications-test-access-policies.response.200.result.user_identity.email`; string, optional)
      - example: `"testuser@gmail.com"`
    - `geo` (`access-applications-test-access-policies.response.200.result.user_identity.geo`; object, optional)
      - `country` (`access-applications-test-access-policies.response.200.result.user_identity.geo.country`; string, optional)
        - example: `"US"`
    - `iat` (`access-applications-test-access-policies.response.200.result.user_identity.iat`; integer, optional)
    - `id` (`access-applications-test-access-policies.response.200.result.user_identity.id`; string, optional)
      - example: `"1164449231815010287495"`
    - `is_gateway` (`access-applications-test-access-policies.response.200.result.user_identity.is_gateway`; boolean, optional)
      - example: `false`
    - `is_warp` (`access-applications-test-access-policies.response.200.result.user_identity.is_warp`; boolean, optional)
      - example: `false`
    - `name` (`access-applications-test-access-policies.response.200.result.user_identity.name`; string, optional)
      - example: `"Test User"`
    - `user_uuid` (`access-applications-test-access-policies.response.200.result.user_identity.user_uuid`; string, optional) — UUID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `version` (`access-applications-test-access-policies.response.200.result.user_identity.version`; integer, optional)

### 4XX

Test Access policies response failure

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

- `errors` (`access-applications-test-access-policies.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-applications-test-access-policies.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-applications-test-access-policies.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-applications-test-access-policies.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/applications/user-policy-checks/methods/list/index.md
