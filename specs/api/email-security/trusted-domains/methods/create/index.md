---
title: "Create trusted email domain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create trusted email domain

Path: API Reference › Email Security › Trusted Domains

`POST /accounts/{account_id}/email-security/settings/trusted_domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/trusted_domains`

Creates a new trusted domain pattern. Use for partner domains or approved senders that should bypass recent domain registration and similarity checks. Configure whether it prevents recent domain or spoof dispositions.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_create_trusted_domain.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `is_recent` (`email_security_create_trusted_domain.is_recent`; boolean, required) — Select to prevent recently registered domains from triggering a Suspicious or Malicious disposition.
  - example: `true`
- `is_regex` (`email_security_create_trusted_domain.is_regex`; boolean, required) — Whether `pattern` is a regular expression instead of a literal domain.
  - example: `false`
- `is_similarity` (`email_security_create_trusted_domain.is_similarity`; boolean, required) — Select for partner or other approved domains that have similar spelling to your connected domains. Prevents listed domains from triggering a Spoof disposition.
  - example: `false`
- `pattern` (`email_security_create_trusted_domain.pattern`; string, required) — The domain pattern to trust, e.g. `example.com`.
  - maxLength: `1024` · minLength: `1` · example: `"example.com"`
- `comments` (`email_security_create_trusted_domain.comments`; string, optional, nullable)
  - maxLength: `1024` · example: `"Trusted partner domain"`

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
cf email-security trusted-domains create \
    --is-recent \
    --is-regex \
    --is-similarity \
    --pattern <pattern>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/trusted_domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"is_recent":true,"is_regex":false,"is_similarity":false,"pattern":"example.com"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const trustedDomain = await client.emailSecurity.settings.trustedDomains.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  is_recent: true,
  is_regex: false,
  is_similarity: false,
  pattern: 'example.com',
});

console.log(trustedDomain.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
trusted_domain = client.email_security.settings.trusted_domains.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    is_recent=True,
    is_regex=False,
    is_similarity=False,
    pattern="example.com",
)
print(trusted_domain.id)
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
  trustedDomain, err := client.EmailSecurity.Settings.TrustedDomains.New(context.TODO(), email_security.SettingTrustedDomainNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    IsRecent: cloudflare.F(true),
    IsRegex: cloudflare.F(false),
    IsSimilarity: cloudflare.F(false),
    Pattern: cloudflare.F("example.com"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", trustedDomain.ID)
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

### 201

Created trusted domain.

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

- `errors` (`email_security_create_trusted_domain.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_create_trusted_domain.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_create_trusted_domain.response.201.errors.message`; string, required)
  - `documentation_url` (`email_security_create_trusted_domain.response.201.errors.documentation_url`; string, optional)
  - `source` (`email_security_create_trusted_domain.response.201.errors.source`; object, optional)
    - `pointer` (`email_security_create_trusted_domain.response.201.errors.source.pointer`; string, optional)
- `messages` (`email_security_create_trusted_domain.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_create_trusted_domain.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_create_trusted_domain.response.201.messages.message`; string, required)
  - `documentation_url` (`email_security_create_trusted_domain.response.201.messages.documentation_url`; string, optional)
  - `source` (`email_security_create_trusted_domain.response.201.messages.source`; object, optional)
    - `pointer` (`email_security_create_trusted_domain.response.201.messages.source.pointer`; string, optional)
- `success` (`email_security_create_trusted_domain.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_create_trusted_domain.response.201.result`; object, optional) — A trusted email domain.
  - `comments` (`email_security_create_trusted_domain.response.201.result.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Trusted partner domain"`
  - `created_at` (`email_security_create_trusted_domain.response.201.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`email_security_create_trusted_domain.response.201.result.id`; string, optional) — Trusted domain identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `is_recent` (`email_security_create_trusted_domain.response.201.result.is_recent`; boolean, optional) — Select to prevent recently registered domains from triggering a Suspicious or Malicious disposition.
    - example: `true`
  - `is_regex` (`email_security_create_trusted_domain.response.201.result.is_regex`; boolean, optional) — Whether `pattern` is a regular expression instead of a literal domain.
    - example: `false`
  - `is_similarity` (`email_security_create_trusted_domain.response.201.result.is_similarity`; boolean, optional) — Select for partner or other approved domains that have similar spelling to your connected domains. Prevents listed domains from triggering a Spoof disposition.
    - example: `false`
  - `last_modified` (`email_security_create_trusted_domain.response.201.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_at` (`email_security_create_trusted_domain.response.201.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `pattern` (`email_security_create_trusted_domain.response.201.result.pattern`; string, optional) — The domain pattern to trust, e.g. `example.com`.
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

- `errors` (`email_security_create_trusted_domain.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_create_trusted_domain.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_create_trusted_domain.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_create_trusted_domain.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/trusted-domains/methods/create/index.md
