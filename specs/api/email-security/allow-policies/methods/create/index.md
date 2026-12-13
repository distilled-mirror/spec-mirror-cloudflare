---
title: "Create email allow policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create email allow policy

Path: API Reference › Email Security › Allow Policies

`POST /accounts/{account_id}/email-security/settings/allow_policies`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/allow_policies`

Creates a new allow policy that exempts matching emails from security detections. Use with caution as this bypasses email security scanning. Policies can match on sender patterns and apply to specific detections or all detections.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_create_allow_policy.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `is_acceptable_sender` (`email_security_create_allow_policy.is_acceptable_sender`; boolean, required) — Exempts messages from this sender from Spam, Spoof and Bulk dispositions only; Malicious and Suspicious dispositions still apply.
  - example: `false`
- `is_exempt_recipient` (`email_security_create_allow_policy.is_exempt_recipient`; boolean, required) — Bypasses all detections for messages to this recipient.
  - example: `false`
- `is_regex` (`email_security_create_allow_policy.is_regex`; boolean, required)
  - example: `false`
- `is_trusted_sender` (`email_security_create_allow_policy.is_trusted_sender`; boolean, required) — Bypasses all detections and link following for messages from this sender.
  - example: `true`
- `pattern` (`email_security_create_allow_policy.pattern`; string, required) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. The API also rejects a pattern that equals a domain onboarded to the account, ignoring case.
  - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
- `pattern_type` (`email_security_create_allow_policy.pattern_type`; string, required) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
  - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`
- `verify_sender` (`email_security_create_allow_policy.verify_sender`; boolean, required) — Enforce DMARC, SPF or DKIM authentication. When on, Email Security only honors policies that pass authentication.
  - example: `true`
- `comments` (`email_security_create_allow_policy.comments`; string, optional, nullable)
  - maxLength: `1024` · example: `"Trust all messages send from test@example.com"`
