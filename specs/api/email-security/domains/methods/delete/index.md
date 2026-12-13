---
title: "Unprotect an email domain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Unprotect an email domain

Path: API Reference › Email Security › Domains

`DELETE /accounts/{account_id}/email-security/settings/domains/{domain_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/domains/{domain_id}`

Removes email security protection from a domain. After deletion, emails for this domain will no longer be processed by Email Security. This action cannot be undone.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_delete_domain.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `domain_id` (`email_security_delete_domain.path.domain_id`; string, required) — Domain identifier.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf email-security domains delete <domain-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/domains/$DOMAIN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const domain = await client.emailSecurity.settings.domains.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(domain.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
domain = client.email_security.settings.domains.delete(
    domain_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(domain.id)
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
  domain, err := client.EmailSecurity.Settings.Domains.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    email_security.SettingDomainDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", domain.ID)
}

```

### Terraform

```terraform
resource "cloudflare_email_security_domain" "example_email_security_domain" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  allowed_delivery_modes = ["DIRECT"]
  domain = "domain"
  drop_dispositions = ["MALICIOUS"]
  ip_restrictions = ["192.0.2.0/24", "2001:db8::/32"]
  regions = ["GLOBAL"]
  folder = "AllItems"
  integration_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  lookback_hops = 1
  require_tls_inbound = true
  require_tls_outbound = true
  transport = "transport"
}

# Import an existing cloudflare_email_security_domain:
# terraform import cloudflare_email_security_domain.example '<account_id>/<domain_id>'
```

## Responses

### 200

Deleted domain.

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

- `errors` (`email_security_delete_domain.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_delete_domain.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_delete_domain.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_delete_domain.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_delete_domain.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_delete_domain.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_delete_domain.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_delete_domain.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_delete_domain.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_delete_domain.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_delete_domain.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_delete_domain.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_delete_domain.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_delete_domain.response.200.result`; object, optional)
  - `id` (`email_security_delete_domain.response.200.result.id`; string, required) — Domain identifier.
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

- `errors` (`email_security_delete_domain.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_delete_domain.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_delete_domain.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_delete_domain.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/domains/methods/delete/index.md
