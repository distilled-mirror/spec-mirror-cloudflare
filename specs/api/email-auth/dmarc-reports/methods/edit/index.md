---
title: "Configure DMARC Reports"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Configure DMARC Reports

Path: API Reference › Email Auth › DMARC Reports

`PATCH /zones/{zone_id}/email/auth/dmarc-reports`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/email/auth/dmarc-reports`

Updates the DMARC report configuration for a zone.
At least one of `enabled` or `skip_wizard` must be provided.
When enabling, the handler will ensure the DMARC RUA record exists in DNS.

Accepted token permissions (at least one required): `Email Security DMARC Reports Write`, `Zone Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`configure_dmarc_reports.path.zone_id`; string, required) — Zone identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `enabled` (`configure_dmarc_reports.enabled`; boolean, optional, nullable) — Enable or disable DMARC reports for this zone
  - example: `true`
- `skip_wizard` (`configure_dmarc_reports.skip_wizard`; boolean, optional, nullable) — Skip the DMARC setup wizard
  - example: `false`

## Example request

```json
{
  "enabled": true,
  "skip_wizard": false
}
```

## Code samples

### cf CLI

```cf
cf email-auth dmarc-reports edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/email/auth/dmarc-reports \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true,"skip_wizard":false}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailAuth.dmarcReports.edit({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.zone_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.email_auth.dmarc_reports.edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.zone_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/email_auth"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.EmailAuth.DMARCReports.Edit(context.TODO(), email_auth.DMARCReportEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ZoneID)
}

```

## Responses

### 200

