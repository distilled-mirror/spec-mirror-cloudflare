---
title: "Delete an Access reusable policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an Access reusable policy

Path: API Reference › Zero Trust › Access › Policies

`DELETE /accounts/{account_id}/access/policies/{policy_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/policies/{policy_id}`

Deletes an Access reusable policy.

Accepted token permissions (at least one required): `Access: Policies Write`, `Zero Trust Write`, `Access: Apps and Policies Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-policies-delete-an-access-reusable-policy.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_id` (`access-policies-delete-an-access-reusable-policy.path.policy_id`; string, required) — The UUID of the policy
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf zero-trust access policies delete <policy-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/policies/$POLICY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const policy = await client.zeroTrust.access.policies.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(policy.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
policy = client.zero_trust.access.policies.delete(
    policy_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(policy.id)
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
  policy, err := client.ZeroTrust.Access.Policies.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessPolicyDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", policy.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_policy" "example_zero_trust_access_policy" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  decision = "allow"
  include = [{
    certificate = {

    }
  }]
  name = "Allow devs"
  approval_groups = [{
    approvals_needed = 1
    email_addresses = ["test1@cloudflare.com", "test2@cloudflare.com"]
    email_list_uuid = "email_list_uuid"
  }, {
    approvals_needed = 3
    email_addresses = ["test@cloudflare.com", "test2@cloudflare.com"]
    email_list_uuid = "597147a1-976b-4ef2-9af0-81d5d007fc34"
  }]
  approval_required = true
  connection_rules = {
    rdp = {
      allowed_clipboard_local_to_remote_formats = ["text", "file"]
      allowed_clipboard_remote_to_local_formats = ["text", "file"]
    }
  }
  exclude = [{
    certificate = {

    }
  }]
  isolation_required = false
  mfa_config = {
    allowed_authenticators = ["totp", "biometrics", "security_key"]
    mfa_disabled = false
    session_duration = "24h"
  }
  policy_resolution_account_id = "policy_resolution_account_id"
  purpose_justification_prompt = "Please enter a justification for entering this protected domain."
  purpose_justification_required = true
  require = [{
    certificate = {

    }
  }]
  session_duration = "24h"
}

# Import an existing cloudflare_zero_trust_access_policy:
# terraform import cloudflare_zero_trust_access_policy.example '<account_id>/<policy_id>'
```

## Responses

### 202

Delete an Access reusable policy response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

- `errors` (`access-policies-delete-an-access-reusable-policy.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-policies-delete-an-access-reusable-policy.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policies-delete-an-access-reusable-policy.response.202.errors.message`; string, required)
  - `documentation_url` (`access-policies-delete-an-access-reusable-policy.response.202.errors.documentation_url`; string, optional)
  - `source` (`access-policies-delete-an-access-reusable-policy.response.202.errors.source`; object, optional)
    - `pointer` (`access-policies-delete-an-access-reusable-policy.response.202.errors.source.pointer`; string, optional)
- `messages` (`access-policies-delete-an-access-reusable-policy.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-policies-delete-an-access-reusable-policy.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-policies-delete-an-access-reusable-policy.response.202.messages.message`; string, required)
  - `documentation_url` (`access-policies-delete-an-access-reusable-policy.response.202.messages.documentation_url`; string, optional)
  - `source` (`access-policies-delete-an-access-reusable-policy.response.202.messages.source`; object, optional)
    - `pointer` (`access-policies-delete-an-access-reusable-policy.response.202.messages.source.pointer`; string, optional)
- `success` (`access-policies-delete-an-access-reusable-policy.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-policies-delete-an-access-reusable-policy.response.202.result`; object, optional)
  - `id` (`access-policies-delete-an-access-reusable-policy.response.202.result.id`; string, optional) — The UUID of the policy
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

### 4XX

Delete an Access reusable policy response failure.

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

- `errors` (`access-policies-delete-an-access-reusable-policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-policies-delete-an-access-reusable-policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-policies-delete-an-access-reusable-policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-policies-delete-an-access-reusable-policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/policies/methods/delete/index.md
