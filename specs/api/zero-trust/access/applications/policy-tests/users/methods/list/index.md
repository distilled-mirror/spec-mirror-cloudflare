---
title: "Get an Access policy test users page"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an Access policy test users page

Path: API Reference › Zero Trust › Access › Applications › Policy Tests › Users

`GET /accounts/{account_id}/access/policy-tests/{policy_test_id}/users`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/policy-tests/{policy_test_id}/users`

Fetches a single page of user results from an Access policy test.

Accepted token permissions (at least one required): `Access: Policy Test Write`, `Access: Policy Test Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-policy-tests-get-a-user-page.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_test_id` (`access-policy-tests-get-a-user-page.path.policy_test_id`; string, required) — The UUID of the policy test.
  - maxLength: `64` · example: `"f1a8b3c9d4e5f6789a0b1c2d3e4f5678a9b0c1d2e3f4a5b67890c1d2e3f4b5a6"`

## Query parameters

- `page` (`access-policy-tests-get-a-user-page.query.page`; integer, optional) — Page number of results.
  - default: `1`
- `per_page` (`access-policy-tests-get-a-user-page.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `1000` · minimum: `1` · default: `25`
- `status` (`access-policy-tests-get-a-user-page.query.status`; string, optional) — Filter users by their policy evaluation status.
  - one of `"success"`, `"fail"`, `"error"`

## Code samples

### cf CLI

```cf
cf zero-trust access applications policy-tests users list \
    --policy-test-id <policy-test-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/policy-tests/$POLICY_TEST_ID/users \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const userListResponse of client.zeroTrust.access.applications.policyTests.users.list(
  'f1a8b3c9d4e5f6789a0b1c2d3e4f5678a9b0c1d2e3f4a5b67890c1d2e3f4b5a6',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(userListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.applications.policy_tests.users.list(
    policy_test_id="f1a8b3c9d4e5f6789a0b1c2d3e4f5678a9b0c1d2e3f4a5b67890c1d2e3f4b5a6",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Access.Applications.PolicyTests.Users.List(
    context.TODO(),
    "f1a8b3c9d4e5f6789a0b1c2d3e4f5678a9b0c1d2e3f4a5b67890c1d2e3f4b5a6",
    zero_trust.AccessApplicationPolicyTestUserListParams{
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

Get an Access policy tester users page response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "email": "jdoe@example.com",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "name": "Jane Doe",
      "status": "approved"
    }
  ]
}
```

- `errors` (`access-policy-tests-get-a-user-page.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-policy-tests-get-a-user-page.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policy-tests-get-a-user-page.response.200.errors.message`; string, required)
  - `documentation_url` (`access-policy-tests-get-a-user-page.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-policy-tests-get-a-user-page.response.200.errors.source`; object, optional)
    - `pointer` (`access-policy-tests-get-a-user-page.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-policy-tests-get-a-user-page.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-policy-tests-get-a-user-page.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policy-tests-get-a-user-page.response.200.messages.message`; string, required)
  - `documentation_url` (`access-policy-tests-get-a-user-page.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-policy-tests-get-a-user-page.response.200.messages.source`; object, optional)
    - `pointer` (`access-policy-tests-get-a-user-page.response.200.messages.source.pointer`; string, optional)
- `success` (`access-policy-tests-get-a-user-page.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-policy-tests-get-a-user-page.response.200.result`; array of object, optional) — Page of processed users.
  - `email` (`access-policy-tests-get-a-user-page.response.200.result.email`; string, optional) — The email of the user.
    - format: `email` · example: `"jdoe@example.com"`
  - `id` (`access-policy-tests-get-a-user-page.response.200.result.id`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `name` (`access-policy-tests-get-a-user-page.response.200.result.name`; string, optional) — The name of the user.
    - example: `"Jane Doe"`
  - `status` (`access-policy-tests-get-a-user-page.response.200.result.status`; string, optional) — Policy evaluation result for an individual user.
    - one of `"approved"`, `"blocked"`, `"error"` · example: `"approved"`

### 400

Get an Access policy tester users page response failure.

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

- `errors` (`access-policy-tests-get-a-user-page.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-policy-tests-get-a-user-page.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`access-policy-tests-get-a-user-page.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`access-policy-tests-get-a-user-page.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/applications/policy-tests/users/methods/list/index.md
