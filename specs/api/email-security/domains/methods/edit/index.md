---
title: "Update an email domain"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an email domain

Path: API Reference › Email Security › Domains

`PATCH /accounts/{account_id}/email-security/settings/domains/{domain_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/domains/{domain_id}`

Updates configuration for a protected email domain. Only provided fields will be modified. Changes affect delivery mode, security settings, and regional processing.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_update_domain.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `domain_id` (`email_security_update_domain.path.domain_id`; string, required) — Domain identifier.
  - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `allowed_delivery_modes` (`email_security_update_domain.allowed_delivery_modes`; array of string, optional) — Delivery modes to onboard the domain through.
  - one of `"DIRECT"`, `"BCC"`, `"JOURNAL"`, `"API"`, `"RETRO_SCAN"`
- `drop_dispositions` (`email_security_update_domain.drop_dispositions`; array of string, optional) — Dispositions to drop instead of delivering, e.g. `["MALICIOUS", "SPAM"]`.
  - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
- `folder` (`email_security_update_domain.folder`; string, optional, nullable) — The mailbox folder to scan, for API-scanning domains.
  - one of `"AllItems"`, `"Inbox"`, `null`
- `integration_id` (`email_security_update_domain.integration_id`; string, optional, nullable) — Identifier of the CASB integration that authorizes this domain. The integration also enables API scanning, post-delivery actions, and directory sync.
  - format: `uuid`
- `ip_restrictions` (`email_security_update_domain.ip_restrictions`; array of string, optional) — Source IP ranges mail is accepted from. Any other source is rejected.
  - example: `["192.0.2.0/24","2001:db8::/32"]`
- `lookback_hops` (`email_security_update_domain.lookback_hops`; integer, optional) — Number of hops to trace back through received headers when reconstructing the original message (1-20).
  - maximum: `20` · minimum: `1`
- `regions` (`email_security_update_domain.regions`; array of string, optional) — Regions that process messages for this domain, e.g. `["GLOBAL"]` or `["US"]`.
  - one of `"GLOBAL"`, `"AU"`, `"DE"`, `"IN"`, `"US"`
- `require_tls_inbound` (`email_security_update_domain.require_tls_inbound`; boolean, optional) — Require TLS on inbound connections.
- `require_tls_outbound` (`email_security_update_domain.require_tls_outbound`; boolean, optional) — Require TLS on outbound connections.
- `transport` (`email_security_update_domain.transport`; string, optional) — The mail transport hostname for MX/Inline delivery — the MX record Cloudflare delivers email to (e.g. `mx.example.com`).

## Example request

```json
{
  "allowed_delivery_modes": [
    "DIRECT"
  ],
  "drop_dispositions": [
    "MALICIOUS"
  ],
  "folder": "AllItems",
  "integration_id": "55d7337e-1d0a-49fc-9826-925ba40df035",
  "ip_restrictions": [
    "192.0.2.0/24",
    "2001:db8::/32"
  ],
  "lookback_hops": 1,
  "regions": [
    "GLOBAL"
  ],
  "require_tls_inbound": true,
  "require_tls_outbound": true,
  "transport": "string"
}
```

## Code samples

### cf CLI

