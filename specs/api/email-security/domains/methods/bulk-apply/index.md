---
title: "Batch domain operations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Batch domain operations

Path: API Reference › Email Security › Domains

`POST /accounts/{account_id}/email-security/settings/domains/batch`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/domains/batch`

Executes multiple domain operations in a single request. All four operation arrays
(deletes, patches, puts, posts) are required and executed in order.
Send empty arrays for unused operations.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_batch_domains.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `deletes` (`email_security_batch_domains.deletes`; array of object, required) — IDs of the domains to remove protection from.
  - `id` (`email_security_batch_domains.deletes.id`; string, required) — Domain identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `patches` (`email_security_batch_domains.patches`; array of unknown, required) — Partial updates to apply — each entry carries the domain's ID and only the fields to change.
  - `id` (`email_security_batch_domains.patches.id`; string, required) — Domain identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `allowed_delivery_modes` (`email_security_batch_domains.patches.allowed_delivery_modes`; array of string, optional) — Delivery modes to onboard the domain through.
    - one of `"DIRECT"`, `"BCC"`, `"JOURNAL"`, `"API"`, `"RETRO_SCAN"`
  - `drop_dispositions` (`email_security_batch_domains.patches.drop_dispositions`; array of string, optional) — Dispositions to drop instead of delivering, e.g. `["MALICIOUS", "SPAM"]`.
    - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
  - `folder` (`email_security_batch_domains.patches.folder`; string, optional, nullable) — The mailbox folder to scan, for API-scanning domains.
    - one of `"AllItems"`, `"Inbox"`, `null`
  - `integration_id` (`email_security_batch_domains.patches.integration_id`; string, optional, nullable) — Identifier of the CASB integration that authorizes this domain. The integration also enables API scanning, post-delivery actions, and directory sync.
    - format: `uuid`
  - `ip_restrictions` (`email_security_batch_domains.patches.ip_restrictions`; array of string, optional) — Source IP ranges mail is accepted from. Any other source is rejected.
    - example: `["192.0.2.0/24","2001:db8::/32"]`
  - `lookback_hops` (`email_security_batch_domains.patches.lookback_hops`; integer, optional) — Number of hops to trace back through received headers when reconstructing the original message (1-20).
    - maximum: `20` · minimum: `1`
  - `regions` (`email_security_batch_domains.patches.regions`; array of string, optional) — Regions that process messages for this domain, e.g. `["GLOBAL"]` or `["US"]`.
    - one of `"GLOBAL"`, `"AU"`, `"DE"`, `"IN"`, `"US"`
  - `require_tls_inbound` (`email_security_batch_domains.patches.require_tls_inbound`; boolean, optional) — Require TLS on inbound connections.
  - `require_tls_outbound` (`email_security_batch_domains.patches.require_tls_outbound`; boolean, optional) — Require TLS on outbound connections.
  - `transport` (`email_security_batch_domains.patches.transport`; string, optional) — The mail transport hostname for MX/Inline delivery — the MX record Cloudflare delivers email to (e.g. `mx.example.com`).
- `posts` (`email_security_batch_domains.posts`; array of object, required) — Domains to add protection for.
  - `allowed_delivery_modes` (`email_security_batch_domains.posts.allowed_delivery_modes`; array of string, required) — Delivery modes to onboard the domain through.
    - one of `"DIRECT"`, `"BCC"`, `"JOURNAL"`, `"API"`, `"RETRO_SCAN"`
  - `domain` (`email_security_batch_domains.posts.domain`; string, required) — The email domain to protect.
  - `drop_dispositions` (`email_security_batch_domains.posts.drop_dispositions`; array of string, required) — Dispositions to drop instead of delivering, e.g. `["MALICIOUS", "SPAM"]`.
    - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
  - `ip_restrictions` (`email_security_batch_domains.posts.ip_restrictions`; array of string, required) — Source IP ranges mail is accepted from. Any other source is rejected.
    - example: `["192.0.2.0/24","2001:db8::/32"]`
  - `regions` (`email_security_batch_domains.posts.regions`; array of string, required) — Regions that process messages for this domain, e.g. `["GLOBAL"]` or `["US"]`.
    - one of `"GLOBAL"`, `"AU"`, `"DE"`, `"IN"`, `"US"`
  - `folder` (`email_security_batch_domains.posts.folder`; string, optional, nullable) — The mailbox folder to scan, for API-scanning domains.
    - one of `"AllItems"`, `"Inbox"`, `null`
  - `integration_id` (`email_security_batch_domains.posts.integration_id`; string, optional, nullable) — Identifier of the CASB integration that authorizes this domain. The integration also enables API scanning, post-delivery actions, and directory sync.
    - format: `uuid`
  - `lookback_hops` (`email_security_batch_domains.posts.lookback_hops`; integer, optional, nullable) — Number of hops to trace back through received headers when reconstructing the original message (1-20).
    - maximum: `20` · minimum: `1`
  - `require_tls_inbound` (`email_security_batch_domains.posts.require_tls_inbound`; boolean, optional, nullable) — Require TLS on inbound connections.
  - `require_tls_outbound` (`email_security_batch_domains.posts.require_tls_outbound`; boolean, optional, nullable) — Require TLS on outbound connections.
  - `transport` (`email_security_batch_domains.posts.transport`; string, optional, nullable) — The mail transport hostname for MX/Inline delivery — the MX record Cloudflare delivers email to (e.g. `mx.example.com`).
- `puts` (`email_security_batch_domains.puts`; array of unknown, required) — Full replacements to apply — each entry carries the domain's ID and every field of its new value.
  - `allowed_delivery_modes` (`email_security_batch_domains.puts.allowed_delivery_modes`; array of string, required) — Delivery modes to onboard the domain through.
    - one of `"DIRECT"`, `"BCC"`, `"JOURNAL"`, `"API"`, `"RETRO_SCAN"`
  - `drop_dispositions` (`email_security_batch_domains.puts.drop_dispositions`; array of string, required) — Dispositions to drop instead of delivering, e.g. `["MALICIOUS", "SPAM"]`.
    - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
  - `ip_restrictions` (`email_security_batch_domains.puts.ip_restrictions`; array of string, required) — Source IP ranges mail is accepted from. Any other source is rejected.
    - example: `["192.0.2.0/24","2001:db8::/32"]`
  - `regions` (`email_security_batch_domains.puts.regions`; array of string, required) — Regions that process messages for this domain, e.g. `["GLOBAL"]` or `["US"]`.
    - one of `"GLOBAL"`, `"AU"`, `"DE"`, `"IN"`, `"US"`
  - `id` (`email_security_batch_domains.puts.id`; string, required) — Domain identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `folder` (`email_security_batch_domains.puts.folder`; string, optional, nullable) — The mailbox folder to scan, for API-scanning domains.
    - one of `"AllItems"`, `"Inbox"`, `null`
  - `integration_id` (`email_security_batch_domains.puts.integration_id`; string, optional, nullable) — Identifier of the CASB integration that authorizes this domain. The integration also enables API scanning, post-delivery actions, and directory sync.
    - format: `uuid`
  - `lookback_hops` (`email_security_batch_domains.puts.lookback_hops`; integer, optional, nullable) — Number of hops to trace back through received headers when reconstructing the original message (1-20).
    - maximum: `20` · minimum: `1`
  - `require_tls_inbound` (`email_security_batch_domains.puts.require_tls_inbound`; boolean, optional, nullable) — Require TLS on inbound connections.
  - `require_tls_outbound` (`email_security_batch_domains.puts.require_tls_outbound`; boolean, optional, nullable) — Require TLS on outbound connections.
  - `transport` (`email_security_batch_domains.puts.transport`; string, optional, nullable) — The mail transport hostname for MX/Inline delivery — the MX record Cloudflare delivers email to (e.g. `mx.example.com`).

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
      "transport": "string",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ],
  "posts": [
    {
      "allowed_delivery_modes": [
        "DIRECT"
      ],
      "domain": "string",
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
  ],
  "puts": [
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
      "transport": "string",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf email-security domains bulk-apply \
    --deletes <deletes> \
    --patches <patches> \
    --posts <posts> \
    --puts <puts>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/domains/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"deletes":[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}],"patches":[{"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}],"posts":[{"allowed_delivery_modes":["DIRECT"],"domain":"<domain>","drop_dispositions":["MALICIOUS"],"ip_restrictions":["192.0.2.0/24","2001:db8::/32"],"regions":["GLOBAL"]}],"puts":[{"allowed_delivery_modes":["DIRECT"],"drop_dispositions":["MALICIOUS"],"ip_restrictions":["192.0.2.0/24","2001:db8::/32"],"regions":["GLOBAL"],"id":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailSecurity.settings.domains.batch({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  deletes: [{ id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415' }],
  patches: [{ id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415' }],
  posts: [
    {
      allowed_delivery_modes: ['DIRECT'],
      domain: 'domain',
      drop_dispositions: ['MALICIOUS'],
      ip_restrictions: ['192.0.2.0/24', '2001:db8::/32'],
      regions: ['GLOBAL'],
    },
  ],
  puts: [
    {
      id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
      allowed_delivery_modes: ['DIRECT'],
      drop_dispositions: ['MALICIOUS'],
      ip_restrictions: ['192.0.2.0/24', '2001:db8::/32'],
      regions: ['GLOBAL'],
    },
  ],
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
response = client.email_security.settings.domains.batch(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    deletes=[{
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }],
    patches=[{
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }],
    posts=[{
        "allowed_delivery_modes": ["DIRECT"],
        "domain": "domain",
        "drop_dispositions": ["MALICIOUS"],
        "ip_restrictions": ["192.0.2.0/24", "2001:db8::/32"],
        "regions": ["GLOBAL"],
    }],
    puts=[{
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "allowed_delivery_modes": ["DIRECT"],
        "drop_dispositions": ["MALICIOUS"],
        "ip_restrictions": ["192.0.2.0/24", "2001:db8::/32"],
        "regions": ["GLOBAL"],
    }],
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
  response, err := client.EmailSecurity.Settings.Domains.Batch(context.TODO(), email_security.SettingDomainBatchParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Deletes: cloudflare.F([]email_security.SettingDomainBatchParamsDelete{email_security.SettingDomainBatchParamsDelete{
      ID: cloudflare.F("f174e90a-fafe-4643-bbbc-4a0ed4fc8415"),
    }}),
    Patches: cloudflare.F([]email_security.SettingDomainBatchParamsPatch{email_security.SettingDomainBatchParamsPatch{
      ID: cloudflare.F("f174e90a-fafe-4643-bbbc-4a0ed4fc8415"),
    }}),
    Posts: cloudflare.F([]email_security.SettingDomainBatchParamsPost{email_security.SettingDomainBatchParamsPost{
      AllowedDeliveryModes: cloudflare.F([]email_security.SettingDomainBatchParamsPostsAllowedDeliveryMode{email_security.SettingDomainBatchParamsPostsAllowedDeliveryModeDirect}),
      Domain: cloudflare.F("domain"),
      DropDispositions: cloudflare.F([]email_security.SettingDomainBatchParamsPostsDropDisposition{email_security.SettingDomainBatchParamsPostsDropDispositionMalicious}),
      IPRestrictions: cloudflare.F([]string{"192.0.2.0/24", "2001:db8::/32"}),
      Regions: cloudflare.F([]email_security.SettingDomainBatchParamsPostsRegion{email_security.SettingDomainBatchParamsPostsRegionGlobal}),
    }}),
    Puts: cloudflare.F([]email_security.SettingDomainBatchParamsPut{email_security.SettingDomainBatchParamsPut{
      ID: cloudflare.F("f174e90a-fafe-4643-bbbc-4a0ed4fc8415"),
      AllowedDeliveryModes: cloudflare.F([]email_security.SettingDomainBatchParamsPutsAllowedDeliveryMode{email_security.SettingDomainBatchParamsPutsAllowedDeliveryModeDirect}),
      DropDispositions: cloudflare.F([]email_security.SettingDomainBatchParamsPutsDropDisposition{email_security.SettingDomainBatchParamsPutsDropDispositionMalicious}),
      IPRestrictions: cloudflare.F([]string{"192.0.2.0/24", "2001:db8::/32"}),
      Regions: cloudflare.F([]email_security.SettingDomainBatchParamsPutsRegion{email_security.SettingDomainBatchParamsPutsRegionGlobal}),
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
    ],
    "posts": [
      {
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
    ],
    "puts": [
      {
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
    ]
  }
}
```

