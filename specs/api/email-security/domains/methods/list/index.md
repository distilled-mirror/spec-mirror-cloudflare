---
title: "List protected email domains"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List protected email domains

Path: API Reference › Email Security › Domains

`GET /accounts/{account_id}/email-security/settings/domains`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/settings/domains`

Returns a paginated list of email domains protected by Email Security. Includes domain configuration, delivery modes, and authorization status. Supports filtering by delivery mode and integration ID.

Accepted token permissions (at least one required): `Cloud Email Security: Write`, `Cloud Email Security: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_list_domains.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`email_security_list_domains.query.page`; integer, optional) — Current page within paginated list of results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`email_security_list_domains.query.per_page`; integer, optional) — The number of results per page. Maximum value is 1000.
  - maximum: `1000` · minimum: `1` · default: `20` · example: `20`
- `search` (`email_security_list_domains.query.search`; string, optional) — Search term for filtering records. Behavior may change.
- `order` (`email_security_list_domains.query.order`; string, optional) — Field to sort by.
  - one of `"domain"`, `"created_at"`
- `direction` (`email_security_list_domains.query.direction`; string, optional) — The sorting direction.
  - one of `"asc"`, `"desc"`
- `allowed_delivery_mode` (`email_security_list_domains.query.allowed_delivery_mode`; string, optional) — Delivery mode to filter by.
  - one of `"DIRECT"`, `"BCC"`, `"JOURNAL"`, `"API"`, `"RETRO_SCAN"`
- `domain` (`email_security_list_domains.query.domain`; array of string, optional) — Domain names to filter by.
- `active_delivery_mode` (`email_security_list_domains.query.active_delivery_mode`; string, optional) — Currently active delivery mode to filter by.
  - one of `"DIRECT"`, `"BCC"`, `"JOURNAL"`, `"API"`, `"RETRO_SCAN"`
- `integration_id` (`email_security_list_domains.query.integration_id`; string, optional) — Integration ID to filter by.
  - format: `uuid`
- `status` (`email_security_list_domains.query.status`; string, optional) — Filters response to domains with the provided status.
  - one of `"PENDING"`, `"ACTIVE"`, `"FAILED"`, `"TIMEOUT"`, `null`

## Code samples

### cf CLI

```cf
cf email-security domains list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/settings/domains \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const domainListResponse of client.emailSecurity.settings.domains.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(domainListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_security.settings.domains.list(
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
  page, err := client.EmailSecurity.Settings.Domains.List(context.TODO(), email_security.SettingDomainListParams{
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
data "cloudflare_email_security_domain" "example_email_security_domain" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  domain_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
}

data "cloudflare_email_security_domains" "example_email_security_domains" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  active_delivery_mode = "DIRECT"
  allowed_delivery_mode = "DIRECT"
  direction = "asc"
  domain = ["string"]
  integration_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  order = "domain"
  search = "search"
  status = "PENDING"
}
```

## Responses

### 200