DMARC report configuration updated successfully

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "approved_sources": [
      {
        "created": "2024-01-15T10:30:00.12345Z",
        "created_at": "2024-01-15T10:30:00.12345Z",
        "domain": "sendgrid.net",
        "ips": [
          "192.168.1.1",
          "10.0.0.1"
        ],
        "modified": "2024-01-15T11:45:00.12345Z",
        "modified_at": "2024-01-15T11:45:00.12345Z",
        "name": "SendGrid",
        "slug": "sendgrid-net",
        "tag": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
      }
    ],
    "created": "2024-01-15T10:30:00.12345Z",
    "created_at": "2024-01-15T10:30:00.12345Z",
    "enabled": true,
    "modified": "2024-01-15T11:45:00.12345Z",
    "modified_at": "2024-01-15T11:45:00.12345Z",
    "records": {
      "bimi_records": [
        {
          "content": "v=DMARC1; p=none; rua=mailto:rua@dmarc-reports.cloudflare.net",
          "id": "e5bb46707a802688812d5d1c9f7977d4",
          "name": "_dmarc.example.com",
          "resolved": [
            "v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"
          ],
          "ttl": 300,
          "type": "TXT"
        }
      ],
      "cname_dkim_records": [
        {
          "content": "v=DMARC1; p=none; rua=mailto:rua@dmarc-reports.cloudflare.net",
          "id": "e5bb46707a802688812d5d1c9f7977d4",
          "name": "_dmarc.example.com",
          "resolved": [
            "v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"
          ],
          "ttl": 300,
          "type": "TXT"
        }
      ],
      "cname_dmarc_records": [
        {
          "content": "v=DMARC1; p=none; rua=mailto:rua@dmarc-reports.cloudflare.net",
          "id": "e5bb46707a802688812d5d1c9f7977d4",
          "name": "_dmarc.example.com",
          "resolved": [
            "v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"
          ],
          "ttl": 300,
          "type": "TXT"
        }
      ],
      "cname_spf_records": [
        {
          "content": "v=DMARC1; p=none; rua=mailto:rua@dmarc-reports.cloudflare.net",
          "id": "e5bb46707a802688812d5d1c9f7977d4",
          "name": "_dmarc.example.com",
          "resolved": [
            "v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"
          ],
          "ttl": 300,
          "type": "TXT"
        }
      ],
      "dkim_records": [
        {
          "content": "v=DMARC1; p=none; rua=mailto:rua@dmarc-reports.cloudflare.net",
          "id": "e5bb46707a802688812d5d1c9f7977d4",
          "name": "_dmarc.example.com",
          "resolved": [
            "v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"
          ],
          "ttl": 300,
          "type": "TXT"
        }
      ],
      "dmarc_records": [
        {
          "content": "v=DMARC1; p=none; rua=mailto:rua@dmarc-reports.cloudflare.net",
          "id": "e5bb46707a802688812d5d1c9f7977d4",
          "name": "_dmarc.example.com",
          "resolved": [
            "v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"
          ],
          "ttl": 300,
          "type": "TXT"
        }
      ],
      "resolved_dmarc_records": [
        {
          "content": "v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net",
          "name": "_dmarc.example.com"
        }
      ],
      "spf_records": [
        {
          "content": "v=DMARC1; p=none; rua=mailto:rua@dmarc-reports.cloudflare.net",
          "id": "e5bb46707a802688812d5d1c9f7977d4",
          "name": "_dmarc.example.com",
          "resolved": [
            "v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"
          ],
          "ttl": 300,
          "type": "TXT"
        }
      ]
    },
    "rua_prefix": "9233c80fc89f43e3a7b749605f651868",
    "skip_wizard": false,
    "status": "missing-dmarc-report",
    "tag": "023e105f4ecef8ad9ca31a8372d0c353",
    "zone_id": "023e105f4ecef8ad9ca31a8372d0c353"
  }
}
```

- `errors` (`configure_dmarc_reports.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`configure_dmarc_reports.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`configure_dmarc_reports.response.200.errors.message`; string, required)
  - `documentation_url` (`configure_dmarc_reports.response.200.errors.documentation_url`; string, optional)
  - `source` (`configure_dmarc_reports.response.200.errors.source`; object, optional)
    - `pointer` (`configure_dmarc_reports.response.200.errors.source.pointer`; string, optional)
- `messages` (`configure_dmarc_reports.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`configure_dmarc_reports.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`configure_dmarc_reports.response.200.messages.message`; string, required)
  - `documentation_url` (`configure_dmarc_reports.response.200.messages.documentation_url`; string, optional)
  - `source` (`configure_dmarc_reports.response.200.messages.source`; object, optional)
    - `pointer` (`configure_dmarc_reports.response.200.messages.source.pointer`; string, optional)
- `success` (`configure_dmarc_reports.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`configure_dmarc_reports.response.200.result`; object, optional) — Response for GET/PATCH /dmarc-reports
  - `approved_sources` (`configure_dmarc_reports.response.200.result.approved_sources`; array of object, optional) — List of approved sending sources (omitted when empty)
    - `created` (`configure_dmarc_reports.response.200.result.approved_sources.created`; string, optional, deprecated) — Deprecated, use created_at
      - format: `date-time` · example: `"2024-01-15T10:30:00.12345Z"`
    - `created_at` (`configure_dmarc_reports.response.200.result.approved_sources.created_at`; string, optional) — Creation timestamp
      - format: `date-time` · example: `"2024-01-15T10:30:00.12345Z"`
    - `domain` (`configure_dmarc_reports.response.200.result.approved_sources.domain`; string, optional) — The source domain
      - example: `"sendgrid.net"`
    - `ips` (`configure_dmarc_reports.response.200.result.approved_sources.ips`; array of string, optional) — Resolved IP addresses from SPF
      - example: `["192.168.1.1","10.0.0.1"]`
    - `modified` (`configure_dmarc_reports.response.200.result.approved_sources.modified`; string, optional, deprecated) — Deprecated, use modified_at
      - format: `date-time` · example: `"2024-01-15T11:45:00.12345Z"`
    - `modified_at` (`configure_dmarc_reports.response.200.result.approved_sources.modified_at`; string, optional) — Last modification timestamp
      - format: `date-time` · example: `"2024-01-15T11:45:00.12345Z"`
    - `name` (`configure_dmarc_reports.response.200.result.approved_sources.name`; string, optional) — Source name (typically same as domain)
      - example: `"SendGrid"`
    - `slug` (`configure_dmarc_reports.response.200.result.approved_sources.slug`; string, optional) — URL-friendly identifier
      - example: `"sendgrid-net"`
    - `tag` (`configure_dmarc_reports.response.200.result.approved_sources.tag`; string, optional) — Source UUID
      - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `created` (`configure_dmarc_reports.response.200.result.created`; string, optional, deprecated) — Deprecated, use created_at
    - format: `date-time` · example: `"2024-01-15T10:30:00.12345Z"`
  - `created_at` (`configure_dmarc_reports.response.200.result.created_at`; string, optional) — Creation timestamp
    - format: `date-time` · example: `"2024-01-15T10:30:00.12345Z"`
  - `enabled` (`configure_dmarc_reports.response.200.result.enabled`; boolean, optional) — Whether DMARC reports are enabled
    - example: `true`
  - `modified` (`configure_dmarc_reports.response.200.result.modified`; string, optional, deprecated) — Deprecated, use modified_at
    - format: `date-time` · example: `"2024-01-15T11:45:00.12345Z"`
  - `modified_at` (`configure_dmarc_reports.response.200.result.modified_at`; string, optional) — Last modification timestamp
    - format: `date-time` · example: `"2024-01-15T11:45:00.12345Z"`
  - `records` (`configure_dmarc_reports.response.200.result.records`; object, optional) — Live DNS records for the zone, grouped by type
    - `bimi_records` (`configure_dmarc_reports.response.200.result.records.bimi_records`; array of object, optional) — BIMI TXT records
      - `content` (`configure_dmarc_reports.response.200.result.records.bimi_records.content`; string, optional) — Record content
        - example: `"v=DMARC1; p=none; rua=mailto:rua@dmarc-reports.cloudflare.net"`
      - `id` (`configure_dmarc_reports.response.200.result.records.bimi_records.id`; string, optional) — DNS record ID
        - example: `"e5bb46707a802688812d5d1c9f7977d4"`
      - `name` (`configure_dmarc_reports.response.200.result.records.bimi_records.name`; string, optional) — DNS record name
        - example: `"_dmarc.example.com"`
      - `resolved` (`configure_dmarc_reports.response.200.result.records.bimi_records.resolved`; array of string, optional, nullable) — For a CNAME record, the TXT content(s) found by following the CNAME chain to its target. An empty array means the chain was resolved but nothing usable was found there; omitted/null means resolution was not attempted for this record (always the case for non-CNAME entries). A CNAME chain that terminates in more than one TXT value at the target yields multiple entries. Populated on entries in cname_dmarc_records, cname_spf_records, and cname_dkim_records.
        - example: `["v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"]`
      - `ttl` (`configure_dmarc_reports.response.200.result.records.bimi_records.ttl`; integer, optional) — Time to live in seconds
        - example: `300`
      - `type` (`configure_dmarc_reports.response.200.result.records.bimi_records.type`; string, optional) — Record type
        - example: `"TXT"`
    - `cname_dkim_records` (`configure_dmarc_reports.response.200.result.records.cname_dkim_records`; array of object, optional) — CNAME records for DKIM selectors. Each selector is resolved independently; when a selector's CNAME resolves to a DKIM TXT record, the API returns that record's content in the `resolved` field of the corresponding entry.
      - `content` (`configure_dmarc_reports.response.200.result.records.cname_dkim_records.content`; string, optional) — Record content
        - example: `"v=DMARC1; p=none; rua=mailto:rua@dmarc-reports.cloudflare.net"`
      - `id` (`configure_dmarc_reports.response.200.result.records.cname_dkim_records.id`; string, optional) — DNS record ID
        - example: `"e5bb46707a802688812d5d1c9f7977d4"`
      - `name` (`configure_dmarc_reports.response.200.result.records.cname_dkim_records.name`; string, optional) — DNS record name
        - example: `"_dmarc.example.com"`
      - `resolved` (`configure_dmarc_reports.response.200.result.records.cname_dkim_records.resolved`; array of string, optional, nullable) — For a CNAME record, the TXT content(s) found by following the CNAME chain to its target. An empty array means the chain was resolved but nothing usable was found there; omitted/null means resolution was not attempted for this record (always the case for non-CNAME entries). A CNAME chain that terminates in more than one TXT value at the target yields multiple entries. Populated on entries in cname_dmarc_records, cname_spf_records, and cname_dkim_records.
        - example: `["v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"]`
      - `ttl` (`configure_dmarc_reports.response.200.result.records.cname_dkim_records.ttl`; integer, optional) — Time to live in seconds
        - example: `300`
      - `type` (`configure_dmarc_reports.response.200.result.records.cname_dkim_records.type`; string, optional) — Record type
        - example: `"TXT"`
    - `cname_dmarc_records` (`configure_dmarc_reports.response.200.result.records.cname_dmarc_records`; array of object, optional) — CNAME records at _dmarc. When such a CNAME resolves to a DMARC TXT record, the API returns that record's content in the `resolved` field of the corresponding entry.
      - `content` (`configure_dmarc_reports.response.200.result.records.cname_dmarc_records.content`; string, optional) — Record content
        - example: `"v=DMARC1; p=none; rua=mailto:rua@dmarc-reports.cloudflare.net"`
      - `id` (`configure_dmarc_reports.response.200.result.records.cname_dmarc_records.id`; string, optional) — DNS record ID
        - example: `"e5bb46707a802688812d5d1c9f7977d4"`
      - `name` (`configure_dmarc_reports.response.200.result.records.cname_dmarc_records.name`; string, optional) — DNS record name
        - example: `"_dmarc.example.com"`
      - `resolved` (`configure_dmarc_reports.response.200.result.records.cname_dmarc_records.resolved`; array of string, optional, nullable) — For a CNAME record, the TXT content(s) found by following the CNAME chain to its target. An empty array means the chain was resolved but nothing usable was found there; omitted/null means resolution was not attempted for this record (always the case for non-CNAME entries). A CNAME chain that terminates in more than one TXT value at the target yields multiple entries. Populated on entries in cname_dmarc_records, cname_spf_records, and cname_dkim_records.
        - example: `["v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"]`
      - `ttl` (`configure_dmarc_reports.response.200.result.records.cname_dmarc_records.ttl`; integer, optional) — Time to live in seconds
        - example: `300`
      - `type` (`configure_dmarc_reports.response.200.result.records.cname_dmarc_records.type`; string, optional) — Record type
        - example: `"TXT"`
    - `cname_spf_records` (`configure_dmarc_reports.response.200.result.records.cname_spf_records`; array of object, optional) — CNAME records at the zone apex. When such a CNAME resolves to an SPF TXT record, the API returns that record's content in the `resolved` field of the corresponding entry.
      - `content` (`configure_dmarc_reports.response.200.result.records.cname_spf_records.content`; string, optional) — Record content
        - example: `"v=DMARC1; p=none; rua=mailto:rua@dmarc-reports.cloudflare.net"`
      - `id` (`configure_dmarc_reports.response.200.result.records.cname_spf_records.id`; string, optional) — DNS record ID
        - example: `"e5bb46707a802688812d5d1c9f7977d4"`
      - `name` (`configure_dmarc_reports.response.200.result.records.cname_spf_records.name`; string, optional) — DNS record name
        - example: `"_dmarc.example.com"`
      - `resolved` (`configure_dmarc_reports.response.200.result.records.cname_spf_records.resolved`; array of string, optional, nullable) — For a CNAME record, the TXT content(s) found by following the CNAME chain to its target. An empty array means the chain was resolved but nothing usable was found there; omitted/null means resolution was not attempted for this record (always the case for non-CNAME entries). A CNAME chain that terminates in more than one TXT value at the target yields multiple entries. Populated on entries in cname_dmarc_records, cname_spf_records, and cname_dkim_records.
        - example: `["v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"]`
      - `ttl` (`configure_dmarc_reports.response.200.result.records.cname_spf_records.ttl`; integer, optional) — Time to live in seconds
        - example: `300`
      - `type` (`configure_dmarc_reports.response.200.result.records.cname_spf_records.type`; string, optional) — Record type
        - example: `"TXT"`
    - `dkim_records` (`configure_dmarc_reports.response.200.result.records.dkim_records`; array of object, optional) — DKIM TXT records
      - `content` (`configure_dmarc_reports.response.200.result.records.dkim_records.content`; string, optional) — Record content
        - example: `"v=DMARC1; p=none; rua=mailto:rua@dmarc-reports.cloudflare.net"`
      - `id` (`configure_dmarc_reports.response.200.result.records.dkim_records.id`; string, optional) — DNS record ID
        - example: `"e5bb46707a802688812d5d1c9f7977d4"`
      - `name` (`configure_dmarc_reports.response.200.result.records.dkim_records.name`; string, optional) — DNS record name
        - example: `"_dmarc.example.com"`
      - `resolved` (`configure_dmarc_reports.response.200.result.records.dkim_records.resolved`; array of string, optional, nullable) — For a CNAME record, the TXT content(s) found by following the CNAME chain to its target. An empty array means the chain was resolved but nothing usable was found there; omitted/null means resolution was not attempted for this record (always the case for non-CNAME entries). A CNAME chain that terminates in more than one TXT value at the target yields multiple entries. Populated on entries in cname_dmarc_records, cname_spf_records, and cname_dkim_records.
        - example: `["v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"]`
      - `ttl` (`configure_dmarc_reports.response.200.result.records.dkim_records.ttl`; integer, optional) — Time to live in seconds
        - example: `300`
      - `type` (`configure_dmarc_reports.response.200.result.records.dkim_records.type`; string, optional) — Record type
        - example: `"TXT"`
    - `dmarc_records` (`configure_dmarc_reports.response.200.result.records.dmarc_records`; array of object, optional) — DMARC TXT records
      - `content` (`configure_dmarc_reports.response.200.result.records.dmarc_records.content`; string, optional) — Record content
        - example: `"v=DMARC1; p=none; rua=mailto:rua@dmarc-reports.cloudflare.net"`
      - `id` (`configure_dmarc_reports.response.200.result.records.dmarc_records.id`; string, optional) — DNS record ID
        - example: `"e5bb46707a802688812d5d1c9f7977d4"`
      - `name` (`configure_dmarc_reports.response.200.result.records.dmarc_records.name`; string, optional) — DNS record name
        - example: `"_dmarc.example.com"`
      - `resolved` (`configure_dmarc_reports.response.200.result.records.dmarc_records.resolved`; array of string, optional, nullable) — For a CNAME record, the TXT content(s) found by following the CNAME chain to its target. An empty array means the chain was resolved but nothing usable was found there; omitted/null means resolution was not attempted for this record (always the case for non-CNAME entries). A CNAME chain that terminates in more than one TXT value at the target yields multiple entries. Populated on entries in cname_dmarc_records, cname_spf_records, and cname_dkim_records.
        - example: `["v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"]`
      - `ttl` (`configure_dmarc_reports.response.200.result.records.dmarc_records.ttl`; integer, optional) — Time to live in seconds
        - example: `300`
      - `type` (`configure_dmarc_reports.response.200.result.records.dmarc_records.type`; string, optional) — Record type
        - example: `"TXT"`
    - `resolved_dmarc_records` (`configure_dmarc_reports.response.200.result.records.resolved_dmarc_records`; array of object, optional, deprecated) — DMARC records that a recursive lookup of _dmarc.{zone} returned. The API populates this only when the zone lacks a DMARC TXT record of its own, which usually means a CNAME delegates DMARC to another zone.
      - `content` (`configure_dmarc_reports.response.200.result.records.resolved_dmarc_records.content`; string, optional) — The TXT record value. The API joins all character-strings into a single string.
        - example: `"v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"`
      - `name` (`configure_dmarc_reports.response.200.result.records.resolved_dmarc_records.name`; string, optional) — The name the API queried.
        - example: `"_dmarc.example.com"`
    - `spf_records` (`configure_dmarc_reports.response.200.result.records.spf_records`; array of object, optional) — SPF TXT records
      - `content` (`configure_dmarc_reports.response.200.result.records.spf_records.content`; string, optional) — Record content
        - example: `"v=DMARC1; p=none; rua=mailto:rua@dmarc-reports.cloudflare.net"`
      - `id` (`configure_dmarc_reports.response.200.result.records.spf_records.id`; string, optional) — DNS record ID
        - example: `"e5bb46707a802688812d5d1c9f7977d4"`
      - `name` (`configure_dmarc_reports.response.200.result.records.spf_records.name`; string, optional) — DNS record name
        - example: `"_dmarc.example.com"`
      - `resolved` (`configure_dmarc_reports.response.200.result.records.spf_records.resolved`; array of string, optional, nullable) — For a CNAME record, the TXT content(s) found by following the CNAME chain to its target. An empty array means the chain was resolved but nothing usable was found there; omitted/null means resolution was not attempted for this record (always the case for non-CNAME entries). A CNAME chain that terminates in more than one TXT value at the target yields multiple entries. Populated on entries in cname_dmarc_records, cname_spf_records, and cname_dkim_records.
        - example: `["v=DMARC1; p=reject; rua=mailto:rua@dmarc-reports.cloudflare.net"]`
      - `ttl` (`configure_dmarc_reports.response.200.result.records.spf_records.ttl`; integer, optional) — Time to live in seconds
        - example: `300`
      - `type` (`configure_dmarc_reports.response.200.result.records.spf_records.type`; string, optional) — Record type
        - example: `"TXT"`
  - `rua_prefix` (`configure_dmarc_reports.response.200.result.rua_prefix`; string, optional) — Prefix for DMARC RUA addresses (32-char hex string)
    - example: `"9233c80fc89f43e3a7b749605f651868"`
  - `skip_wizard` (`configure_dmarc_reports.response.200.result.skip_wizard`; boolean, optional) — Whether to skip the setup wizard
    - example: `false`
  - `status` (`configure_dmarc_reports.response.200.result.status`; string, optional) — DMARC configuration status. The API omits this field when DMARC is correctly configured. If the zone lacks a DMARC TXT record of its own, the API resolves _dmarc.{zone} recursively and evaluates whatever that lookup returns. A CNAME at _dmarc.{zone} that points to a valid DMARC record is therefore healthy; the cname-on-dmarc-record value means the CNAME resolves to no DMARC record at all.
    - one of `"missing-dmarc-report"`, `"multiple-dmarc-reports"`, `"missing-dmarc-rua"`, `"cname-on-dmarc-record"`, `"unauthorized-reporting-domain"`
  - `tag` (`configure_dmarc_reports.response.200.result.tag`; string, optional, deprecated) — Use `zone_id` instead
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `zone_id` (`configure_dmarc_reports.response.200.result.zone_id`; string, optional) — Zone identifier
    - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Client Error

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

- `errors` (`configure_dmarc_reports.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`configure_dmarc_reports.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`configure_dmarc_reports.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`configure_dmarc_reports.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-auth/dmarc-reports/methods/edit/index.md