- `errors` (`email_security_batch_domains.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_batch_domains.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_batch_domains.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_batch_domains.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_batch_domains.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_batch_domains.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_batch_domains.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_batch_domains.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_batch_domains.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_batch_domains.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_batch_domains.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_batch_domains.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_batch_domains.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_batch_domains.response.200.result`; object, optional)
  - `deletes` (`email_security_batch_domains.response.200.result.deletes`; array of object, required)
    - `id` (`email_security_batch_domains.response.200.result.deletes.id`; string, required) — Domain identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `patches` (`email_security_batch_domains.response.200.result.patches`; array of object, required)
    - `allowed_delivery_modes` (`email_security_batch_domains.response.200.result.patches.allowed_delivery_modes`; array of string, optional)
      - one of `"DIRECT"`, `"BCC"`, `"JOURNAL"`, `"API"`, `"RETRO_SCAN"`
    - `authorization` (`email_security_batch_domains.response.200.result.patches.authorization`; object, optional, nullable)
      - `authorized` (`email_security_batch_domains.response.200.result.patches.authorization.authorized`; boolean, required)
      - `timestamp` (`email_security_batch_domains.response.200.result.patches.authorization.timestamp`; string, required)
        - format: `date-time`
      - `status_message` (`email_security_batch_domains.response.200.result.patches.authorization.status_message`; string, optional, nullable)
    - `created_at` (`email_security_batch_domains.response.200.result.patches.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `dmarc_status` (`email_security_batch_domains.response.200.result.patches.dmarc_status`; string, optional, nullable)
      - one of `"none"`, `"good"`, `"invalid"`, `null`
    - `domain` (`email_security_batch_domains.response.200.result.patches.domain`; string, optional)
      - example: `"example.com"`
    - `drop_dispositions` (`email_security_batch_domains.response.200.result.patches.drop_dispositions`; array of string, optional)
      - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
    - `emails_processed` (`email_security_batch_domains.response.200.result.patches.emails_processed`; object, optional, nullable)
      - `timestamp` (`email_security_batch_domains.response.200.result.patches.emails_processed.timestamp`; string, required)
        - format: `date-time`
      - `total_emails_processed` (`email_security_batch_domains.response.200.result.patches.emails_processed.total_emails_processed`; integer, required)
        - minimum: `0`
      - `total_emails_processed_previous` (`email_security_batch_domains.response.200.result.patches.emails_processed.total_emails_processed_previous`; integer, required)
        - minimum: `0`
    - `folder` (`email_security_batch_domains.response.200.result.patches.folder`; string, optional, nullable) — The mailbox folder to scan, for API-scanning domains.
      - one of `"AllItems"`, `"Inbox"`, `null`
    - `id` (`email_security_batch_domains.response.200.result.patches.id`; string, optional) — Domain identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `inbox_provider` (`email_security_batch_domains.response.200.result.patches.inbox_provider`; string, optional, nullable)
      - one of `"Microsoft"`, `"Google"`, `null`
    - `integration_id` (`email_security_batch_domains.response.200.result.patches.integration_id`; string, optional, nullable)
      - format: `uuid`
    - `ip_restrictions` (`email_security_batch_domains.response.200.result.patches.ip_restrictions`; array of string, optional)
      - example: `["192.0.2.0/24","2001:db8::/32"]`
    - `last_modified` (`email_security_batch_domains.response.200.result.patches.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `lookback_hops` (`email_security_batch_domains.response.200.result.patches.lookback_hops`; integer, optional)
    - `modified_at` (`email_security_batch_domains.response.200.result.patches.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `o365_tenant_id` (`email_security_batch_domains.response.200.result.patches.o365_tenant_id`; string, optional, nullable)
    - `regions` (`email_security_batch_domains.response.200.result.patches.regions`; array of string, optional)
      - one of `"GLOBAL"`, `"AU"`, `"DE"`, `"IN"`, `"US"`
    - `require_tls_inbound` (`email_security_batch_domains.response.200.result.patches.require_tls_inbound`; boolean, optional, nullable)
    - `require_tls_outbound` (`email_security_batch_domains.response.200.result.patches.require_tls_outbound`; boolean, optional, nullable)
    - `spf_status` (`email_security_batch_domains.response.200.result.patches.spf_status`; string, optional, nullable)
      - one of `"none"`, `"good"`, `"neutral"`, `"open"`, `"invalid"`, `null`
    - `status` (`email_security_batch_domains.response.200.result.patches.status`; string, optional, nullable)
      - one of `"PENDING"`, `"ACTIVE"`, `"FAILED"`, `"TIMEOUT"`, `null`
    - `transport` (`email_security_batch_domains.response.200.result.patches.transport`; string, optional)
  - `posts` (`email_security_batch_domains.response.200.result.posts`; array of object, required)
    - `allowed_delivery_modes` (`email_security_batch_domains.response.200.result.posts.allowed_delivery_modes`; array of string, optional)
      - one of `"DIRECT"`, `"BCC"`, `"JOURNAL"`, `"API"`, `"RETRO_SCAN"`
    - `authorization` (`email_security_batch_domains.response.200.result.posts.authorization`; object, optional, nullable)
      - `authorized` (`email_security_batch_domains.response.200.result.posts.authorization.authorized`; boolean, required)
      - `timestamp` (`email_security_batch_domains.response.200.result.posts.authorization.timestamp`; string, required)
        - format: `date-time`
      - `status_message` (`email_security_batch_domains.response.200.result.posts.authorization.status_message`; string, optional, nullable)
    - `created_at` (`email_security_batch_domains.response.200.result.posts.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `dmarc_status` (`email_security_batch_domains.response.200.result.posts.dmarc_status`; string, optional, nullable)
      - one of `"none"`, `"good"`, `"invalid"`, `null`
    - `domain` (`email_security_batch_domains.response.200.result.posts.domain`; string, optional)
      - example: `"example.com"`
    - `drop_dispositions` (`email_security_batch_domains.response.200.result.posts.drop_dispositions`; array of string, optional)
      - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
    - `emails_processed` (`email_security_batch_domains.response.200.result.posts.emails_processed`; object, optional, nullable)
      - `timestamp` (`email_security_batch_domains.response.200.result.posts.emails_processed.timestamp`; string, required)
        - format: `date-time`
      - `total_emails_processed` (`email_security_batch_domains.response.200.result.posts.emails_processed.total_emails_processed`; integer, required)
        - minimum: `0`
      - `total_emails_processed_previous` (`email_security_batch_domains.response.200.result.posts.emails_processed.total_emails_processed_previous`; integer, required)
        - minimum: `0`
    - `folder` (`email_security_batch_domains.response.200.result.posts.folder`; string, optional, nullable) — The mailbox folder to scan, for API-scanning domains.
      - one of `"AllItems"`, `"Inbox"`, `null`
    - `id` (`email_security_batch_domains.response.200.result.posts.id`; string, optional) — Domain identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `inbox_provider` (`email_security_batch_domains.response.200.result.posts.inbox_provider`; string, optional, nullable)
      - one of `"Microsoft"`, `"Google"`, `null`
    - `integration_id` (`email_security_batch_domains.response.200.result.posts.integration_id`; string, optional, nullable)
      - format: `uuid`
    - `ip_restrictions` (`email_security_batch_domains.response.200.result.posts.ip_restrictions`; array of string, optional)
      - example: `["192.0.2.0/24","2001:db8::/32"]`
    - `last_modified` (`email_security_batch_domains.response.200.result.posts.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `lookback_hops` (`email_security_batch_domains.response.200.result.posts.lookback_hops`; integer, optional)
    - `modified_at` (`email_security_batch_domains.response.200.result.posts.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `o365_tenant_id` (`email_security_batch_domains.response.200.result.posts.o365_tenant_id`; string, optional, nullable)
    - `regions` (`email_security_batch_domains.response.200.result.posts.regions`; array of string, optional)
      - one of `"GLOBAL"`, `"AU"`, `"DE"`, `"IN"`, `"US"`
    - `require_tls_inbound` (`email_security_batch_domains.response.200.result.posts.require_tls_inbound`; boolean, optional, nullable)
    - `require_tls_outbound` (`email_security_batch_domains.response.200.result.posts.require_tls_outbound`; boolean, optional, nullable)
    - `spf_status` (`email_security_batch_domains.response.200.result.posts.spf_status`; string, optional, nullable)
      - one of `"none"`, `"good"`, `"neutral"`, `"open"`, `"invalid"`, `null`
    - `status` (`email_security_batch_domains.response.200.result.posts.status`; string, optional, nullable)
      - one of `"PENDING"`, `"ACTIVE"`, `"FAILED"`, `"TIMEOUT"`, `null`
    - `transport` (`email_security_batch_domains.response.200.result.posts.transport`; string, optional)
  - `puts` (`email_security_batch_domains.response.200.result.puts`; array of object, required)
    - `allowed_delivery_modes` (`email_security_batch_domains.response.200.result.puts.allowed_delivery_modes`; array of string, optional)
      - one of `"DIRECT"`, `"BCC"`, `"JOURNAL"`, `"API"`, `"RETRO_SCAN"`
    - `authorization` (`email_security_batch_domains.response.200.result.puts.authorization`; object, optional, nullable)
      - `authorized` (`email_security_batch_domains.response.200.result.puts.authorization.authorized`; boolean, required)
      - `timestamp` (`email_security_batch_domains.response.200.result.puts.authorization.timestamp`; string, required)
        - format: `date-time`
      - `status_message` (`email_security_batch_domains.response.200.result.puts.authorization.status_message`; string, optional, nullable)
    - `created_at` (`email_security_batch_domains.response.200.result.puts.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `dmarc_status` (`email_security_batch_domains.response.200.result.puts.dmarc_status`; string, optional, nullable)
      - one of `"none"`, `"good"`, `"invalid"`, `null`
    - `domain` (`email_security_batch_domains.response.200.result.puts.domain`; string, optional)
      - example: `"example.com"`
    - `drop_dispositions` (`email_security_batch_domains.response.200.result.puts.drop_dispositions`; array of string, optional)
      - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
    - `emails_processed` (`email_security_batch_domains.response.200.result.puts.emails_processed`; object, optional, nullable)
      - `timestamp` (`email_security_batch_domains.response.200.result.puts.emails_processed.timestamp`; string, required)
        - format: `date-time`
      - `total_emails_processed` (`email_security_batch_domains.response.200.result.puts.emails_processed.total_emails_processed`; integer, required)
        - minimum: `0`
      - `total_emails_processed_previous` (`email_security_batch_domains.response.200.result.puts.emails_processed.total_emails_processed_previous`; integer, required)
        - minimum: `0`
    - `folder` (`email_security_batch_domains.response.200.result.puts.folder`; string, optional, nullable) — The mailbox folder to scan, for API-scanning domains.
      - one of `"AllItems"`, `"Inbox"`, `null`
    - `id` (`email_security_batch_domains.response.200.result.puts.id`; string, optional) — Domain identifier.
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `inbox_provider` (`email_security_batch_domains.response.200.result.puts.inbox_provider`; string, optional, nullable)
      - one of `"Microsoft"`, `"Google"`, `null`
    - `integration_id` (`email_security_batch_domains.response.200.result.puts.integration_id`; string, optional, nullable)
      - format: `uuid`
    - `ip_restrictions` (`email_security_batch_domains.response.200.result.puts.ip_restrictions`; array of string, optional)
      - example: `["192.0.2.0/24","2001:db8::/32"]`
    - `last_modified` (`email_security_batch_domains.response.200.result.puts.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `lookback_hops` (`email_security_batch_domains.response.200.result.puts.lookback_hops`; integer, optional)
    - `modified_at` (`email_security_batch_domains.response.200.result.puts.modified_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `o365_tenant_id` (`email_security_batch_domains.response.200.result.puts.o365_tenant_id`; string, optional, nullable)
    - `regions` (`email_security_batch_domains.response.200.result.puts.regions`; array of string, optional)
      - one of `"GLOBAL"`, `"AU"`, `"DE"`, `"IN"`, `"US"`
    - `require_tls_inbound` (`email_security_batch_domains.response.200.result.puts.require_tls_inbound`; boolean, optional, nullable)
    - `require_tls_outbound` (`email_security_batch_domains.response.200.result.puts.require_tls_outbound`; boolean, optional, nullable)
    - `spf_status` (`email_security_batch_domains.response.200.result.puts.spf_status`; string, optional, nullable)
      - one of `"none"`, `"good"`, `"neutral"`, `"open"`, `"invalid"`, `null`
    - `status` (`email_security_batch_domains.response.200.result.puts.status`; string, optional, nullable)
      - one of `"PENDING"`, `"ACTIVE"`, `"FAILED"`, `"TIMEOUT"`, `null`
    - `transport` (`email_security_batch_domains.response.200.result.puts.transport`; string, optional)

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

- `errors` (`email_security_batch_domains.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_batch_domains.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_batch_domains.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_batch_domains.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/domains/methods/bulk-apply/index.md
