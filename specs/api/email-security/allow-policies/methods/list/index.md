---
title: "List email allow policies"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List email allow policies

Path: API Reference › Email Security › Allow Policies

`GET /accounts/{account_id}/email-security/settings/allow_policies`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/allow_policies`

Returns a paginated list of email allow policies. These policies exempt matching emails from security detection, allowing them to bypass disposition actions. Supports filtering by pattern type and policy attributes.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_list_allow_policies.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`email_security_list_allow_policies.query.page`; integer, optional) — Current page within paginated list of results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`email_security_list_allow_policies.query.per_page`; integer, optional) — The number of results per page. Maximum value is 1000.
  - maximum: `1000` · minimum: `1` · default: `20` · example: `20`
- `search` (`email_security_list_allow_policies.query.search`; string, optional) — Search term for filtering records. Behavior may change.
- `order` (`email_security_list_allow_policies.query.order`; string, optional) — Field to sort by.
  - one of `"pattern"`, `"created_at"`
- `direction` (`email_security_list_allow_policies.query.direction`; string, optional) — The sorting direction.
  - one of `"asc"`, `"desc"`
- `is_exempt_recipient` (`email_security_list_allow_policies.query.is_exempt_recipient`; boolean, optional) — Filter to show only policies where messages to the recipient bypass all detections.
- `is_trusted_sender` (`email_security_list_allow_policies.query.is_trusted_sender`; boolean, optional) — Filter to show only policies where messages from the sender bypass all detections and link following.
- `is_acceptable_sender` (`email_security_list_allow_policies.query.is_acceptable_sender`; boolean, optional) — Filter to show only policies where messages from the sender are exempted from Spam, Spoof, and Bulk dispositions (not Malicious or Suspicious).
- `verify_sender` (`email_security_list_allow_policies.query.verify_sender`; boolean, optional) — Filter to show only policies that enforce DMARC, SPF, or DKIM authentication.
- `pattern_type` (`email_security_list_allow_policies.query.pattern_type`; string, optional) — Filter by pattern type.
  - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"`
- `pattern` (`email_security_list_allow_policies.query.pattern`; string, optional) — Filter by exact pattern value.
- `expired` (`email_security_list_allow_policies.query.expired`; boolean, optional) — Filter to return only expired policies (`true`) or only policies that still apply (`false`). Omit to return both.

## Code samples

### cf CLI

```cf
cf email-security allow-policies list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/allow_policies \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const allowPolicyListResponse of client.emailSecurity.settings.allowPolicies.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(allowPolicyListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_security.settings.allow_policies.list(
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
  "github.com/cloudflare/cloudflare-go/email_security"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.EmailSecurity.Settings.AllowPolicies.List(context.TODO(), email_security.SettingAllowPolicyListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_email_security_allow_policy" "example_email_security_allow_policy" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  policy_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
}

data "cloudflare_email_security_allow_policies" "example_email_security_allow_policies" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  direction = "asc"
  expired = true
  is_acceptable_sender = true
  is_exempt_recipient = true
  is_trusted_sender = true
  order = "pattern"
  pattern = "pattern"
  pattern_type = "EMAIL"
  search = "search"
  verify_sender = true
}
```

## Responses

### 200

List of allow policies.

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
    "total_count": 2000
  },
  "result": [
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
```

- `errors` (`email_security_list_allow_policies.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_list_allow_policies.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_list_allow_policies.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_list_allow_policies.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_list_allow_policies.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_list_allow_policies.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_list_allow_policies.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_list_allow_policies.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_list_allow_policies.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_list_allow_policies.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_list_allow_policies.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_list_allow_policies.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_list_allow_policies.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`email_security_list_allow_policies.response.200.result_info`; object, optional)
  - `count` (`email_security_list_allow_policies.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`email_security_list_allow_policies.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`email_security_list_allow_policies.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`email_security_list_allow_policies.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
- `result` (`email_security_list_allow_policies.response.200.result`; array of object, optional)
  - `created_at` (`email_security_list_allow_policies.response.200.result.created_at`; string, required)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`email_security_list_allow_policies.response.200.result.id`; string, required) — Allow policy identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `last_modified` (`email_security_list_allow_policies.response.200.result.last_modified`; string, required, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `comments` (`email_security_list_allow_policies.response.200.result.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Trust all messages send from test@example.com"`
  - `expires_at` (`email_security_list_allow_policies.response.200.result.expires_at`; string, optional, nullable) — Timestamp at which the policy expires. After this time, Email Security ignores the policy. The value must lie in the future. Send `null` to clear the expiration.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `is_acceptable_sender` (`email_security_list_allow_policies.response.200.result.is_acceptable_sender`; boolean, optional) — Exempts messages from this sender from Spam, Spoof and Bulk dispositions only; Malicious and Suspicious dispositions still apply.
    - example: `false`
  - `is_exempt_recipient` (`email_security_list_allow_policies.response.200.result.is_exempt_recipient`; boolean, optional) — Bypasses all detections for messages to this recipient.
    - example: `false`
  - `is_recipient` (`email_security_list_allow_policies.response.200.result.is_recipient`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_exempt_recipient` instead. End of life: July 1, 2026.
    - example: `false`
  - `is_regex` (`email_security_list_allow_policies.response.200.result.is_regex`; boolean, optional)
    - example: `false`
  - `is_sender` (`email_security_list_allow_policies.response.200.result.is_sender`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_trusted_sender` instead. End of life: July 1, 2026.
    - example: `true`
  - `is_spoof` (`email_security_list_allow_policies.response.200.result.is_spoof`; boolean, optional, deprecated) — Deprecated as of July 1, 2025. Use `is_acceptable_sender` instead. End of life: July 1, 2026.
    - example: `false`
  - `is_trusted_sender` (`email_security_list_allow_policies.response.200.result.is_trusted_sender`; boolean, optional) — Bypasses all detections and link following for messages from this sender.
    - example: `true`
  - `modified_at` (`email_security_list_allow_policies.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `pattern` (`email_security_list_allow_policies.response.200.result.pattern`; string, optional) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. The API also rejects a pattern that equals a domain onboarded to the account, ignoring case.
    - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
  - `pattern_type` (`email_security_list_allow_policies.response.200.result.pattern_type`; string, optional) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
    - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`
  - `verify_sender` (`email_security_list_allow_policies.response.200.result.verify_sender`; boolean, optional) — Enforce DMARC, SPF or DKIM authentication. When on, Email Security only honors policies that pass authentication.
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

- `errors` (`email_security_list_allow_policies.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_list_allow_policies.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_list_allow_policies.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_list_allow_policies.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/allow-policies/methods/list/index.md
