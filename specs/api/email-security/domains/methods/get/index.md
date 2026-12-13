---
title: "Get an email domain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an email domain

Path: API Reference › Email Security › Domains

`GET /accounts/{account_id}/email-security/settings/domains/{domain_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/domains/{domain_id}`

Retrieves detailed information for a specific protected email domain including its delivery configuration, SPF/DMARC status, and authorization state.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_get_domain.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `domain_id` (`email_security_get_domain.path.domain_id`; string, required) — Domain identifier.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf email-security domains get <domain-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/domains/$DOMAIN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const domain = await client.emailSecurity.settings.domains.get(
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
domain = client.email_security.settings.domains.get(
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
  domain, err := client.EmailSecurity.Settings.Domains.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    email_security.SettingDomainGetParams{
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

data "cloudflare_email_security_domain" "example_email_security_domain" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  domain_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
}
```

## Responses

### 200

Domain details.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "allowed_delivery_modes": [
      "DIRECT"
    ],
    "authorization": {
      "authorized": true,
      "status_message": "string",
      "timestamp": "2019-08-24T14:15:22Z"
    },
    "created_at": "2014-01-01T05:20:00.12345Z",
    "dmarc_status": "none",
    "domain": "example.com",
    "drop_dispositions": [
      "MALICIOUS"
    ],
    "emails_processed": {
      "timestamp": "2019-08-24T14:15:22Z",
      "total_emails_processed": 0,
      "total_emails_processed_previous": 0
    },
    "folder": "AllItems",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "inbox_provider": "Microsoft",
    "integration_id": "55d7337e-1d0a-49fc-9826-925ba40df035",
    "ip_restrictions": [
      "192.0.2.0/24",
      "2001:db8::/32"
    ],
    "last_modified": "2014-01-01T05:20:00.12345Z",
    "lookback_hops": 0,
    "modified_at": "2014-01-01T05:20:00.12345Z",
    "o365_tenant_id": "string",
    "regions": [
      "GLOBAL"
    ],
    "require_tls_inbound": true,
    "require_tls_outbound": true,
    "spf_status": "none",
    "status": "PENDING",
    "transport": "string"
  }
}
```

- `errors` (`email_security_get_domain.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_domain.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_domain.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_get_domain.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_get_domain.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_get_domain.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_get_domain.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_get_domain.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_get_domain.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_get_domain.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_get_domain.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_get_domain.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_get_domain.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_get_domain.response.200.result`; object, optional)
  - `allowed_delivery_modes` (`email_security_get_domain.response.200.result.allowed_delivery_modes`; array of string, optional)
    - one of `"DIRECT"`, `"BCC"`, `"JOURNAL"`, `"API"`, `"RETRO_SCAN"`
  - `authorization` (`email_security_get_domain.response.200.result.authorization`; object, optional, nullable)
    - `authorized` (`email_security_get_domain.response.200.result.authorization.authorized`; boolean, required)
    - `timestamp` (`email_security_get_domain.response.200.result.authorization.timestamp`; string, required)
      - format: `date-time`
    - `status_message` (`email_security_get_domain.response.200.result.authorization.status_message`; string, optional, nullable)
  - `created_at` (`email_security_get_domain.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `dmarc_status` (`email_security_get_domain.response.200.result.dmarc_status`; string, optional, nullable)
    - one of `"none"`, `"good"`, `"invalid"`, `null`
  - `domain` (`email_security_get_domain.response.200.result.domain`; string, optional)
    - example: `"example.com"`
  - `drop_dispositions` (`email_security_get_domain.response.200.result.drop_dispositions`; array of string, optional)
    - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
  - `emails_processed` (`email_security_get_domain.response.200.result.emails_processed`; object, optional, nullable)
    - `timestamp` (`email_security_get_domain.response.200.result.emails_processed.timestamp`; string, required)
      - format: `date-time`
    - `total_emails_processed` (`email_security_get_domain.response.200.result.emails_processed.total_emails_processed`; integer, required)
      - minimum: `0`
    - `total_emails_processed_previous` (`email_security_get_domain.response.200.result.emails_processed.total_emails_processed_previous`; integer, required)
      - minimum: `0`
  - `folder` (`email_security_get_domain.response.200.result.folder`; string, optional, nullable) — The mailbox folder to scan, for API-scanning domains.
    - one of `"AllItems"`, `"Inbox"`, `null`
  - `id` (`email_security_get_domain.response.200.result.id`; string, optional) — Domain identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `inbox_provider` (`email_security_get_domain.response.200.result.inbox_provider`; string, optional, nullable)
    - one of `"Microsoft"`, `"Google"`, `null`
  - `integration_id` (`email_security_get_domain.response.200.result.integration_id`; string, optional, nullable)
    - format: `uuid`
  - `ip_restrictions` (`email_security_get_domain.response.200.result.ip_restrictions`; array of string, optional)
    - example: `["192.0.2.0/24","2001:db8::/32"]`
  - `last_modified` (`email_security_get_domain.response.200.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `lookback_hops` (`email_security_get_domain.response.200.result.lookback_hops`; integer, optional)
  - `modified_at` (`email_security_get_domain.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `o365_tenant_id` (`email_security_get_domain.response.200.result.o365_tenant_id`; string, optional, nullable)
  - `regions` (`email_security_get_domain.response.200.result.regions`; array of string, optional)
    - one of `"GLOBAL"`, `"AU"`, `"DE"`, `"IN"`, `"US"`
  - `require_tls_inbound` (`email_security_get_domain.response.200.result.require_tls_inbound`; boolean, optional, nullable)
  - `require_tls_outbound` (`email_security_get_domain.response.200.result.require_tls_outbound`; boolean, optional, nullable)
  - `spf_status` (`email_security_get_domain.response.200.result.spf_status`; string, optional, nullable)
    - one of `"none"`, `"good"`, `"neutral"`, `"open"`, `"invalid"`, `null`
  - `status` (`email_security_get_domain.response.200.result.status`; string, optional, nullable)
    - one of `"PENDING"`, `"ACTIVE"`, `"FAILED"`, `"TIMEOUT"`, `null`
  - `transport` (`email_security_get_domain.response.200.result.transport`; string, optional)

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

- `errors` (`email_security_get_domain.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_get_domain.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_get_domain.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_get_domain.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/domains/methods/get/index.md
