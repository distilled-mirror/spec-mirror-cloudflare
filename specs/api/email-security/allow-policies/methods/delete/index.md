---
title: "Delete an email allow policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an email allow policy

Path: API Reference › Email Security › Allow Policies

`DELETE /accounts/{account_id}/email-security/settings/allow_policies/{policy_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/allow_policies/{policy_id}`

Removes an allow policy. After deletion, emails matching this pattern will be subject to normal security scanning and disposition actions.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_delete_allow_policy.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_id` (`email_security_delete_allow_policy.path.policy_id`; string, required) — Allow policy identifier.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf email-security allow-policies delete <policy-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/allow_policies/$POLICY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const allowPolicy = await client.emailSecurity.settings.allowPolicies.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(allowPolicy.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
allow_policy = client.email_security.settings.allow_policies.delete(
    policy_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(allow_policy.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/email_security"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  allowPolicy, err := client.EmailSecurity.Settings.AllowPolicies.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    email_security.SettingAllowPolicyDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", allowPolicy.ID)
}

```

### Terraform

```terraform
resource "cloudflare_email_security_allow_policy" "example_email_security_allow_policy" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  is_acceptable_sender = false
  is_exempt_recipient = false
  is_regex = false
  is_trusted_sender = true
  pattern = "test@example.com"
  pattern_type = "EMAIL"
  verify_sender = true
  comments = "Trust all messages send from test@example.com"
  expires_at = "2027-01-01T00:00:00Z"
  is_recipient = false
  is_sender = true
  is_spoof = false
}

# Import an existing cloudflare_email_security_allow_policy:
# terraform import cloudflare_email_security_allow_policy.example '<account_id>/<policy_id>'
```

## Responses

### 200

Deleted allow policy.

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

- `errors` (`email_security_delete_allow_policy.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_delete_allow_policy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_delete_allow_policy.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_delete_allow_policy.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_delete_allow_policy.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_delete_allow_policy.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_delete_allow_policy.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_delete_allow_policy.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_delete_allow_policy.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_delete_allow_policy.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_delete_allow_policy.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_delete_allow_policy.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_delete_allow_policy.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_delete_allow_policy.response.200.result`; object, optional)
  - `id` (`email_security_delete_allow_policy.response.200.result.id`; string, required) — Allow policy identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

### 4XX

Client error.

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

- `errors` (`email_security_delete_allow_policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_delete_allow_policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_delete_allow_policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_delete_allow_policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/allow-policies/methods/delete/index.md
