---
title: "Get the current status of a given Access policy test"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get the current status of a given Access policy test

Path: API Reference › Zero Trust › Access › Applications › Policy Tests

`GET /accounts/{account_id}/access/policy-tests/{policy_test_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/policy-tests/{policy_test_id}`

Fetches the current status of a given Access policy test.

Accepted token permissions (at least one required): `Access: Policy Test Write`, `Access: Policy Test Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-policy-tests-get-an-update.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_test_id` (`access-policy-tests-get-an-update.path.policy_test_id`; string, required) — The UUID of the policy test.
  - maxLength: `64` · example: `"f1a8b3c9d4e5f6789a0b1c2d3e4f5678a9b0c1d2e3f4a5b67890c1d2e3f4b5a6"`

## Code samples

### cf CLI

```cf
cf zero-trust access applications policy-tests get <policy-test-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/policy-tests/$POLICY_TEST_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const policyTest = await client.zeroTrust.access.applications.policyTests.get(
  'f1a8b3c9d4e5f6789a0b1c2d3e4f5678a9b0c1d2e3f4a5b67890c1d2e3f4b5a6',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(policyTest.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
policy_test = client.zero_trust.access.applications.policy_tests.get(
    policy_test_id="f1a8b3c9d4e5f6789a0b1c2d3e4f5678a9b0c1d2e3f4a5b67890c1d2e3f4b5a6",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(policy_test.id)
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
  policyTest, err := client.ZeroTrust.Access.Applications.PolicyTests.Get(
    context.TODO(),
    "f1a8b3c9d4e5f6789a0b1c2d3e4f5678a9b0c1d2e3f4a5b67890c1d2e3f4b5a6",
    zero_trust.AccessApplicationPolicyTestGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", policyTest.ID)
}

```

## Responses

### 200

Get an Access policy test update response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f1a8b3c9d4e5f6789a0b1c2d3e4f5678a9b0c1d2e3f4a5b67890c1d2e3f4b5a6",
    "percent_approved": 25,
    "percent_blocked": 25,
    "percent_errored": 25,
    "percent_users_processed": 50,
    "status": "complete",
    "total_users": 20,
    "users_approved": 5,
    "users_blocked": 5,
    "users_errored": 5
  }
}
```

- `errors` (`access-policy-tests-get-an-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-policy-tests-get-an-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policy-tests-get-an-update.response.200.errors.message`; string, required)
  - `documentation_url` (`access-policy-tests-get-an-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-policy-tests-get-an-update.response.200.errors.source`; object, optional)
    - `pointer` (`access-policy-tests-get-an-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-policy-tests-get-an-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-policy-tests-get-an-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policy-tests-get-an-update.response.200.messages.message`; string, required)
  - `documentation_url` (`access-policy-tests-get-an-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-policy-tests-get-an-update.response.200.messages.source`; object, optional)
    - `pointer` (`access-policy-tests-get-an-update.response.200.messages.source.pointer`; string, optional)
- `success` (`access-policy-tests-get-an-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-policy-tests-get-an-update.response.200.result`; object, optional)
  - `id` (`access-policy-tests-get-an-update.response.200.result.id`; string, optional) — The UUID of the policy test.
    - maxLength: `64` · example: `"f1a8b3c9d4e5f6789a0b1c2d3e4f5678a9b0c1d2e3f4a5b67890c1d2e3f4b5a6"`
  - `percent_approved` (`access-policy-tests-get-an-update.response.200.result.percent_approved`; integer, optional) — The percentage of (processed) users approved based on policy evaluation results.
    - example: `25`
  - `percent_blocked` (`access-policy-tests-get-an-update.response.200.result.percent_blocked`; integer, optional) — The percentage of (processed) users blocked based on policy evaluation results.
    - example: `25`
  - `percent_errored` (`access-policy-tests-get-an-update.response.200.result.percent_errored`; integer, optional) — The percentage of (processed) users errored based on policy evaluation results.
    - example: `25`
  - `percent_users_processed` (`access-policy-tests-get-an-update.response.200.result.percent_users_processed`; integer, optional) — The percentage of users processed so far (of the entire user base).
    - example: `50`
  - `status` (`access-policy-tests-get-an-update.response.200.result.status`; string, optional) — The status of the policy test.
    - one of `"blocked"`, `"processing"`, `"exceeded time"`, `"complete"` · example: `"complete"`
  - `total_users` (`access-policy-tests-get-an-update.response.200.result.total_users`; integer, optional) — The total number of users in the user base.
    - example: `20`
  - `users_approved` (`access-policy-tests-get-an-update.response.200.result.users_approved`; integer, optional) — The number of (processed) users approved based on policy evaluation results.
    - example: `5`
  - `users_blocked` (`access-policy-tests-get-an-update.response.200.result.users_blocked`; integer, optional) — The number of (processed) users blocked based on policy evaluation results.
    - example: `5`
  - `users_errored` (`access-policy-tests-get-an-update.response.200.result.users_errored`; integer, optional) — The number of (processed) users errored based on policy evaluation results.
    - example: `5`

### 400

Get an Access policy test update response failure.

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

- `errors` (`access-policy-tests-get-an-update.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-policy-tests-get-an-update.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`access-policy-tests-get-an-update.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`access-policy-tests-get-an-update.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/applications/policy-tests/methods/get/index.md