- `expires_at` (`email_security_create_allow_policy.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
  - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
- `is_recipient` (`email_security_create_allow_policy.is_recipient`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_exempt_recipient` instead. End of life: July 1, 2026.
  - example: `false`
- `is_sender` (`email_security_create_allow_policy.is_sender`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_trusted_sender` instead. End of life: July 1, 2026.
  - example: `true`
- `is_spoof` (`email_security_create_allow_policy.is_spoof`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_acceptable_sender` instead. End of life: July 1, 2026.
  - example: `false`

## Example request

```json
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
```

## Code samples

### cf CLI

```cf
cf email-security allow-policies create \
    --is-acceptable-sender \
    --is-exempt-recipient \
    --is-regex \
    --is-trusted-sender \
    --pattern <pattern> \
    --pattern-type <pattern-type> \
    --verify-sender
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/allow_policies \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"created_at":"2014-01-01T05:20:00.12345Z","id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415","is_acceptable_sender":false,"is_exempt_recipient":false,"is_regex":false,"is_trusted_sender":true,"last_modified":"2014-01-01T05:20:00.12345Z","pattern":"test@example.com","pattern_type":"EMAIL","verify_sender":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const allowPolicy = await client.emailSecurity.settings.allowPolicies.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  is_acceptable_sender: false,
  is_exempt_recipient: false,
  is_regex: false,
  is_trusted_sender: true,
  pattern: 'test@example.com',
  pattern_type: 'EMAIL',
  verify_sender: true,
});

console.log(allowPolicy.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
allow_policy = client.email_security.settings.allow_policies.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    is_acceptable_sender=False,
    is_exempt_recipient=False,
    is_regex=False,
    is_trusted_sender=True,
    pattern="test@example.com",
    pattern_type="EMAIL",
    verify_sender=True,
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
  allowPolicy, err := client.EmailSecurity.Settings.AllowPolicies.New(context.TODO(), email_security.SettingAllowPolicyNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    IsAcceptableSender: cloudflare.F(false),
    IsExemptRecipient: cloudflare.F(false),
    IsRegex: cloudflare.F(false),
    IsTrustedSender: cloudflare.F(true),
    Pattern: cloudflare.F("test@example.com"),
    PatternType: cloudflare.F(email_security.SettingAllowPolicyNewParamsPatternTypeEmail),
    VerifySender: cloudflare.F(true),
  })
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

### 201

Created allow policy.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
}
```

- `errors` (`email_security_create_allow_policy.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_create_allow_policy.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_create_allow_policy.response.201.errors.message`; string, required)
  - `documentation_url` (`email_security_create_allow_policy.response.201.errors.documentation_url`; string, optional)
  - `source` (`email_security_create_allow_policy.response.201.errors.source`; object, optional)
    - `pointer` (`email_security_create_allow_policy.response.201.errors.source.pointer`; string, optional)
- `messages` (`email_security_create_allow_policy.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_create_allow_policy.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_create_allow_policy.response.201.messages.message`; string, required)
  - `documentation_url` (`email_security_create_allow_policy.response.201.messages.documentation_url`; string, optional)
  - `source` (`email_security_create_allow_policy.response.201.messages.source`; object, optional)
    - `pointer` (`email_security_create_allow_policy.response.201.messages.source.pointer`; string, optional)
- `success` (`email_security_create_allow_policy.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_create_allow_policy.response.201.result`; object, optional) — An email allow policy.
  - `created_at` (`email_security_create_allow_policy.response.201.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`email_security_create_allow_policy.response.201.result.id`; string, required) — Allow policy identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `last_modified` (`email_security_create_allow_policy.response.201.result.last_modified`; string, required, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `comments` (`email_security_create_allow_policy.response.201.result.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Trust all messages send from test@example.com"`
  - `expires_at` (`email_security_create_allow_policy.response.201.result.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `is_acceptable_sender` (`email_security_create_allow_policy.response.201.result.is_acceptable_sender`; boolean, optional) — Exempts messages from this sender from Spam, Spoof and Bulk dispositions only; Malicious and Suspicious dispositions still apply.
    - example: `false`
  - `is_exempt_recipient` (`email_security_create_allow_policy.response.201.result.is_exempt_recipient`; boolean, optional) — Bypasses all detections for messages to this recipient.
    - example: `false`
  - `is_recipient` (`email_security_create_allow_policy.response.201.result.is_recipient`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_exempt_recipient` instead. End of life: July 1, 2026.
    - example: `false`
  - `is_regex` (`email_security_create_allow_policy.response.201.result.is_regex`; boolean, optional)
    - example: `false`
  - `is_sender` (`email_security_create_allow_policy.response.201.result.is_sender`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_trusted_sender` instead. End of life: July 1, 2026.
    - example: `true`
  - `is_spoof` (`email_security_create_allow_policy.response.201.result.is_spoof`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_acceptable_sender` instead. End of life: July 1, 2026.
    - example: `false`
  - `is_trusted_sender` (`email_security_create_allow_policy.response.201.result.is_trusted_sender`; boolean, optional) — Bypasses all detections and link following for messages from this sender.
    - example: `true`
  - `modified_at` (`email_security_create_allow_policy.response.201.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `pattern` (`email_security_create_allow_policy.response.201.result.pattern`; string, optional) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. The API also rejects a pattern that equals a domain onboarded to the account, ignoring case.
    - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
  - `pattern_type` (`email_security_create_allow_policy.response.201.result.pattern_type`; string, optional) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
    - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`
  - `verify_sender` (`email_security_create_allow_policy.response.201.result.verify_sender`; boolean, optional) — Enforce DMARC, SPF or DKIM authentication. When on, Email Security only honors policies that pass authentication.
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

- `errors` (`email_security_create_allow_policy.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_create_allow_policy.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_create_allow_policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_create_allow_policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/allow-policies/methods/create/index.md
