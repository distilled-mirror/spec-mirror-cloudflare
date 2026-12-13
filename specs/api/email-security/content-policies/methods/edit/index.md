---
title: "Update a content policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a content policy

Path: API Reference › Email Security › Content Policies

`PATCH /accounts/{account_id}/email-security/settings/content_policies/{policy_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/content_policies/{policy_id}`

Updates an existing content policy. Only provided fields will be modified.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_update_content_policy.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_id` (`email_security_update_content_policy.path.policy_id`; string, required) — Content policy identifier.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `enabled` (`email_security_update_content_policy.enabled`; boolean, optional) — Whether the policy is active.
  - example: `true`
- `expires_at` (`email_security_update_content_policy.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
  - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
- `name` (`email_security_update_content_policy.name`; string, optional) — Human-readable name of the policy.
  - maxLength: `256` · minLength: `1` · example: `"Block phishing keywords"`
- `notes` (`email_security_update_content_policy.notes`; string, optional, nullable) — Optional note describing the purpose of the policy.
  - maxLength: `4096` · example: `"Blocks common phishing subject lines"`
- `pattern` (`email_security_update_content_policy.pattern`; string, optional) — Regular expression the policy matches against.
  - maxLength: `2048` · minLength: `1` · example: `"urgent.*verify.*account"`
- `targets` (`email_security_update_content_policy.targets`; array of string, optional) — Parts of the email the pattern is matched against.
  - one of `"SUBJECT"`, `"BODY"` · example: `["SUBJECT"]`

## Example request

```json
{
  "enabled": true,
  "expires_at": "2027-01-01T00:00:00Z",
  "name": "Block phishing keywords",
  "notes": "Blocks common phishing subject lines",
  "pattern": "urgent.*verify.*account",
  "targets": [
    "SUBJECT"
  ]
}
```

## Code samples

### cf CLI

```cf
cf email-security content-policies edit <policy-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/content_policies/$POLICY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"created_at":"2014-01-01T05:20:00.12345Z","enabled":true,"expires_at":"2027-01-01T00:00:00Z","id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415","modified_at":"2014-01-01T05:20:00.12345Z","name":"Block phishing keywords","notes":"Blocks common phishing subject lines","pattern":"urgent.*verify.*account","targets":["SUBJECT"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailSecurity.settings.contentPolicies.edit(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.email_security.settings.content_policies.edit(
    policy_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.id)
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
  response, err := client.EmailSecurity.Settings.ContentPolicies.Edit(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    email_security.SettingContentPolicyEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Updated content policy.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2014-01-01T05:20:00.12345Z",
    "enabled": true,
    "expires_at": "2027-01-01T00:00:00Z",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "modified_at": "2014-01-01T05:20:00.12345Z",
    "name": "Block phishing keywords",
    "notes": "Blocks common phishing subject lines",
    "pattern": "urgent.*verify.*account",
    "targets": [
      "SUBJECT"
    ]
  }
}
```

- `errors` (`email_security_update_content_policy.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_update_content_policy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_update_content_policy.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_update_content_policy.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_update_content_policy.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_update_content_policy.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_update_content_policy.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_update_content_policy.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_update_content_policy.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_update_content_policy.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_update_content_policy.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_update_content_policy.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_update_content_policy.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_update_content_policy.response.200.result`; object, optional) — A content policy pattern that matches against the subject or body of an email.
  - `created_at` (`email_security_update_content_policy.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `enabled` (`email_security_update_content_policy.response.200.result.enabled`; boolean, optional) — Whether the policy is active.
    - example: `true`
  - `expires_at` (`email_security_update_content_policy.response.200.result.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `id` (`email_security_update_content_policy.response.200.result.id`; string, optional) — Content policy identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `modified_at` (`email_security_update_content_policy.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `name` (`email_security_update_content_policy.response.200.result.name`; string, optional) — Human-readable name of the policy.
    - maxLength: `256` · minLength: `1` · example: `"Block phishing keywords"`
  - `notes` (`email_security_update_content_policy.response.200.result.notes`; string, optional, nullable) — Optional note describing the purpose of the policy.
    - maxLength: `4096` · example: `"Blocks common phishing subject lines"`
  - `pattern` (`email_security_update_content_policy.response.200.result.pattern`; string, optional) — Regular expression the policy matches against.
    - maxLength: `2048` · minLength: `1` · example: `"urgent.*verify.*account"`
  - `targets` (`email_security_update_content_policy.response.200.result.targets`; array of string, optional) — Parts of the email the pattern is matched against.
    - one of `"SUBJECT"`, `"BODY"` · example: `["SUBJECT"]`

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

- `errors` (`email_security_update_content_policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_update_content_policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_update_content_policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_update_content_policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/content-policies/methods/edit/index.md
