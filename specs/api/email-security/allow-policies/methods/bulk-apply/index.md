---
title: "Batch allow policy operations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Batch allow policy operations

Path: API Reference › Email Security › Allow Policies

`POST /accounts/{account_id}/email-security/settings/allow_policies/batch`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/allow_policies/batch`

Executes multiple allow policy operations atomically: delete, partially update,
replace, and create allow policies in a single request. All four operation arrays
(deletes, patches, puts, posts) are required and executed in order.
Send empty arrays for unused operations.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_batch_allow_policies.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `deletes` (`email_security_batch_allow_policies.deletes`; array of object, required) — IDs of the allow policies to delete.
  - `id` (`email_security_batch_allow_policies.deletes.id`; string, required) — Allow policy identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `patches` (`email_security_batch_allow_policies.patches`; array of unknown, required) — Partial updates to apply — each entry carries the policy's ID and only the fields to change.
  - `id` (`email_security_batch_allow_policies.patches.id`; string, required) — Allow policy identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `comments` (`email_security_batch_allow_policies.patches.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Trust all messages send from test@example.com"`
  - `expires_at` (`email_security_batch_allow_policies.patches.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `is_acceptable_sender` (`email_security_batch_allow_policies.patches.is_acceptable_sender`; boolean, optional) — Exempts messages from this sender from Spam, Spoof and Bulk dispositions only; Malicious and Suspicious dispositions still apply.
    - example: `false`
  - `is_exempt_recipient` (`email_security_batch_allow_policies.patches.is_exempt_recipient`; boolean, optional) — Bypasses all detections for messages to this recipient.
    - example: `false`
  - `is_recipient` (`email_security_batch_allow_policies.patches.is_recipient`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_exempt_recipient` instead. End of life: July 1, 2026.
    - example: `false`
  - `is_regex` (`email_security_batch_allow_policies.patches.is_regex`; boolean, optional)
    - example: `false`
  - `is_sender` (`email_security_batch_allow_policies.patches.is_sender`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_trusted_sender` instead. End of life: July 1, 2026.
    - example: `true`
  - `is_spoof` (`email_security_batch_allow_policies.patches.is_spoof`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_acceptable_sender` instead. End of life: July 1, 2026.
    - example: `false`
  - `is_trusted_sender` (`email_security_batch_allow_policies.patches.is_trusted_sender`; boolean, optional) — Bypasses all detections and link following for messages from this sender.
    - example: `true`
  - `pattern` (`email_security_batch_allow_policies.patches.pattern`; string, optional) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. The API also rejects a pattern that equals a domain onboarded to the account, ignoring case.
    - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
  - `pattern_type` (`email_security_batch_allow_policies.patches.pattern_type`; string, optional) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
    - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`
  - `verify_sender` (`email_security_batch_allow_policies.patches.verify_sender`; boolean, optional) — Enforce DMARC, SPF or DKIM authentication. When on, Email Security only honors policies that pass authentication.
    - example: `true`
- `posts` (`email_security_batch_allow_policies.posts`; array of unknown, required) — Allow policies to create.
  - `is_acceptable_sender` (`email_security_batch_allow_policies.posts.is_acceptable_sender`; boolean, required) — Exempts messages from this sender from Spam, Spoof and Bulk dispositions only; Malicious and Suspicious dispositions still apply.
    - example: `false`
  - `is_exempt_recipient` (`email_security_batch_allow_policies.posts.is_exempt_recipient`; boolean, required) — Bypasses all detections for messages to this recipient.
    - example: `false`
  - `is_regex` (`email_security_batch_allow_policies.posts.is_regex`; boolean, required)
    - example: `false`
  - `is_trusted_sender` (`email_security_batch_allow_policies.posts.is_trusted_sender`; boolean, required) — Bypasses all detections and link following for messages from this sender.
    - example: `true`
  - `pattern` (`email_security_batch_allow_policies.posts.pattern`; string, required) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. The API also rejects a pattern that equals a domain onboarded to the account, ignoring case.
    - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
  - `pattern_type` (`email_security_batch_allow_policies.posts.pattern_type`; string, required) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
    - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`
  - `verify_sender` (`email_security_batch_allow_policies.posts.verify_sender`; boolean, required) — Enforce DMARC, SPF or DKIM authentication. When on, Email Security only honors policies that pass authentication.
    - example: `true`
  - `comments` (`email_security_batch_allow_policies.posts.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Trust all messages send from test@example.com"`
  - `expires_at` (`email_security_batch_allow_policies.posts.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `is_recipient` (`email_security_batch_allow_policies.posts.is_recipient`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_exempt_recipient` instead. End of life: July 1, 2026.
    - example: `false`
  - `is_sender` (`email_security_batch_allow_policies.posts.is_sender`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_trusted_sender` instead. End of life: July 1, 2026.
    - example: `true`
  - `is_spoof` (`email_security_batch_allow_policies.posts.is_spoof`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_acceptable_sender` instead. End of life: July 1, 2026.
    - example: `false`
- `puts` (`email_security_batch_allow_policies.puts`; array of unknown, required) — Full replacements to apply — each entry carries the policy's ID and every field of its new value.
  - `id` (`email_security_batch_allow_policies.puts.id`; string, required) — Allow policy identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `is_acceptable_sender` (`email_security_batch_allow_policies.puts.is_acceptable_sender`; boolean, required) — Exempts messages from this sender from Spam, Spoof and Bulk dispositions only; Malicious and Suspicious dispositions still apply.
    - example: `false`
  - `is_exempt_recipient` (`email_security_batch_allow_policies.puts.is_exempt_recipient`; boolean, required) — Bypasses all detections for messages to this recipient.
    - example: `false`
  - `is_regex` (`email_security_batch_allow_policies.puts.is_regex`; boolean, required)
    - example: `false`
  - `is_trusted_sender` (`email_security_batch_allow_policies.puts.is_trusted_sender`; boolean, required) — Bypasses all detections and link following for messages from this sender.
    - example: `true`
  - `pattern` (`email_security_batch_allow_policies.puts.pattern`; string, required) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. The API also rejects a pattern that equals a domain onboarded to the account, ignoring case.
    - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
  - `pattern_type` (`email_security_batch_allow_policies.puts.pattern_type`; string, required) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
    - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`
  - `verify_sender` (`email_security_batch_allow_policies.puts.verify_sender`; boolean, required) — Enforce DMARC, SPF or DKIM authentication. When on, Email Security only honors policies that pass authentication.
    - example: `true`
  - `comments` (`email_security_batch_allow_policies.puts.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Trust all messages send from test@example.com"`
  - `expires_at` (`email_security_batch_allow_policies.puts.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `is_recipient` (`email_security_batch_allow_policies.puts.is_recipient`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_exempt_recipient` instead. End of life: July 1, 2026.
    - example: `false`
  - `is_sender` (`email_security_batch_allow_policies.puts.is_sender`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_trusted_sender` instead. End of life: July 1, 2026.
    - example: `true`
  - `is_spoof` (`email_security_batch_allow_policies.puts.is_spoof`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_acceptable_sender` instead. End of life: July 1, 2026.
    - example: `false`

## Example request

```json
{
  "deletes": [
    {
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ],
  "patches": [
    {
      "comments": "Trust all messages send from test@example.com",
      "expires_at": "2027-01-01T00:00:00Z",
      "is_acceptable_sender": false,
      "is_exempt_recipient": false,
      "is_recipient": false,
      "is_regex": false,
      "is_sender": true,
      "is_spoof": false,
      "is_trusted_sender": true,
      "pattern": "test@example.com",
      "pattern_type": "EMAIL",
      "verify_sender": true,
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ],
  "posts": [
    {
      "comments": "Trust all messages send from test@example.com",
      "expires_at": "2027-01-01T00:00:00Z",
      "is_acceptable_sender": false,
      "is_exempt_recipient": false,
      "is_recipient": false,
      "is_regex": false,
      "is_sender": true,
      "is_spoof": false,
      "is_trusted_sender": true,
      "pattern": "test@example.com",
      "pattern_type": "EMAIL",
      "verify_sender": true
    }
  ],
  "puts": [
    {
      "comments": "Trust all messages send from test@example.com",
      "expires_at": "2027-01-01T00:00:00Z",
      "is_acceptable_sender": false,
      "is_exempt_recipient": false,
      "is_recipient": false,
      "is_regex": false,
      "is_sender": true,
      "is_spoof": false,
      "is_trusted_sender": true,
      "pattern": "test@example.com",
      "pattern_type": "EMAIL",
      "verify_sender": true,
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf email-security allow-policies bulk-apply \
    --deletes <deletes> \
    --patches <patches> \
    --posts <posts> \
    --puts <puts>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/allow_policies/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"deletes":[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}],"patches":[{"created_at":"2014-01-01T05:20:00.12345Z","id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415","last_modified":"2014-01-01T05:20:00.12345Z"}],"posts":[{"created_at":"2014-01-01T05:20:00.12345Z","id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415","is_acceptable_sender":false,"is_exempt_recipient":false,"is_regex":false,"is_trusted_sender":true,"last_modified":"2014-01-01T05:20:00.12345Z","pattern":"test@example.com","pattern_type":"EMAIL","verify_sender":true}],"puts":[{"created_at":"2014-01-01T05:20:00.12345Z","id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415","is_acceptable_sender":false,"is_exempt_recipient":false,"is_regex":false,"is_trusted_sender":true,"last_modified":"2014-01-01T05:20:00.12345Z","pattern":"test@example.com","pattern_type":"EMAIL","verify_sender":true}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailSecurity.settings.allowPolicies.batch({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  deletes: [{ id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415' }],
  patches: [{}],
  posts: [
    {
      is_acceptable_sender: false,
      is_exempt_recipient: false,
      is_regex: false,
      is_trusted_sender: true,
      pattern: 'test@example.com',
      pattern_type: 'EMAIL',
      verify_sender: true,
    },
  ],
  puts: [{}],
});

console.log(response.deletes);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.email_security.settings.allow_policies.batch(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    deletes=[{
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }],
    patches=[{}],
    posts=[{
        "is_acceptable_sender": False,
        "is_exempt_recipient": False,
        "is_regex": False,
        "is_trusted_sender": True,
        "pattern": "test@example.com",
        "pattern_type": "EMAIL",
        "verify_sender": True,
    }],
    puts=[{}],
)
print(response.deletes)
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
  response, err := client.EmailSecurity.Settings.AllowPolicies.Batch(context.TODO(), email_security.SettingAllowPolicyBatchParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Deletes: cloudflare.F([]email_security.SettingAllowPolicyBatchParamsDelete{email_security.SettingAllowPolicyBatchParamsDelete{
      ID: cloudflare.F("f174e90a-fafe-4643-bbbc-4a0ed4fc8415"),
    }}),
    Patches: cloudflare.F([]email_security.SettingAllowPolicyBatchParamsPatch{email_security.SettingAllowPolicyBatchParamsPatch{

    }}),
    Posts: cloudflare.F([]email_security.SettingAllowPolicyBatchParamsPost{email_security.SettingAllowPolicyBatchParamsPost{
      IsAcceptableSender: cloudflare.F(false),
      IsExemptRecipient: cloudflare.F(false),
      IsRegex: cloudflare.F(false),
      IsTrustedSender: cloudflare.F(true),
      Pattern: cloudflare.F("test@example.com"),
      PatternType: cloudflare.F(email_security.SettingAllowPolicyBatchParamsPostsPatternTypeEmail),
      VerifySender: cloudflare.F(true),
    }}),
    Puts: cloudflare.F([]email_security.SettingAllowPolicyBatchParamsPut{email_security.SettingAllowPolicyBatchParamsPut{

    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Deletes)
}

```

## Responses

### 200

Batch operation results.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "deletes": [
      {
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
      }
    ],
    "patches": [
      {
        "comments": "Trust all messages send from test@example.com",
        "created_at": "2014-01-01T05:20:00.12345Z",
        "expires_at": "2027-01-01T00:00:00Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "is_acceptable_sender": false,
        "is_exempt_recipient": false,
        "is_recipient": false,
        "is_regex": false,
        "is_sender": true,
        "is_spoof": false,
        "is_trusted_sender": true,
        "last_modified": "2014-01-01T05:20:00.12345Z",
        "modified_at": "2014-01-01T05:20:00.12345Z",
        "pattern": "test@example.com",
        "pattern_type": "EMAIL",
        "verify_sender": true
      }
    ],
    "posts": [
      {
        "comments": "Trust all messages send from test@example.com",
        "created_at": "2014-01-01T05:20:00.12345Z",
        "expires_at": "2027-01-01T00:00:00Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "is_acceptable_sender": false,
        "is_exempt_recipient": false,
        "is_recipient": false,
        "is_regex": false,
        "is_sender": true,
        "is_spoof": false,
        "is_trusted_sender": true,
        "last_modified": "2014-01-01T05:20:00.12345Z",
        "modified_at": "2014-01-01T05:20:00.12345Z",
        "pattern": "test@example.com",
        "pattern_type": "EMAIL",
        "verify_sender": true
      }
    ],
    "puts": [
      {
        "comments": "Trust all messages send from test@example.com",
        "created_at": "2014-01-01T05:20:00.12345Z",
        "expires_at": "2027-01-01T00:00:00Z",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "is_acceptable_sender": false,
        "is_exempt_recipient": false,
        "is_recipient": false,
        "is_regex": false,
        "is_sender": true,
        "is_spoof": false,
        "is_trusted_sender": true,
        "last_modified": "2014-01-01T05:20:00.12345Z",
        "modified_at": "2014-01-01T05:20:00.12345Z",
        "pattern": "test@example.com",
        "pattern_type": "EMAIL",
        "verify_sender": true
      }
    ]
  }
}
```

- `errors` (`email_security_batch_allow_policies.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_batch_allow_policies.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_batch_allow_policies.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_batch_allow_policies.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_batch_allow_policies.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_batch_allow_policies.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_batch_allow_policies.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_batch_allow_policies.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_batch_allow_policies.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_batch_allow_policies.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_batch_allow_policies.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_batch_allow_policies.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_batch_allow_policies.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_batch_allow_policies.response.200.result`; object, optional)
  - `deletes` (`email_security_batch_allow_policies.response.200.result.deletes`; array of object, optional)
    - `id` (`email_security_batch_allow_policies.response.200.result.deletes.id`; string, required) — Allow policy identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `patches` (`email_security_batch_allow_policies.response.200.result.patches`; array of object, optional)
    - `created_at` (`email_security_batch_allow_policies.response.200.result.patches.created_at`; string, required)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `id` (`email_security_batch_allow_policies.response.200.result.patches.id`; string, required) — Allow policy identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `last_modified` (`email_security_batch_allow_policies.response.200.result.patches.last_modified`; string, required, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `comments` (`email_security_batch_allow_policies.response.200.result.patches.comments`; string, optional, nullable)
      - maxLength: `1024` · example: `"Trust all messages send from test@example.com"`
    - `expires_at` (`email_security_batch_allow_policies.response.200.result.patches.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
      - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
    - `is_acceptable_sender` (`email_security_batch_allow_policies.response.200.result.patches.is_acceptable_sender`; boolean, optional) — Exempts messages from this sender from Spam, Spoof and Bulk dispositions only; Malicious and Suspicious dispositions still apply.
      - example: `false`
    - `is_exempt_recipient` (`email_security_batch_allow_policies.response.200.result.patches.is_exempt_recipient`; boolean, optional) — Bypasses all detections for messages to this recipient.
      - example: `false`
    - `is_recipient` (`email_security_batch_allow_policies.response.200.result.patches.is_recipient`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_exempt_recipient` instead. End of life: July 1, 2026.
      - example: `false`
    - `is_regex` (`email_security_batch_allow_policies.response.200.result.patches.is_regex`; boolean, optional)
      - example: `false`
    - `is_sender` (`email_security_batch_allow_policies.response.200.result.patches.is_sender`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_trusted_sender` instead. End of life: July 1, 2026.
      - example: `true`
    - `is_spoof` (`email_security_batch_allow_policies.response.200.result.patches.is_spoof`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_acceptable_sender` instead. End of life: July 1, 2026.
      - example: `false`
    - `is_trusted_sender` (`email_security_batch_allow_policies.response.200.result.patches.is_trusted_sender`; boolean, optional) — Bypasses all detections and link following for messages from this sender.
      - example: `true`
    - `modified_at` (`email_security_batch_allow_policies.response.200.result.patches.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `pattern` (`email_security_batch_allow_policies.response.200.result.patches.pattern`; string, optional) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. The API also rejects a pattern that equals a domain onboarded to the account, ignoring case.
      - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
    - `pattern_type` (`email_security_batch_allow_policies.response.200.result.patches.pattern_type`; string, optional) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
      - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`
    - `verify_sender` (`email_security_batch_allow_policies.response.200.result.patches.verify_sender`; boolean, optional) — Enforce DMARC, SPF or DKIM authentication. When on, Email Security only honors policies that pass authentication.
      - example: `true`
  - `posts` (`email_security_batch_allow_policies.response.200.result.posts`; array of object, optional)
    - `created_at` (`email_security_batch_allow_policies.response.200.result.posts.created_at`; string, required)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `id` (`email_security_batch_allow_policies.response.200.result.posts.id`; string, required) — Allow policy identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `last_modified` (`email_security_batch_allow_policies.response.200.result.posts.last_modified`; string, required, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `comments` (`email_security_batch_allow_policies.response.200.result.posts.comments`; string, optional, nullable)
      - maxLength: `1024` · example: `"Trust all messages send from test@example.com"`
    - `expires_at` (`email_security_batch_allow_policies.response.200.result.posts.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
      - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
    - `is_acceptable_sender` (`email_security_batch_allow_policies.response.200.result.posts.is_acceptable_sender`; boolean, optional) — Exempts messages from this sender from Spam, Spoof and Bulk dispositions only; Malicious and Suspicious dispositions still apply.
      - example: `false`
    - `is_exempt_recipient` (`email_security_batch_allow_policies.response.200.result.posts.is_exempt_recipient`; boolean, optional) — Bypasses all detections for messages to this recipient.
      - example: `false`
    - `is_recipient` (`email_security_batch_allow_policies.response.200.result.posts.is_recipient`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_exempt_recipient` instead. End of life: July 1, 2026.
      - example: `false`
    - `is_regex` (`email_security_batch_allow_policies.response.200.result.posts.is_regex`; boolean, optional)
      - example: `false`
    - `is_sender` (`email_security_batch_allow_policies.response.200.result.posts.is_sender`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_trusted_sender` instead. End of life: July 1, 2026.
      - example: `true`
    - `is_spoof` (`email_security_batch_allow_policies.response.200.result.posts.is_spoof`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_acceptable_sender` instead. End of life: July 1, 2026.
      - example: `false`
    - `is_trusted_sender` (`email_security_batch_allow_policies.response.200.result.posts.is_trusted_sender`; boolean, optional) — Bypasses all detections and link following for messages from this sender.
      - example: `true`
    - `modified_at` (`email_security_batch_allow_policies.response.200.result.posts.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `pattern` (`email_security_batch_allow_policies.response.200.result.posts.pattern`; string, optional) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. The API also rejects a pattern that equals a domain onboarded to the account, ignoring case.
      - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
    - `pattern_type` (`email_security_batch_allow_policies.response.200.result.posts.pattern_type`; string, optional) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
      - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`
    - `verify_sender` (`email_security_batch_allow_policies.response.200.result.posts.verify_sender`; boolean, optional) — Enforce DMARC, SPF or DKIM authentication. When on, Email Security only honors policies that pass authentication.
      - example: `true`
  - `puts` (`email_security_batch_allow_policies.response.200.result.puts`; array of object, optional)
    - `created_at` (`email_security_batch_allow_policies.response.200.result.puts.created_at`; string, required)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `id` (`email_security_batch_allow_policies.response.200.result.puts.id`; string, required) — Allow policy identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `last_modified` (`email_security_batch_allow_policies.response.200.result.puts.last_modified`; string, required, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `comments` (`email_security_batch_allow_policies.response.200.result.puts.comments`; string, optional, nullable)
      - maxLength: `1024` · example: `"Trust all messages send from test@example.com"`
    - `expires_at` (`email_security_batch_allow_policies.response.200.result.puts.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
      - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
    - `is_acceptable_sender` (`email_security_batch_allow_policies.response.200.result.puts.is_acceptable_sender`; boolean, optional) — Exempts messages from this sender from Spam, Spoof and Bulk dispositions only; Malicious and Suspicious dispositions still apply.
      - example: `false`
    - `is_exempt_recipient` (`email_security_batch_allow_policies.response.200.result.puts.is_exempt_recipient`; boolean, optional) — Bypasses all detections for messages to this recipient.
      - example: `false`
    - `is_recipient` (`email_security_batch_allow_policies.response.200.result.puts.is_recipient`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_exempt_recipient` instead. End of life: July 1, 2026.
      - example: `false`
    - `is_regex` (`email_security_batch_allow_policies.response.200.result.puts.is_regex`; boolean, optional)
      - example: `false`
    - `is_sender` (`email_security_batch_allow_policies.response.200.result.puts.is_sender`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_trusted_sender` instead. End of life: July 1, 2026.
      - example: `true`
    - `is_spoof` (`email_security_batch_allow_policies.response.200.result.puts.is_spoof`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_acceptable_sender` instead. End of life: July 1, 2026.
      - example: `false`
    - `is_trusted_sender` (`email_security_batch_allow_policies.response.200.result.puts.is_trusted_sender`; boolean, optional) — Bypasses all detections and link following for messages from this sender.
      - example: `true`
    - `modified_at` (`email_security_batch_allow_policies.response.200.result.puts.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `pattern` (`email_security_batch_allow_policies.response.200.result.puts.pattern`; string, optional) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. The API also rejects a pattern that equals a domain onboarded to the account, ignoring case.
      - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
    - `pattern_type` (`email_security_batch_allow_policies.response.200.result.puts.pattern_type`; string, optional) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
      - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`
    - `verify_sender` (`email_security_batch_allow_policies.response.200.result.puts.verify_sender`; boolean, optional) — Enforce DMARC, SPF or DKIM authentication. When on, Email Security only honors policies that pass authentication.
      - example: `true`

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

- `errors` (`email_security_batch_allow_policies.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_batch_allow_policies.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_batch_allow_policies.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_batch_allow_policies.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/allow-policies/methods/bulk-apply/index.md
