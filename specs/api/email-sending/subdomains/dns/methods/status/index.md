---
title: "Get sending subdomain DNS status"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get sending subdomain DNS status

Path: API Reference › Email Sending › Subdomains › DNS

`GET /zones/{zone_id}/email/sending/subdomains/{subdomain_id}/dns/status`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/email/sending/subdomains/{subdomain_id}/dns/status`

Returns the desired DNS records for a sending subdomain along with a live diff against actual DNS state. Use this to detect missing, unlocked, foreign, or multi-record conflicts before deciding whether to call the fix endpoint. For wildcard sending rows, each call also rechecks the governing organizational-domain DMARC policy and reports policy drift that DNS Fix cannot repair.

Accepted token permissions (at least one required): `Email Sending Write`, `Email Sending Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `subdomain_id` (`email-sending-subdomains-get-sending-subdomain-dns-status.path.subdomain_id`; string, required) — Sending subdomain identifier.
  - maxLength: `32` · example: `"aabbccdd11223344aabbccdd11223344"`
- `zone_id` (`email-sending-subdomains-get-sending-subdomain-dns-status.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf email-sending subdomains dns status <subdomain-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/email/sending/subdomains/$SUBDOMAIN_ID/dns/status \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get sending subdomain DNS status response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "errors": [
      {
        "code": "dkim.conflict",
        "conflicting_subdomain": "*.example.com",
        "existing": {
          "content": "route1.mx.cloudflare.net",
          "name": "example.com",
          "priority": 12,
          "ttl": 1,
          "type": "NS"
        },
        "missing": {
          "content": "route1.mx.cloudflare.net",
          "name": "example.com",
          "priority": 12,
          "ttl": 1,
          "type": "NS"
        },
        "multiple": [
          {
            "content": "route1.mx.cloudflare.net",
            "name": "example.com",
            "priority": 12,
            "ttl": 1,
            "type": "NS"
          }
        ]
      }
    ],
    "records": [
      {
        "content": "route1.mx.cloudflare.net",
        "name": "example.com",
        "priority": 12,
        "ttl": 1,
        "type": "NS"
      }
    ],
    "status": "ready"
  }
}
```

- `errors` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.errors.message`; string, required)
  - `documentation_url` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.errors.source`; object, optional)
    - `pointer` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.messages.message`; string, required)
  - `documentation_url` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.messages.source`; object, optional)
    - `pointer` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.messages.source.pointer`; string, optional)
- `success` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result`; object, optional)
  - `errors` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors`; array of object, optional) — DNS issues detected against the current zone state.
    - `code` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.code`; string, required) — Error code identifying the type of issue. `dkim.conflict` is reported whenever 2+ TXT records exist at the DKIM selector, even if one matches the canonical Cloudflare content — multi-record DKIM can permerror at recipient verification regardless of which entry is correct. `domainkey.delegated` indicates that `_domainkey.<subdomain>` has NS records in the Cloudflare zone, creating a zone cut that shadows the DKIM TXT record we publish; the customer must remove the NS delegation for DKIM to verify. `dmarc.incompatible` indicates that a wildcard sending row no longer satisfies its DMARC safety requirements, such as relaxed alignment, a valid governing policy, and the organizational-domain constraint. The customer must correct the zone or policy configuration manually; DNS Fix cannot resolve this error. `sending_subdomain.conflict` is reported by preview when an enabled explicit or wildcard sending row would give some senders a different signing identity.
      - one of `"mx.missing"`, `"mx.foreign"`, `"spf.missing"`, `"spf.foreign"`, `"spf.multiple"`, `"dkim.missing"`, `"dkim.conflict"`, `"dmarc.missing"`, `"dmarc.multiple"`, `"dmarc.incompatible"`, `"domainkey.delegated"`, `"sending_subdomain.conflict"` · example: `"dkim.conflict"`
    - `conflicting_subdomain` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.conflicting_subdomain`; string, optional) — The enabled sending-subdomain row that conflicts with the requested name.
      - example: `"*.example.com"`
    - `existing` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.existing`; object, optional) — The conflicting DNS record found in the zone.
      - `content` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.existing.content`; string, optional) — DNS record content.
        - example: `"route1.mx.cloudflare.net"`
      - `name` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.existing.name`; string, optional) — DNS record name (or @ for the zone apex).
        - maxLength: `255` · example: `"example.com"`
      - `priority` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.existing.priority`; number, optional) — Required for MX, SRV and URI records. Unused by other record types. Records with lower priorities are preferred.
        - maximum: `65535` · minimum: `0` · example: `12`
      - `ttl` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.existing.ttl`; any of, optional) — Time to live, in seconds, of the DNS record. Must be between 60 and 86400, or 1 for 'automatic'.
        - example: `1`
        - any of the following:
          - `number`
          - `number`: one of `1`
      - `type` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.existing.type`; string, optional) — DNS record type.
        - one of `"A"`, `"AAAA"`, `"CNAME"`, `"HTTPS"`, `"TXT"`, `"SRV"`, `"LOC"`, `"MX"`, `"NS"`, `"CERT"`, `"DNSKEY"`, `"DS"`, `"NAPTR"`, `"SMIMEA"`, `"SSHFP"`, `"SVCB"`, `"TLSA"`, `"URI"` · example: `"NS"`
    - `missing` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.missing`; object, optional) — The DNS record that must be added to resolve this error.
      - `content` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.missing.content`; string, optional) — DNS record content.
        - example: `"route1.mx.cloudflare.net"`
      - `name` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.missing.name`; string, optional) — DNS record name (or @ for the zone apex).
        - maxLength: `255` · example: `"example.com"`
      - `priority` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.missing.priority`; number, optional) — Required for MX, SRV and URI records. Unused by other record types. Records with lower priorities are preferred.
        - maximum: `65535` · minimum: `0` · example: `12`
      - `ttl` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.missing.ttl`; any of, optional) — Time to live, in seconds, of the DNS record. Must be between 60 and 86400, or 1 for 'automatic'.
        - example: `1`
        - any of the following:
          - `number`
          - `number`: one of `1`
      - `type` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.missing.type`; string, optional) — DNS record type.
        - one of `"A"`, `"AAAA"`, `"CNAME"`, `"HTTPS"`, `"TXT"`, `"SRV"`, `"LOC"`, `"MX"`, `"NS"`, `"CERT"`, `"DNSKEY"`, `"DS"`, `"NAPTR"`, `"SMIMEA"`, `"SSHFP"`, `"SVCB"`, `"TLSA"`, `"URI"` · example: `"NS"`
    - `multiple` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.multiple`; array of object, optional) — Multiple conflicting DNS records found, for example more than one SPF or DMARC TXT record.
      - `content` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.multiple.content`; string, optional) — DNS record content.
        - example: `"route1.mx.cloudflare.net"`
      - `name` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.multiple.name`; string, optional) — DNS record name (or @ for the zone apex).
        - maxLength: `255` · example: `"example.com"`
      - `priority` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.multiple.priority`; number, optional) — Required for MX, SRV and URI records. Unused by other record types. Records with lower priorities are preferred.
        - maximum: `65535` · minimum: `0` · example: `12`
      - `ttl` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.multiple.ttl`; any of, optional) — Time to live, in seconds, of the DNS record. Must be between 60 and 86400, or 1 for 'automatic'.
        - example: `1`
        - any of the following:
          - `number`
          - `number`: one of `1`
      - `type` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.errors.multiple.type`; string, optional) — DNS record type.
        - one of `"A"`, `"AAAA"`, `"CNAME"`, `"HTTPS"`, `"TXT"`, `"SRV"`, `"LOC"`, `"MX"`, `"NS"`, `"CERT"`, `"DNSKEY"`, `"DS"`, `"NAPTR"`, `"SMIMEA"`, `"SSHFP"`, `"SVCB"`, `"TLSA"`, `"URI"` · example: `"NS"`
  - `records` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.records`; array of object, optional) — Desired DNS records for the subdomain.
    - `content` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.records.content`; string, optional) — DNS record content.
      - example: `"route1.mx.cloudflare.net"`
    - `name` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.records.name`; string, optional) — DNS record name (or @ for the zone apex).
      - maxLength: `255` · example: `"example.com"`
    - `priority` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.records.priority`; number, optional) — Required for MX, SRV and URI records. Unused by other record types. Records with lower priorities are preferred.
      - maximum: `65535` · minimum: `0` · example: `12`
    - `ttl` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.records.ttl`; any of, optional) — Time to live, in seconds, of the DNS record. Must be between 60 and 86400, or 1 for 'automatic'.
      - example: `1`
      - any of the following:
        - `number`
        - `number`: one of `1`
    - `type` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.records.type`; string, optional) — DNS record type.
      - one of `"A"`, `"AAAA"`, `"CNAME"`, `"HTTPS"`, `"TXT"`, `"SRV"`, `"LOC"`, `"MX"`, `"NS"`, `"CERT"`, `"DNSKEY"`, `"DS"`, `"NAPTR"`, `"SMIMEA"`, `"SSHFP"`, `"SVCB"`, `"TLSA"`, `"URI"` · example: `"NS"`
  - `status` (`email-sending-subdomains-get-sending-subdomain-dns-status.response.200.result.status`; string, optional) — Aggregated DNS state for the subdomain. `unlocked` means desired records exist with correct content but at least one has had its email_routing/read_only lock cleared.
    - one of `"ready"`, `"unconfigured"`, `"unlocked"`, `"misconfigured"`

### 400

Error 2028: subdomain_id is not a valid UUID.

### 404

Error 2033: sending subdomain not found.


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/subdomains/dns/methods/status/index.md