```cf
cf email-security domains edit <domain-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/domains/$DOMAIN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"ip_restrictions":["192.0.2.0/24","2001:db8::/32"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailSecurity.settings.domains.edit(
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
response = client.email_security.settings.domains.edit(
    domain_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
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
  response, err := client.EmailSecurity.Settings.Domains.Edit(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    email_security.SettingDomainEditParams{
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

Updated domain.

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

- `errors` (`email_security_update_domain.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_update_domain.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_update_domain.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_update_domain.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_update_domain.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_update_domain.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_update_domain.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_update_domain.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_update_domain.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_update_domain.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_update_domain.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_update_domain.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_update_domain.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_update_domain.response.200.result`; object, optional)
  - `allowed_delivery_modes` (`email_security_update_domain.response.200.result.allowed_delivery_modes`; array of string, optional)
    - one of `"DIRECT"`, `"BCC"`, `"JOURNAL"`, `"API"`, `"RETRO_SCAN"`
  - `authorization` (`email_security_update_domain.response.200.result.authorization`; object, optional, nullable)
    - `authorized` (`email_security_update_domain.response.200.result.authorization.authorized`; boolean, required)
    - `timestamp` (`email_security_update_domain.response.200.result.authorization.timestamp`; string, required)
      - format: `date-time`
    - `status_message` (`email_security_update_domain.response.200.result.authorization.status_message`; string, optional, nullable)
  - `created_at` (`email_security_update_domain.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `dmarc_status` (`email_security_update_domain.response.200.result.dmarc_status`; string, optional, nullable)
    - one of `"none"`, `"good"`, `"invalid"`, `null`
  - `domain` (`email_security_update_domain.response.200.result.domain`; string, optional)
    - example: `"example.com"`
  - `drop_dispositions` (`email_security_update_domain.response.200.result.drop_dispositions`; array of string, optional)
    - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
  - `emails_processed` (`email_security_update_domain.response.200.result.emails_processed`; object, optional, nullable)
    - `timestamp` (`email_security_update_domain.response.200.result.emails_processed.timestamp`; string, required)
      - format: `date-time`
    - `total_emails_processed` (`email_security_update_domain.response.200.result.emails_processed.total_emails_processed`; integer, required)
      - minimum: `0`
    - `total_emails_processed_previous` (`email_security_update_domain.response.200.result.emails_processed.total_emails_processed_previous`; integer, required)
      - minimum: `0`
  - `folder` (`email_security_update_domain.response.200.result.folder`; string, optional, nullable) — The mailbox folder to scan, for API-scanning domains.
    - one of `"AllItems"`, `"Inbox"`, `null`
  - `id` (`email_security_update_domain.response.200.result.id`; string, optional) — Domain identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `inbox_provider` (`email_security_update_domain.response.200.result.inbox_provider`; string, optional, nullable)
    - one of `"Microsoft"`, `"Google"`, `null`
  - `integration_id` (`email_security_update_domain.response.200.result.integration_id`; string, optional, nullable)
    - format: `uuid`
  - `ip_restrictions` (`email_security_update_domain.response.200.result.ip_restrictions`; array of string, optional)
    - example: `["192.0.2.0/24","2001:db8::/32"]`
  - `last_modified` (`email_security_update_domain.response.200.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `lookback_hops` (`email_security_update_domain.response.200.result.lookback_hops`; integer, optional)
  - `modified_at` (`email_security_update_domain.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `o365_tenant_id` (`email_security_update_domain.response.200.result.o365_tenant_id`; string, optional, nullable)
  - `regions` (`email_security_update_domain.response.200.result.regions`; array of string, optional)
    - one of `"GLOBAL"`, `"AU"`, `"DE"`, `"IN"`, `"US"`
  - `require_tls_inbound` (`email_security_update_domain.response.200.result.require_tls_inbound`; boolean, optional, nullable)
  - `require_tls_outbound` (`email_security_update_domain.response.200.result.require_tls_outbound`; boolean, optional, nullable)
  - `spf_status` (`email_security_update_domain.response.200.result.spf_status`; string, optional, nullable)
    - one of `"none"`, `"good"`, `"neutral"`, `"open"`, `"invalid"`, `null`
  - `status` (`email_security_update_domain.response.200.result.status`; string, optional, nullable)
    - one of `"PENDING"`, `"ACTIVE"`, `"FAILED"`, `"TIMEOUT"`, `null`
  - `transport` (`email_security_update_domain.response.200.result.transport`; string, optional)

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

- `errors` (`email_security_update_domain.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_update_domain.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_update_domain.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_update_domain.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/domains/methods/edit/index.md
