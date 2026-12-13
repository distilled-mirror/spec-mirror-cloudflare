---
title: "Update a blocked email sender"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a blocked email sender

Path: API Reference › Email Security › Block Senders

`PATCH /accounts/{account_id}/email-security/settings/block_senders/{pattern_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/block_senders/{pattern_id}`

Updates an existing blocked sender pattern. Only provided fields will be modified. The pattern will continue blocking emails until deleted.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_update_blocked_sender.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `pattern_id` (`email_security_update_blocked_sender.path.pattern_id`; string, required) — Blocked sender pattern identifier.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `comments` (`email_security_update_blocked_sender.comments`; string, optional, nullable)
  - maxLength: `1024` · example: `"Block sender with email test@example.com"`
- `expires_at` (`email_security_update_blocked_sender.expires_at`; string, optional, nullable) — Timestamp at which the pattern expires. After this time, Email Security ignores the pattern. The value must lie in the future. Send `null` to clear the expiration.
  - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
- `is_regex` (`email_security_update_blocked_sender.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal value.
  - example: `false`
- `pattern` (`email_security_update_blocked_sender.pattern`; string, optional) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents.
  - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
- `pattern_type` (`email_security_update_blocked_sender.pattern_type`; string, optional) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
  - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`

## Example request

```json
{
  "comments": "Block sender with email test@example.com",
  "expires_at": "2027-01-01T00:00:00Z",
  "is_regex": false,
  "pattern": "test@example.com",
  "pattern_type": "EMAIL"
}
```

## Code samples

### cf CLI

```cf
cf email-security block-senders edit <pattern-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/block_senders/$PATTERN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"comments":"Block sender with email test@example.com","created_at":"2014-01-01T05:20:00.12345Z","expires_at":"2027-01-01T00:00:00Z","id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415","is_regex":false,"last_modified":"2014-01-01T05:20:00.12345Z","modified_at":"2014-01-01T05:20:00.12345Z","pattern":"test@example.com","pattern_type":"EMAIL"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailSecurity.settings.blockSenders.edit(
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
response = client.email_security.settings.block_senders.edit(
    pattern_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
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
  response, err := client.EmailSecurity.Settings.BlockSenders.Edit(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    email_security.SettingBlockSenderEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

### Terraform

```terraform
resource "cloudflare_email_security_block_sender" "example_email_security_block_sender" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  is_regex = false
  pattern = "test@example.com"
  pattern_type = "EMAIL"
  comments = "Block sender with email test@example.com"
  expires_at = "2027-01-01T00:00:00Z"
}

# Import an existing cloudflare_email_security_block_sender:
# terraform import cloudflare_email_security_block_sender.example '<account_id>/<pattern_id>'
```

## Responses

### 200

Updated blocked sender.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "comments": "Block sender with email test@example.com",
    "created_at": "2014-01-01T05:20:00.12345Z",
    "expires_at": "2027-01-01T00:00:00Z",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "is_regex": false,
    "last_modified": "2014-01-01T05:20:00.12345Z",
    "modified_at": "2014-01-01T05:20:00.12345Z",
    "pattern": "test@example.com",
    "pattern_type": "EMAIL"
  }
}
```

- `errors` (`email_security_update_blocked_sender.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_update_blocked_sender.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_update_blocked_sender.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_update_blocked_sender.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_update_blocked_sender.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_update_blocked_sender.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_update_blocked_sender.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_update_blocked_sender.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_update_blocked_sender.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_update_blocked_sender.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_update_blocked_sender.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_update_blocked_sender.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_update_blocked_sender.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_update_blocked_sender.response.200.result`; object, optional) — A blocked sender pattern.
  - `comments` (`email_security_update_blocked_sender.response.200.result.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Block sender with email test@example.com"`
  - `created_at` (`email_security_update_blocked_sender.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `expires_at` (`email_security_update_blocked_sender.response.200.result.expires_at`; string, optional, nullable) — Timestamp at which the pattern expires. After this time, Email Security ignores the pattern. The value must lie in the future. Send `null` to clear the expiration.
    - format: `date-time` · example: `"2027-01-01T00:00:00Z"`
  - `id` (`email_security_update_blocked_sender.response.200.result.id`; string, optional) — Blocked sender pattern identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `is_regex` (`email_security_update_blocked_sender.response.200.result.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal value.
    - example: `false`
  - `last_modified` (`email_security_update_blocked_sender.response.200.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_at` (`email_security_update_blocked_sender.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `pattern` (`email_security_update_blocked_sender.response.200.result.pattern`; string, optional) — The pattern value to match. The format depends on `pattern_type`: a valid email address for EMAIL (e.g. `user@example.com`), a valid domain name for DOMAIN (e.g. `example.com`), or a plain IPv4 or IPv6 address or CIDR block for IP (e.g. `1.2.3.4`, `1.2.3.0/24`, `2606:4700:4700::1111`, or `2606:4700:4700::/48`); the API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents.
    - maxLength: `1024` · minLength: `1` · example: `"test@example.com"`
  - `pattern_type` (`email_security_update_blocked_sender.response.200.result.pattern_type`; string, optional) — Type of pattern matching. - EMAIL: matches a full email address (e.g. `user@example.com`) - DOMAIN: matches a domain name (e.g. `example.com`) - IP: matches a plain IPv4 or IPv6 address (e.g. `1.2.3.4` or `2606:4700:4700::1111`) or CIDR block (e.g. `1.2.3.0/24` or `2606:4700:4700::/48`). The API rejects private or unique-local, loopback, link-local, unspecified, and IPv4 broadcast addresses, including their IPv4-mapped IPv6 equivalents. - UNKNOWN: deprecated; you cannot use this when creating or updating policies, but it may appear on existing entries.
    - one of `"EMAIL"`, `"DOMAIN"`, `"IP"`, `"UNKNOWN"` · example: `"EMAIL"`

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

- `errors` (`email_security_update_blocked_sender.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_update_blocked_sender.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_update_blocked_sender.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_update_blocked_sender.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/block-senders/methods/edit/index.md