List of domains.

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
```

- `errors` (`email_security_list_domains.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_list_domains.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_list_domains.response.200.errors.message`; string, required)
  - `documentation_url` (`email_security_list_domains.response.200.errors.documentation_url`; string, optional)
  - `source` (`email_security_list_domains.response.200.errors.source`; object, optional)
    - `pointer` (`email_security_list_domains.response.200.errors.source.pointer`; string, optional)
- `messages` (`email_security_list_domains.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_list_domains.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_list_domains.response.200.messages.message`; string, required)
  - `documentation_url` (`email_security_list_domains.response.200.messages.documentation_url`; string, optional)
  - `source` (`email_security_list_domains.response.200.messages.source`; object, optional)
    - `pointer` (`email_security_list_domains.response.200.messages.source.pointer`; string, optional)
- `success` (`email_security_list_domains.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`email_security_list_domains.response.200.result_info`; object, optional)
  - `count` (`email_security_list_domains.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`email_security_list_domains.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`email_security_list_domains.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`email_security_list_domains.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
- `result` (`email_security_list_domains.response.200.result`; array of object, optional)
  - `allowed_delivery_modes` (`email_security_list_domains.response.200.result.allowed_delivery_modes`; array of string, optional)
    - one of `"DIRECT"`, `"BCC"`, `"JOURNAL"`, `"API"`, `"RETRO_SCAN"`
  - `authorization` (`email_security_list_domains.response.200.result.authorization`; object, optional, nullable)
    - `authorized` (`email_security_list_domains.response.200.result.authorization.authorized`; boolean, required)
    - `timestamp` (`email_security_list_domains.response.200.result.authorization.timestamp`; string, required)
      - format: `date-time`
    - `status_message` (`email_security_list_domains.response.200.result.authorization.status_message`; string, optional, nullable)
  - `created_at` (`email_security_list_domains.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `dmarc_status` (`email_security_list_domains.response.200.result.dmarc_status`; string, optional, nullable)
    - one of `"none"`, `"good"`, `"invalid"`, `null`
  - `domain` (`email_security_list_domains.response.200.result.domain`; string, optional)
    - example: `"example.com"`
  - `drop_dispositions` (`email_security_list_domains.response.200.result.drop_dispositions`; array of string, optional)
    - one of `"MALICIOUS"`, `"MALICIOUS-BEC"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"ENCRYPTED"`, `"EXTERNAL"`, `"UNKNOWN"`, `"NONE"`
  - `emails_processed` (`email_security_list_domains.response.200.result.emails_processed`; object, optional, nullable)
    - `timestamp` (`email_security_list_domains.response.200.result.emails_processed.timestamp`; string, required)
      - format: `date-time`
    - `total_emails_processed` (`email_security_list_domains.response.200.result.emails_processed.total_emails_processed`; integer, required)
      - minimum: `0`
    - `total_emails_processed_previous` (`email_security_list_domains.response.200.result.emails_processed.total_emails_processed_previous`; integer, required)
      - minimum: `0`
  - `folder` (`email_security_list_domains.response.200.result.folder`; string, optional, nullable) — The mailbox folder to scan, for API-scanning domains.
    - one of `"AllItems"`, `"Inbox"`, `null`
  - `id` (`email_security_list_domains.response.200.result.id`; string, optional) — Domain identifier.
    - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `inbox_provider` (`email_security_list_domains.response.200.result.inbox_provider`; string, optional, nullable)
    - one of `"Microsoft"`, `"Google"`, `null`
  - `integration_id` (`email_security_list_domains.response.200.result.integration_id`; string, optional, nullable)
    - format: `uuid`
  - `ip_restrictions` (`email_security_list_domains.response.200.result.ip_restrictions`; array of string, optional)
    - example: `["192.0.2.0/24","2001:db8::/32"]`
  - `last_modified` (`email_security_list_domains.response.200.result.last_modified`; string, optional, deprecated) — Deprecated, use `modified_at` instead. End of life: November 1, 2026.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `lookback_hops` (`email_security_list_domains.response.200.result.lookback_hops`; integer, optional)
  - `modified_at` (`email_security_list_domains.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `o365_tenant_id` (`email_security_list_domains.response.200.result.o365_tenant_id`; string, optional, nullable)
  - `regions` (`email_security_list_domains.response.200.result.regions`; array of string, optional)
    - one of `"GLOBAL"`, `"AU"`, `"DE"`, `"IN"`, `"US"`
  - `require_tls_inbound` (`email_security_list_domains.response.200.result.require_tls_inbound`; boolean, optional, nullable)
  - `require_tls_outbound` (`email_security_list_domains.response.200.result.require_tls_outbound`; boolean, optional, nullable)
  - `spf_status` (`email_security_list_domains.response.200.result.spf_status`; string, optional, nullable)
    - one of `"none"`, `"good"`, `"neutral"`, `"open"`, `"invalid"`, `null`
  - `status` (`email_security_list_domains.response.200.result.status`; string, optional, nullable)
    - one of `"PENDING"`, `"ACTIVE"`, `"FAILED"`, `"TIMEOUT"`, `null`
  - `transport` (`email_security_list_domains.response.200.result.transport`; string, optional)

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

- `errors` (`email_security_list_domains.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_list_domains.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_list_domains.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_list_domains.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/domains/methods/list/index.md
