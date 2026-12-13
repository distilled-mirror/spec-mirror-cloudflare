---
title: "Update a trusted email domain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a trusted email domain

Path: API Reference › Email Security › Trusted Domains

`PATCH /accounts/{account_id}/email-security/settings/trusted_domains/{trusted_domain_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/trusted_domains/{trusted_domain_id}`

Updates an existing trusted domain pattern. Only provided fields will be modified. Changes take effect for new emails matching the pattern.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_update_trusted_domain.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `trusted_domain_id` (`email_security_update_trusted_domain.path.trusted_domain_id`; string, required) — Trusted domain identifier.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `comments` (`email_security_update_trusted_domain.comments`; string, optional, nullable)
  - maxLength: `1024` · example: `"Trusted partner domain"`
- `is_recent` (`email_security_update_trusted_domain.is_recent`; boolean, optional) — Select to prevent recently registered domains from triggering a Suspicious or Malicious disposition.
  - example: `true`
- `is_regex` (`email_security_update_trusted_domain.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal domain.
  - example: `false`
- `is_similarity` (`email_security_update_trusted_domain.is_similarity`; boolean, optional) — Select for partner or other approved domains that have similar spelling to your connected domains. Prevents listed domains from triggering a Spoof disposition.
  - example: `false`
- `pattern` (`email_security_update_trusted_domain.pattern`; string, optional) — The domain pattern to trust, e.g. `example.com`.
  - maxLength: `1024` · minLength: `1` · example: `"example.com"`

## Example request

```json
{
  "comments": "Trusted partner domain",
  "is_recent": true,
  "is_regex": false,
  "is_similarity": false,
  "pattern": "example.com"
}
```

## Code samples

### cf CLI

```cf
cf email-security trusted-domains edit <trusted-domain-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/trusted_domains/$TRUSTED_DOMAIN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"comments":"Trusted partner domain","created_at":"2014-01-01T05:20:00.12345Z","id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415","is_recent":true,"is_regex":false,"is_similarity":false,"last_modified":"2014-01-01T05:20:00.12345Z","modified_at":"2014-01-01T05:20:00.12345Z","pattern":"example.com"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailSecurity.settings.trustedDomains.edit(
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
response = client.email_security.settings.trusted_domains.edit(
    trusted_domain_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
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
  response, err := client.EmailSecurity.Settings.TrustedDomains.Edit(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    email_security.SettingTrustedDomainEditParams{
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
resource "cloudflare_email_security_trusted_domains" "example_email_security_trusted_domains" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  is_recent = true
  is_regex = false
  is_similarity = false
  pattern = "example.com"
  comments = "Trusted partner domain"
}

# Import an existing cloudflare_email_security_trusted_domains:
# terraform import cloudflare_email_security_trusted_domains.example '<account_id>/<trusted_domain_id>'
```

## Responses

### 200

Updated trusted domain.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "comments": "Trusted partner domain",
    "created_at": "2014-01-01T05:20:00.12345Z",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "is_recent": true,
    "is_regex": false,
    "is_similarity": false,
    "last_modified": "2014-01-01T05:20:00.12345Z",
    "modified_at": "2014-01-01T05:20:00.12345Z",
    "pattern": "example.com"
  }
}
```

- `errors` (`email_security_update_trusted_domain.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_update_trusted_domain.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_update_trusted_domain.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_update_trusted_domain.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_update_trusted_domain.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_update_trusted_domain.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_update_trusted_domain.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_update_trusted_domain.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_update_trusted_domain.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_update_trusted_domain.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_update_trusted_domain.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_update_trusted_domain.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_update_trusted_domain.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_update_trusted_domain.response.200.result`; object, optional) — A trusted email domain.
  - `comments` (`email_security_update_trusted_domain.response.200.result.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Trusted partner domain"`
  - `created_at` (`email_security_update_trusted_domain.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`email_security_update_trusted_domain.response.200.result.id`; string, optional) — Trusted domain identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `is_recent` (`email_security_update_trusted_domain.response.200.result.is_recent`; boolean, optional) — Select to prevent recently registered domains from triggering a Suspicious or Malicious disposition.
    - example: `true`
  - `is_regex` (`email_security_update_trusted_domain.response.200.result.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal domain.
    - example: `false`
  - `is_similarity` (`email_security_update_trusted_domain.response.200.result.is_similarity`; boolean, optional) — Select for partner or other approved domains that have similar spelling to your connected domains. Prevents listed domains from triggering a Spoof disposition.
    - example: `false`
  - `last_modified` (`email_security_update_trusted_domain.response.200.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_at` (`email_security_update_trusted_domain.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `pattern` (`email_security_update_trusted_domain.response.200.result.pattern`; string, optional) — The domain pattern to trust, e.g. `example.com`.
    - maxLength: `1024` · minLength: `1` · example: `"example.com"`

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

- `errors` (`email_security_update_trusted_domain.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_update_trusted_domain.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_update_trusted_domain.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_update_trusted_domain.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/trusted-domains/methods/edit/index.md
