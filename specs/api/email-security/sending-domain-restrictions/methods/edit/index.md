---
title: "Update a sending domain restriction"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a sending domain restriction

Path: API Reference › Email Security › Sending Domain Restrictions

`PATCH /accounts/{account_id}/email-security/settings/sending_domain_restrictions/{sending_domain_restriction_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/sending_domain_restrictions/{sending_domain_restriction_id}`

Updates an existing sending domain restriction. Only provided fields will be modified. Changes affect which domains require TLS and which subdomains are excluded.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_update_sending_domain_restriction.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `sending_domain_restriction_id` (`email_security_update_sending_domain_restriction.path.sending_domain_restriction_id`; string, required) — Sending domain restriction identifier.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `comments` (`email_security_update_sending_domain_restriction.comments`; string, optional, nullable)
  - maxLength: `1024` · example: `"Enforce TLS for all mail from this domain"`
- `domain` (`email_security_update_sending_domain_restriction.domain`; string, optional) — Domain that requires TLS enforcement.
  - example: `"example.com"`
- `exclude` (`email_security_update_sending_domain_restriction.exclude`; array of string, optional) — Subdomains to exempt from TLS requirements.
  - example: `["subdomain.example.com"]`

## Example request

```json
{
  "comments": "Enforce TLS for all mail from this domain",
  "domain": "example.com",
  "exclude": [
    "subdomain.example.com"
  ]
}
```

## Code samples

### cf CLI

```cf
cf email-security sending-domain-restrictions edit <sending-domain-restriction-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/sending_domain_restrictions/$SENDING_DOMAIN_RESTRICTION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"comments":"Enforce TLS for all mail from this domain","created_at":"2014-01-01T05:20:00.12345Z","domain":"example.com","exclude":["subdomain.example.com"],"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415","last_modified":"2014-01-01T05:20:00.12345Z","modified_at":"2014-01-01T05:20:00.12345Z"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailSecurity.settings.sendingDomainRestrictions.edit(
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
response = client.email_security.settings.sending_domain_restrictions.edit(
    sending_domain_restriction_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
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
  response, err := client.EmailSecurity.Settings.SendingDomainRestrictions.Edit(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    email_security.SettingSendingDomainRestrictionEditParams{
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

Updated sending domain restriction.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "comments": "Enforce TLS for all mail from this domain",
    "created_at": "2014-01-01T05:20:00.12345Z",
    "domain": "example.com",
    "exclude": [
      "subdomain.example.com"
    ],
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "last_modified": "2014-01-01T05:20:00.12345Z",
    "modified_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`email_security_update_sending_domain_restriction.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_update_sending_domain_restriction.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_update_sending_domain_restriction.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_update_sending_domain_restriction.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_update_sending_domain_restriction.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_update_sending_domain_restriction.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_update_sending_domain_restriction.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_update_sending_domain_restriction.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_update_sending_domain_restriction.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_update_sending_domain_restriction.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_update_sending_domain_restriction.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_update_sending_domain_restriction.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_update_sending_domain_restriction.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_update_sending_domain_restriction.response.200.result`; object, optional) — A sending domain restriction that enforces TLS (Transport Layer Security) requirements for emails from specific domains. If TLS is required, the system drops mail without TLS from the specified domain.
  - `comments` (`email_security_update_sending_domain_restriction.response.200.result.comments`; string, optional, nullable)
    - maxLength: `1024` · example: `"Enforce TLS for all mail from this domain"`
  - `created_at` (`email_security_update_sending_domain_restriction.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `domain` (`email_security_update_sending_domain_restriction.response.200.result.domain`; string, optional) — Domain that requires TLS enforcement.
    - example: `"example.com"`
  - `exclude` (`email_security_update_sending_domain_restriction.response.200.result.exclude`; array of string, optional) — Subdomains to exempt from TLS requirements.
    - example: `["subdomain.example.com"]`
  - `id` (`email_security_update_sending_domain_restriction.response.200.result.id`; string, optional) — Sending domain restriction identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `last_modified` (`email_security_update_sending_domain_restriction.response.200.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_at` (`email_security_update_sending_domain_restriction.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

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

- `errors` (`email_security_update_sending_domain_restriction.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_update_sending_domain_restriction.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_update_sending_domain_restriction.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_update_sending_domain_restriction.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/sending-domain-restrictions/methods/edit/index.md
