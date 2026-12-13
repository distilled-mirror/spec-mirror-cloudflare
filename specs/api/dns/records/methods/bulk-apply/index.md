---
title: "Batch DNS Records"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Batch DNS Records

Path: API Reference › DNS › Records

`POST /zones/{zone_id}/dns_records/batch`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records/batch`

Send a Batch of DNS Record API calls to be executed together.

Notes:
- Although Cloudflare will execute the batched operations in a single database transaction, Cloudflare's distributed KV store must treat each record change as a single key-value pair. This means that the propagation of changes is not atomic. See [the documentation](https://developers.cloudflare.com/dns/manage-dns-records/how-to/batch-record-changes/ "Batch DNS records") for more information.
- The operations you specify within the /batch request body are always executed in the following order:

    - Deletes
    - Patches
    - Puts
    - Posts

Accepted token permissions (at least one required): `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`dns-records-for-a-zone-batch-dns-records.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `include_shadow_metadata` (`dns-records-for-a-zone-batch-dns-records.query.include_shadow_metadata`; boolean, optional) — Whether to include shadow metadata in the `meta` field of each record in the response. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
  - default: `false` · example: `true`

## Request body

_Required._

- `deletes` (`dns-records-for-a-zone-batch-dns-records.deletes`; array of object, optional)
  - `id` (`dns-records-for-a-zone-batch-dns-records.deletes.id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `patches` (`dns-records-for-a-zone-batch-dns-records.patches`; array of dns-records\_dns-record-batch-patch, optional)
  - `id` (`dns-records-for-a-zone-batch-dns-records.patches.id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - and any of the following:
    - `dns-records_dns-record-without-data`
      - every option has:
        - `comment` (`<option>.comment`; string, optional) — Comments or notes about the DNS record. This field has no effect on DNS responses.
          - example: `"Domain verification record"`
        - `name` (`<option>.name`; string, optional) — Complete DNS record name, including the zone name, in Punycode.
          - maxLength: `255` · minLength: `1` · example: `"example.com"`
        - `proxied` (`<option>.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
          - default: `false` · example: `true`
        - `tags` (`<option>.tags`; array of string, optional) — Custom tags for the DNS record. This field has no effect on DNS responses.
          - default: `[]`
        - `ttl` (`<option>.ttl`; dns-records\_ttl, optional) — Time To Live (TTL) of the DNS record in seconds. Setting to 1 means 'automatic'. Value must be between 60 and 86400, with the minimum reduced to 30 for Enterprise zones.
          - default: `1` · example: `3600`
          - any of the following:
            - `number`
            - `number`: one of `1`
      - one of the following, each adding:
        - `dns-records_ARecord`
          - `settings` (`dns-records_ARecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_ARecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_ARecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_ARecord.content`; string, optional) — A valid IPv4 address.
            - format: `ipv4` · example: `"198.51.100.4"`
          - `private_routing` (`dns-records_ARecord.private_routing`; boolean, optional) — Enables private network routing to the origin.
            - default: `false` · example: `true`
          - `type` (`dns-records_ARecord.type`; string, optional) — Record type.
            - one of `"A"` · example: `"A"`
        - `dns-records_AAAARecord`
          - `settings` (`dns-records_AAAARecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_AAAARecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_AAAARecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_AAAARecord.content`; string, optional) — A valid IPv6 address.
            - format: `ipv6` · example: `"2400:cb00:2049::1"`
          - `private_routing` (`dns-records_AAAARecord.private_routing`; boolean, optional) — Enables private network routing to the origin.
            - default: `false` · example: `true`
          - `type` (`dns-records_AAAARecord.type`; string, optional) — Record type.
            - one of `"AAAA"` · example: `"AAAA"`
        - `dns-records_CNAMERecord`
          - `settings` (`dns-records_CNAMERecord.settings`; object, optional)
            - `flatten_cname` (`dns-records_CNAMERecord.settings.flatten_cname`; boolean, optional) — If enabled, causes the CNAME record to be resolved externally and the resulting address records (e.g., A and AAAA) to be returned instead of the CNAME record itself. This setting is unavailable for proxied records, since they are always flattened.
              - default: `false` · example: `true`
          - `content` (`dns-records_CNAMERecord.content`; string, optional) — A valid hostname. Must not match the record's name.
          - `type` (`dns-records_CNAMERecord.type`; string, optional) — Record type.
            - one of `"CNAME"` · example: `"CNAME"`
        - `dns-records_MXRecord`
          - `settings` (`dns-records_MXRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_MXRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_MXRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_MXRecord.content`; string, optional) — A valid mail server hostname.
            - format: `hostname` · example: `"mx.example.com"`
          - `priority` (`dns-records_MXRecord.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
            - maximum: `65535` · minimum: `0` · example: `10`
          - `type` (`dns-records_MXRecord.type`; string, optional) — Record type.
            - one of `"MX"` · example: `"MX"`
        - `dns-records_NSRecord`
          - `settings` (`dns-records_NSRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_NSRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_NSRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_NSRecord.content`; string, optional) — A valid name server host name.
            - example: `"ns1.example.com"`
          - `type` (`dns-records_NSRecord.type`; string, optional) — Record type.
            - one of `"NS"` · example: `"NS"`
        - `dns-records_OPENPGPKEYRecord`
          - `settings` (`dns-records_OPENPGPKEYRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_OPENPGPKEYRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_OPENPGPKEYRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_OPENPGPKEYRecord.content`; string, optional) — A single Base64-encoded OpenPGP Transferable Public Key (RFC 4880 Section 11.1)
          - `type` (`dns-records_OPENPGPKEYRecord.type`; string, optional) — Record type.
            - one of `"OPENPGPKEY"` · example: `"OPENPGPKEY"`
        - `dns-records_PTRRecord`
          - `settings` (`dns-records_PTRRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_PTRRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_PTRRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_PTRRecord.content`; string, optional) — Domain name pointing to the address.
            - example: `"example.com"`
          - `type` (`dns-records_PTRRecord.type`; string, optional) — Record type.
            - one of `"PTR"` · example: `"PTR"`
        - `dns-records_TXTRecord`
          - `settings` (`dns-records_TXTRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_TXTRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_TXTRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_TXTRecord.content`; string, optional) — Text content for the record. The content must consist of quoted "character strings" (RFC 1035), each with a length of up to 255 bytes. Strings exceeding this allowed maximum length are automatically split. Learn more at <https://www.cloudflare.com/learning/dns/dns-records/dns-txt-record/>.
            - example: `"\"v=spf1 include:example.com -all\""`
          - `type` (`dns-records_TXTRecord.type`; string, optional) — Record type.
            - one of `"TXT"` · example: `"TXT"`
    - `dns-records_dns-record-with-data`
      - every option has:
        - `comment` (`<option>.comment`; string, optional) — Comments or notes about the DNS record. This field has no effect on DNS responses.
          - example: `"Domain verification record"`
        - `name` (`<option>.name`; string, optional) — Complete DNS record name, including the zone name, in Punycode.
          - maxLength: `255` · minLength: `1` · example: `"example.com"`
        - `proxied` (`<option>.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
          - default: `false` · example: `true`
        - `settings` (`<option>.settings`; object, optional) — Settings for the DNS record.
          - `ipv4_only` (`<option>.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
            - default: `false` · example: `true`
          - `ipv6_only` (`<option>.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
            - default: `false` · example: `true`
        - `tags` (`<option>.tags`; array of string, optional) — Custom tags for the DNS record. This field has no effect on DNS responses.
          - default: `[]`
        - `ttl` (`<option>.ttl`; dns-records\_ttl, optional) — Time To Live (TTL) of the DNS record in seconds. Setting to 1 means 'automatic'. Value must be between 60 and 86400, with the minimum reduced to 30 for Enterprise zones.
          - default: `1` · example: `3600`
          - any of the following:
            - `number`
            - `number`: one of `1`
      - one of the following, each adding:
        - `dns-records_CAARecord`
          - `content` (`dns-records_CAARecord.content`; string, optional) — Formatted CAA content. See 'data' to set CAA properties.
          - `data` (`dns-records_CAARecord.data`; object, optional) — Components of a CAA record.
            - `flags` (`dns-records_CAARecord.data.flags`; number, optional) — Flags for the CAA record.
              - maximum: `255` · minimum: `0` · example: `1`
            - `tag` (`dns-records_CAARecord.data.tag`; string, optional) — Name of the property controlled by this record (e.g.: issue, issuewild, iodef).
              - example: `"issue"`
            - `value` (`dns-records_CAARecord.data.value`; string, optional) — Value of the record. This field's semantics depend on the chosen tag.
          - `type` (`dns-records_CAARecord.type`; string, optional) — Record type.
            - one of `"CAA"` · example: `"CAA"`
        - `dns-records_CERTRecord`
          - `content` (`dns-records_CERTRecord.content`; string, optional) — Formatted CERT content. See 'data' to set CERT properties.
          - `data` (`dns-records_CERTRecord.data`; object, optional) — Components of a CERT record.
            - `algorithm` (`dns-records_CERTRecord.data.algorithm`; number, optional) — Algorithm.
              - maximum: `255` · minimum: `0` · example: `8`
            - `certificate` (`dns-records_CERTRecord.data.certificate`; string, optional) — Certificate.
            - `key_tag` (`dns-records_CERTRecord.data.key_tag`; number, optional) — Key Tag.
              - maximum: `65535` · minimum: `0` · example: `1`
            - `type` (`dns-records_CERTRecord.data.type`; number, optional) — Type.
              - maximum: `65535` · minimum: `0` · example: `9`
          - `type` (`dns-records_CERTRecord.type`; string, optional) — Record type.
            - one of `"CERT"` · example: `"CERT"`
        - `dns-records_DNSKEYRecord`
          - `content` (`dns-records_DNSKEYRecord.content`; string, optional) — Formatted DNSKEY content. See 'data' to set DNSKEY properties.
          - `data` (`dns-records_DNSKEYRecord.data`; object, optional) — Components of a DNSKEY record.
            - `algorithm` (`dns-records_DNSKEYRecord.data.algorithm`; number, optional) — Algorithm.
              - maximum: `255` · minimum: `0` · example: `5`
            - `flags` (`dns-records_DNSKEYRecord.data.flags`; number, optional) — Flags.
              - maximum: `65535` · minimum: `0` · example: `1`
            - `protocol` (`dns-records_DNSKEYRecord.data.protocol`; number, optional) — Protocol.
              - maximum: `255` · minimum: `0` · example: `3`
            - `public_key` (`dns-records_DNSKEYRecord.data.public_key`; string, optional) — Public Key.
          - `type` (`dns-records_DNSKEYRecord.type`; string, optional) — Record type.
            - one of `"DNSKEY"` · example: `"DNSKEY"`
        - `dns-records_DSRecord`
          - `content` (`dns-records_DSRecord.content`; string, optional) — Formatted DS content. See 'data' to set DS properties.
          - `data` (`dns-records_DSRecord.data`; object, optional) — Components of a DS record.
            - `algorithm` (`dns-records_DSRecord.data.algorithm`; number, optional) — Algorithm.
              - maximum: `255` · minimum: `0` · example: `3`
            - `digest` (`dns-records_DSRecord.data.digest`; string, optional) — Digest.
            - `digest_type` (`dns-records_DSRecord.data.digest_type`; number, optional) — Digest Type.
              - maximum: `255` · minimum: `0` · example: `1`
            - `key_tag` (`dns-records_DSRecord.data.key_tag`; number, optional) — Key Tag.
              - maximum: `65535` · minimum: `0` · example: `1`
          - `type` (`dns-records_DSRecord.type`; string, optional) — Record type.
            - one of `"DS"` · example: `"DS"`
        - `dns-records_HTTPSRecord`
          - `content` (`dns-records_HTTPSRecord.content`; string, optional) — Formatted HTTPS content. See 'data' to set HTTPS properties.
          - `data` (`dns-records_HTTPSRecord.data`; object, optional) — Components of a HTTPS record.
            - `priority` (`dns-records_HTTPSRecord.data.priority`; number, optional) — Priority.
              - maximum: `65535` · minimum: `0` · example: `1`
            - `target` (`dns-records_HTTPSRecord.data.target`; string, optional) — Target.
              - example: `"."`
            - `value` (`dns-records_HTTPSRecord.data.value`; string, optional) — Value.
              - example: `"alpn=\"h3,h2\" ipv4hint=\"127.0.0.1\" ipv6hint=\"::1\""`
          - `type` (`dns-records_HTTPSRecord.type`; string, optional) — Record type.
            - one of `"HTTPS"` · example: `"HTTPS"`
        - `dns-records_LOCRecord`
          - `content` (`dns-records_LOCRecord.content`; string, optional) — Formatted LOC content. See 'data' to set LOC properties.
            - example: `"IN LOC 37 46 46 N 122 23 35 W 0m 100m 0m 0m"`
          - `data` (`dns-records_LOCRecord.data`; object, optional) — Components of a LOC record.
            - `altitude` (`dns-records_LOCRecord.data.altitude`; number, optional) — Altitude of location in meters.
              - maximum: `42849672.95` · minimum: `-100000` · example: `0`
            - `lat_degrees` (`dns-records_LOCRecord.data.lat_degrees`; number, optional) — Degrees of latitude.
              - maximum: `90` · minimum: `0` · example: `37`
            - `lat_direction` (`dns-records_LOCRecord.data.lat_direction`; string, optional) — Latitude direction.
              - one of `"N"`, `"S"` · example: `"N"`
            - `lat_minutes` (`dns-records_LOCRecord.data.lat_minutes`; number, optional) — Minutes of latitude.
              - maximum: `59` · minimum: `0` · example: `46`
            - `lat_seconds` (`dns-records_LOCRecord.data.lat_seconds`; number, optional) — Seconds of latitude.
              - maximum: `59.999` · minimum: `0` · example: `46`
            - `long_degrees` (`dns-records_LOCRecord.data.long_degrees`; number, optional) — Degrees of longitude.
              - maximum: `180` · minimum: `0` · example: `122`
            - `long_direction` (`dns-records_LOCRecord.data.long_direction`; string, optional) — Longitude direction.
              - one of `"E"`, `"W"` · example: `"W"`
            - `long_minutes` (`dns-records_LOCRecord.data.long_minutes`; number, optional) — Minutes of longitude.
              - maximum: `59` · minimum: `0` · example: `23`
            - `long_seconds` (`dns-records_LOCRecord.data.long_seconds`; number, optional) — Seconds of longitude.
              - maximum: `59.999` · minimum: `0` · example: `35`
            - `precision_horz` (`dns-records_LOCRecord.data.precision_horz`; number, optional) — Horizontal precision of location.
              - maximum: `90000000` · minimum: `0` · example: `0`
            - `precision_vert` (`dns-records_LOCRecord.data.precision_vert`; number, optional) — Vertical precision of location.
              - maximum: `90000000` · minimum: `0` · example: `0`
            - `size` (`dns-records_LOCRecord.data.size`; number, optional) — Size of location in meters.
              - maximum: `90000000` · minimum: `0` · example: `100`
          - `type` (`dns-records_LOCRecord.type`; string, optional) — Record type.
            - one of `"LOC"` · example: `"LOC"`
        - `dns-records_NAPTRRecord`
          - `content` (`dns-records_NAPTRRecord.content`; string, optional) — Formatted NAPTR content. See 'data' to set NAPTR properties.
          - `data` (`dns-records_NAPTRRecord.data`; object, optional) — Components of a NAPTR record.
            - `flags` (`dns-records_NAPTRRecord.data.flags`; string, optional) — Flags.
            - `order` (`dns-records_NAPTRRecord.data.order`; number, optional) — Order.
              - maximum: `65535` · minimum: `0` · example: `100`
            - `preference` (`dns-records_NAPTRRecord.data.preference`; number, optional) — Preference.
              - maximum: `65535` · minimum: `0` · example: `10`
            - `regex` (`dns-records_NAPTRRecord.data.regex`; string, optional) — Regex.
            - `replacement` (`dns-records_NAPTRRecord.data.replacement`; string, optional) — Replacement.
            - `service` (`dns-records_NAPTRRecord.data.service`; string, optional) — Service.
          - `type` (`dns-records_NAPTRRecord.type`; string, optional) — Record type.
            - one of `"NAPTR"` · example: `"NAPTR"`
        - `dns-records_SMIMEARecord`
          - `content` (`dns-records_SMIMEARecord.content`; string, optional) — Formatted SMIMEA content. See 'data' to set SMIMEA properties.
          - `data` (`dns-records_SMIMEARecord.data`; object, optional) — Components of a SMIMEA record.
            - `certificate` (`dns-records_SMIMEARecord.data.certificate`; string, optional) — Certificate.
            - `matching_type` (`dns-records_SMIMEARecord.data.matching_type`; number, optional) — Matching Type.
              - maximum: `255` · minimum: `0` · example: `0`
            - `selector` (`dns-records_SMIMEARecord.data.selector`; number, optional) — Selector.
              - maximum: `255` · minimum: `0` · example: `0`
            - `usage` (`dns-records_SMIMEARecord.data.usage`; number, optional) — Usage.
              - maximum: `255` · minimum: `0` · example: `3`
          - `type` (`dns-records_SMIMEARecord.type`; string, optional) — Record type.
            - one of `"SMIMEA"` · example: `"SMIMEA"`
        - `dns-records_SRVRecord`
          - `content` (`dns-records_SRVRecord.content`; string, optional) — Priority, weight, port, and SRV target. See 'data' for setting the individual component values.
            - example: `"10 IN SRV 5 8806 example.com."`
          - `data` (`dns-records_SRVRecord.data`; object, optional) — Components of a SRV record.
            - `port` (`dns-records_SRVRecord.data.port`; number, optional) — The port of the service.
              - maximum: `65535` · minimum: `0` · example: `8806`
            - `priority` (`dns-records_SRVRecord.data.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
              - maximum: `65535` · minimum: `0` · example: `10`
            - `target` (`dns-records_SRVRecord.data.target`; string, optional) — A valid hostname.
              - format: `hostname` · example: `"example.com"`
            - `weight` (`dns-records_SRVRecord.data.weight`; number, optional) — The record weight.
              - maximum: `65535` · minimum: `0` · example: `5`
          - `type` (`dns-records_SRVRecord.type`; string, optional) — Record type.
            - one of `"SRV"` · example: `"SRV"`
        - `dns-records_SSHFPRecord`
          - `content` (`dns-records_SSHFPRecord.content`; string, optional) — Formatted SSHFP content. See 'data' to set SSHFP properties.
          - `data` (`dns-records_SSHFPRecord.data`; object, optional) — Components of a SSHFP record.
            - `algorithm` (`dns-records_SSHFPRecord.data.algorithm`; number, optional) — Algorithm.
              - maximum: `255` · minimum: `0` · example: `2`
            - `fingerprint` (`dns-records_SSHFPRecord.data.fingerprint`; string, optional) — Fingerprint.
            - `type` (`dns-records_SSHFPRecord.data.type`; number, optional) — Type.
              - maximum: `255` · minimum: `0` · example: `1`
          - `type` (`dns-records_SSHFPRecord.type`; string, optional) — Record type.
            - one of `"SSHFP"` · example: `"SSHFP"`
        - `dns-records_SVCBRecord`
          - `content` (`dns-records_SVCBRecord.content`; string, optional) — Formatted SVCB content. See 'data' to set SVCB properties.
          - `data` (`dns-records_SVCBRecord.data`; object, optional) — Components of a SVCB record.
            - `priority` (`dns-records_SVCBRecord.data.priority`; number, optional) — Priority.
              - maximum: `65535` · minimum: `0` · example: `1`
            - `target` (`dns-records_SVCBRecord.data.target`; string, optional) — Target.
              - example: `"."`
            - `value` (`dns-records_SVCBRecord.data.value`; string, optional) — Value.
              - example: `"alpn=\"h3,h2\" ipv4hint=\"127.0.0.1\" ipv6hint=\"::1\""`
          - `type` (`dns-records_SVCBRecord.type`; string, optional) — Record type.
            - one of `"SVCB"` · example: `"SVCB"`
        - `dns-records_TLSARecord`
          - `content` (`dns-records_TLSARecord.content`; string, optional) — Formatted TLSA content. See 'data' to set TLSA properties.
          - `data` (`dns-records_TLSARecord.data`; object, optional) — Components of a TLSA record.
            - `certificate` (`dns-records_TLSARecord.data.certificate`; string, optional) — Certificate.
            - `matching_type` (`dns-records_TLSARecord.data.matching_type`; number, optional) — Matching Type.
              - maximum: `255` · minimum: `0` · example: `1`
            - `selector` (`dns-records_TLSARecord.data.selector`; number, optional) — Selector.
              - maximum: `255` · minimum: `0` · example: `0`
            - `usage` (`dns-records_TLSARecord.data.usage`; number, optional) — Usage.
              - maximum: `255` · minimum: `0` · example: `0`
          - `type` (`dns-records_TLSARecord.type`; string, optional) — Record type.
            - one of `"TLSA"` · example: `"TLSA"`
        - `dns-records_URIRecord`
          - `content` (`dns-records_URIRecord.content`; string, optional) — Formatted URI content. See 'data' to set URI properties.
          - `data` (`dns-records_URIRecord.data`; object, optional) — Components of a URI record.
            - `target` (`dns-records_URIRecord.data.target`; string, optional) — The record content.
              - example: `"http://example.com/example.html"`
            - `weight` (`dns-records_URIRecord.data.weight`; number, optional) — The record weight.
              - maximum: `65535` · minimum: `0` · example: `20`
          - `priority` (`dns-records_URIRecord.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
            - maximum: `65535` · minimum: `0` · example: `10`
          - `type` (`dns-records_URIRecord.type`; string, optional) — Record type.
            - one of `"URI"` · example: `"URI"`
- `posts` (`dns-records-for-a-zone-batch-dns-records.posts`; array of dns-records\_dns-record-batch-post, optional)
  - any of the following:
    - `dns-records_dns-record-without-data`
      - every option has:
        - `comment` (`<option>.comment`; string, optional) — Comments or notes about the DNS record. This field has no effect on DNS responses.
          - example: `"Domain verification record"`
        - `name` (`<option>.name`; string, optional) — Complete DNS record name, including the zone name, in Punycode.
          - maxLength: `255` · minLength: `1` · example: `"example.com"`
        - `proxied` (`<option>.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
          - default: `false` · example: `true`
        - `tags` (`<option>.tags`; array of string, optional) — Custom tags for the DNS record. This field has no effect on DNS responses.
          - default: `[]`
        - `ttl` (`<option>.ttl`; dns-records\_ttl, optional) — Time To Live (TTL) of the DNS record in seconds. Setting to 1 means 'automatic'. Value must be between 60 and 86400, with the minimum reduced to 30 for Enterprise zones.
          - default: `1` · example: `3600`
          - any of the following:
            - `number`
            - `number`: one of `1`
      - one of the following, each adding:
        - `dns-records_ARecord`
          - `settings` (`dns-records_ARecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_ARecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_ARecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_ARecord.content`; string, optional) — A valid IPv4 address.
            - format: `ipv4` · example: `"198.51.100.4"`
          - `private_routing` (`dns-records_ARecord.private_routing`; boolean, optional) — Enables private network routing to the origin.
            - default: `false` · example: `true`
          - `type` (`dns-records_ARecord.type`; string, optional) — Record type.
            - one of `"A"` · example: `"A"`
        - `dns-records_AAAARecord`
          - `settings` (`dns-records_AAAARecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_AAAARecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_AAAARecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_AAAARecord.content`; string, optional) — A valid IPv6 address.
            - format: `ipv6` · example: `"2400:cb00:2049::1"`
          - `private_routing` (`dns-records_AAAARecord.private_routing`; boolean, optional) — Enables private network routing to the origin.
            - default: `false` · example: `true`
          - `type` (`dns-records_AAAARecord.type`; string, optional) — Record type.
            - one of `"AAAA"` · example: `"AAAA"`
        - `dns-records_CNAMERecord`
          - `settings` (`dns-records_CNAMERecord.settings`; object, optional)
            - `flatten_cname` (`dns-records_CNAMERecord.settings.flatten_cname`; boolean, optional) — If enabled, causes the CNAME record to be resolved externally and the resulting address records (e.g., A and AAAA) to be returned instead of the CNAME record itself. This setting is unavailable for proxied records, since they are always flattened.
              - default: `false` · example: `true`
          - `content` (`dns-records_CNAMERecord.content`; string, optional) — A valid hostname. Must not match the record's name.
          - `type` (`dns-records_CNAMERecord.type`; string, optional) — Record type.
            - one of `"CNAME"` · example: `"CNAME"`
        - `dns-records_MXRecord`
          - `settings` (`dns-records_MXRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_MXRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_MXRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_MXRecord.content`; string, optional) — A valid mail server hostname.
            - format: `hostname` · example: `"mx.example.com"`
          - `priority` (`dns-records_MXRecord.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
            - maximum: `65535` · minimum: `0` · example: `10`
          - `type` (`dns-records_MXRecord.type`; string, optional) — Record type.
            - one of `"MX"` · example: `"MX"`
        - `dns-records_NSRecord`
          - `settings` (`dns-records_NSRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_NSRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_NSRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_NSRecord.content`; string, optional) — A valid name server host name.
            - example: `"ns1.example.com"`
          - `type` (`dns-records_NSRecord.type`; string, optional) — Record type.
            - one of `"NS"` · example: `"NS"`
        - `dns-records_OPENPGPKEYRecord`
          - `settings` (`dns-records_OPENPGPKEYRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_OPENPGPKEYRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_OPENPGPKEYRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_OPENPGPKEYRecord.content`; string, optional) — A single Base64-encoded OpenPGP Transferable Public Key (RFC 4880 Section 11.1)
          - `type` (`dns-records_OPENPGPKEYRecord.type`; string, optional) — Record type.
            - one of `"OPENPGPKEY"` · example: `"OPENPGPKEY"`
        - `dns-records_PTRRecord`
          - `settings` (`dns-records_PTRRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_PTRRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_PTRRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_PTRRecord.content`; string, optional) — Domain name pointing to the address.
            - example: `"example.com"`
          - `type` (`dns-records_PTRRecord.type`; string, optional) — Record type.
            - one of `"PTR"` · example: `"PTR"`
        - `dns-records_TXTRecord`
          - `settings` (`dns-records_TXTRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_TXTRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_TXTRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_TXTRecord.content`; string, optional) — Text content for the record. The content must consist of quoted "character strings" (RFC 1035), each with a length of up to 255 bytes. Strings exceeding this allowed maximum length are automatically split. Learn more at <https://www.cloudflare.com/learning/dns/dns-records/dns-txt-record/>.
            - example: `"\"v=spf1 include:example.com -all\""`
          - `type` (`dns-records_TXTRecord.type`; string, optional) — Record type.
            - one of `"TXT"` · example: `"TXT"`
    - `dns-records_dns-record-with-data`
      - every option has:
        - `comment` (`<option>.comment`; string, optional) — Comments or notes about the DNS record. This field has no effect on DNS responses.
          - example: `"Domain verification record"`
        - `name` (`<option>.name`; string, optional) — Complete DNS record name, including the zone name, in Punycode.
          - maxLength: `255` · minLength: `1` · example: `"example.com"`
        - `proxied` (`<option>.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
          - default: `false` · example: `true`
        - `settings` (`<option>.settings`; object, optional) — Settings for the DNS record.
          - `ipv4_only` (`<option>.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
            - default: `false` · example: `true`
          - `ipv6_only` (`<option>.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
            - default: `false` · example: `true`
        - `tags` (`<option>.tags`; array of string, optional) — Custom tags for the DNS record. This field has no effect on DNS responses.
          - default: `[]`
        - `ttl` (`<option>.ttl`; dns-records\_ttl, optional) — Time To Live (TTL) of the DNS record in seconds. Setting to 1 means 'automatic'. Value must be between 60 and 86400, with the minimum reduced to 30 for Enterprise zones.
          - default: `1` · example: `3600`
          - any of the following:
            - `number`
            - `number`: one of `1`
      - one of the following, each adding:
        - `dns-records_CAARecord`
          - `content` (`dns-records_CAARecord.content`; string, optional) — Formatted CAA content. See 'data' to set CAA properties.
          - `data` (`dns-records_CAARecord.data`; object, optional) — Components of a CAA record.
            - `flags` (`dns-records_CAARecord.data.flags`; number, optional) — Flags for the CAA record.
              - maximum: `255` · minimum: `0` · example: `1`
            - `tag` (`dns-records_CAARecord.data.tag`; string, optional) — Name of the property controlled by this record (e.g.: issue, issuewild, iodef).
              - example: `"issue"`
            - `value` (`dns-records_CAARecord.data.value`; string, optional) — Value of the record. This field's semantics depend on the chosen tag.
          - `type` (`dns-records_CAARecord.type`; string, optional) — Record type.
            - one of `"CAA"` · example: `"CAA"`
        - `dns-records_CERTRecord`
          - `content` (`dns-records_CERTRecord.content`; string, optional) — Formatted CERT content. See 'data' to set CERT properties.
          - `data` (`dns-records_CERTRecord.data`; object, optional) — Components of a CERT record.
            - `algorithm` (`dns-records_CERTRecord.data.algorithm`; number, optional) — Algorithm.
              - maximum: `255` · minimum: `0` · example: `8`
            - `certificate` (`dns-records_CERTRecord.data.certificate`; string, optional) — Certificate.
            - `key_tag` (`dns-records_CERTRecord.data.key_tag`; number, optional) — Key Tag.
              - maximum: `65535` · minimum: `0` · example: `1`
            - `type` (`dns-records_CERTRecord.data.type`; number, optional) — Type.
              - maximum: `65535` · minimum: `0` · example: `9`
          - `type` (`dns-records_CERTRecord.type`; string, optional) — Record type.
            - one of `"CERT"` · example: `"CERT"`
        - `dns-records_DNSKEYRecord`
          - `content` (`dns-records_DNSKEYRecord.content`; string, optional) — Formatted DNSKEY content. See 'data' to set DNSKEY properties.
          - `data` (`dns-records_DNSKEYRecord.data`; object, optional) — Components of a DNSKEY record.
            - `algorithm` (`dns-records_DNSKEYRecord.data.algorithm`; number, optional) — Algorithm.
              - maximum: `255` · minimum: `0` · example: `5`
            - `flags` (`dns-records_DNSKEYRecord.data.flags`; number, optional) — Flags.
              - maximum: `65535` · minimum: `0` · example: `1`
            - `protocol` (`dns-records_DNSKEYRecord.data.protocol`; number, optional) — Protocol.
              - maximum: `255` · minimum: `0` · example: `3`
            - `public_key` (`dns-records_DNSKEYRecord.data.public_key`; string, optional) — Public Key.
          - `type` (`dns-records_DNSKEYRecord.type`; string, optional) — Record type.
            - one of `"DNSKEY"` · example: `"DNSKEY"`
        - `dns-records_DSRecord`
          - `content` (`dns-records_DSRecord.content`; string, optional) — Formatted DS content. See 'data' to set DS properties.
          - `data` (`dns-records_DSRecord.data`; object, optional) — Components of a DS record.
            - `algorithm` (`dns-records_DSRecord.data.algorithm`; number, optional) — Algorithm.
              - maximum: `255` · minimum: `0` · example: `3`
            - `digest` (`dns-records_DSRecord.data.digest`; string, optional) — Digest.
            - `digest_type` (`dns-records_DSRecord.data.digest_type`; number, optional) — Digest Type.
              - maximum: `255` · minimum: `0` · example: `1`
            - `key_tag` (`dns-records_DSRecord.data.key_tag`; number, optional) — Key Tag.
              - maximum: `65535` · minimum: `0` · example: `1`
          - `type` (`dns-records_DSRecord.type`; string, optional) — Record type.
            - one of `"DS"` · example: `"DS"`
        - `dns-records_HTTPSRecord`
          - `content` (`dns-records_HTTPSRecord.content`; string, optional) — Formatted HTTPS content. See 'data' to set HTTPS properties.
          - `data` (`dns-records_HTTPSRecord.data`; object, optional) — Components of a HTTPS record.
            - `priority` (`dns-records_HTTPSRecord.data.priority`; number, optional) — Priority.
              - maximum: `65535` · minimum: `0` · example: `1`
            - `target` (`dns-records_HTTPSRecord.data.target`; string, optional) — Target.
              - example: `"."`
            - `value` (`dns-records_HTTPSRecord.data.value`; string, optional) — Value.
              - example: `"alpn=\"h3,h2\" ipv4hint=\"127.0.0.1\" ipv6hint=\"::1\""`
          - `type` (`dns-records_HTTPSRecord.type`; string, optional) — Record type.
            - one of `"HTTPS"` · example: `"HTTPS"`
        - `dns-records_LOCRecord`
          - `content` (`dns-records_LOCRecord.content`; string, optional) — Formatted LOC content. See 'data' to set LOC properties.
            - example: `"IN LOC 37 46 46 N 122 23 35 W 0m 100m 0m 0m"`
          - `data` (`dns-records_LOCRecord.data`; object, optional) — Components of a LOC record.
            - `altitude` (`dns-records_LOCRecord.data.altitude`; number, optional) — Altitude of location in meters.
              - maximum: `42849672.95` · minimum: `-100000` · example: `0`
            - `lat_degrees` (`dns-records_LOCRecord.data.lat_degrees`; number, optional) — Degrees of latitude.
              - maximum: `90` · minimum: `0` · example: `37`
            - `lat_direction` (`dns-records_LOCRecord.data.lat_direction`; string, optional) — Latitude direction.
              - one of `"N"`, `"S"` · example: `"N"`
            - `lat_minutes` (`dns-records_LOCRecord.data.lat_minutes`; number, optional) — Minutes of latitude.
              - maximum: `59` · minimum: `0` · example: `46`
            - `lat_seconds` (`dns-records_LOCRecord.data.lat_seconds`; number, optional) — Seconds of latitude.
              - maximum: `59.999` · minimum: `0` · example: `46`
            - `long_degrees` (`dns-records_LOCRecord.data.long_degrees`; number, optional) — Degrees of longitude.
              - maximum: `180` · minimum: `0` · example: `122`
            - `long_direction` (`dns-records_LOCRecord.data.long_direction`; string, optional) — Longitude direction.
              - one of `"E"`, `"W"` · example: `"W"`
            - `long_minutes` (`dns-records_LOCRecord.data.long_minutes`; number, optional) — Minutes of longitude.
              - maximum: `59` · minimum: `0` · example: `23`
            - `long_seconds` (`dns-records_LOCRecord.data.long_seconds`; number, optional) — Seconds of longitude.
              - maximum: `59.999` · minimum: `0` · example: `35`
            - `precision_horz` (`dns-records_LOCRecord.data.precision_horz`; number, optional) — Horizontal precision of location.
              - maximum: `90000000` · minimum: `0` · example: `0`
            - `precision_vert` (`dns-records_LOCRecord.data.precision_vert`; number, optional) — Vertical precision of location.
              - maximum: `90000000` · minimum: `0` · example: `0`
            - `size` (`dns-records_LOCRecord.data.size`; number, optional) — Size of location in meters.
              - maximum: `90000000` · minimum: `0` · example: `100`
          - `type` (`dns-records_LOCRecord.type`; string, optional) — Record type.
            - one of `"LOC"` · example: `"LOC"`
        - `dns-records_NAPTRRecord`
          - `content` (`dns-records_NAPTRRecord.content`; string, optional) — Formatted NAPTR content. See 'data' to set NAPTR properties.
          - `data` (`dns-records_NAPTRRecord.data`; object, optional) — Components of a NAPTR record.
            - `flags` (`dns-records_NAPTRRecord.data.flags`; string, optional) — Flags.
            - `order` (`dns-records_NAPTRRecord.data.order`; number, optional) — Order.
              - maximum: `65535` · minimum: `0` · example: `100`
            - `preference` (`dns-records_NAPTRRecord.data.preference`; number, optional) — Preference.
              - maximum: `65535` · minimum: `0` · example: `10`
            - `regex` (`dns-records_NAPTRRecord.data.regex`; string, optional) — Regex.
            - `replacement` (`dns-records_NAPTRRecord.data.replacement`; string, optional) — Replacement.
            - `service` (`dns-records_NAPTRRecord.data.service`; string, optional) — Service.
          - `type` (`dns-records_NAPTRRecord.type`; string, optional) — Record type.
            - one of `"NAPTR"` · example: `"NAPTR"`
        - `dns-records_SMIMEARecord`
          - `content` (`dns-records_SMIMEARecord.content`; string, optional) — Formatted SMIMEA content. See 'data' to set SMIMEA properties.
          - `data` (`dns-records_SMIMEARecord.data`; object, optional) — Components of a SMIMEA record.
            - `certificate` (`dns-records_SMIMEARecord.data.certificate`; string, optional) — Certificate.
            - `matching_type` (`dns-records_SMIMEARecord.data.matching_type`; number, optional) — Matching Type.
              - maximum: `255` · minimum: `0` · example: `0`
            - `selector` (`dns-records_SMIMEARecord.data.selector`; number, optional) — Selector.
              - maximum: `255` · minimum: `0` · example: `0`
            - `usage` (`dns-records_SMIMEARecord.data.usage`; number, optional) — Usage.
              - maximum: `255` · minimum: `0` · example: `3`
          - `type` (`dns-records_SMIMEARecord.type`; string, optional) — Record type.
            - one of `"SMIMEA"` · example: `"SMIMEA"`
        - `dns-records_SRVRecord`
          - `content` (`dns-records_SRVRecord.content`; string, optional) — Priority, weight, port, and SRV target. See 'data' for setting the individual component values.
            - example: `"10 IN SRV 5 8806 example.com."`
          - `data` (`dns-records_SRVRecord.data`; object, optional) — Components of a SRV record.
            - `port` (`dns-records_SRVRecord.data.port`; number, optional) — The port of the service.
              - maximum: `65535` · minimum: `0` · example: `8806`
            - `priority` (`dns-records_SRVRecord.data.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
              - maximum: `65535` · minimum: `0` · example: `10`
            - `target` (`dns-records_SRVRecord.data.target`; string, optional) — A valid hostname.
              - format: `hostname` · example: `"example.com"`
            - `weight` (`dns-records_SRVRecord.data.weight`; number, optional) — The record weight.
              - maximum: `65535` · minimum: `0` · example: `5`
          - `type` (`dns-records_SRVRecord.type`; string, optional) — Record type.
            - one of `"SRV"` · example: `"SRV"`
        - `dns-records_SSHFPRecord`
          - `content` (`dns-records_SSHFPRecord.content`; string, optional) — Formatted SSHFP content. See 'data' to set SSHFP properties.
          - `data` (`dns-records_SSHFPRecord.data`; object, optional) — Components of a SSHFP record.
            - `algorithm` (`dns-records_SSHFPRecord.data.algorithm`; number, optional) — Algorithm.
              - maximum: `255` · minimum: `0` · example: `2`
            - `fingerprint` (`dns-records_SSHFPRecord.data.fingerprint`; string, optional) — Fingerprint.
            - `type` (`dns-records_SSHFPRecord.data.type`; number, optional) — Type.
              - maximum: `255` · minimum: `0` · example: `1`
          - `type` (`dns-records_SSHFPRecord.type`; string, optional) — Record type.
            - one of `"SSHFP"` · example: `"SSHFP"`
        - `dns-records_SVCBRecord`
          - `content` (`dns-records_SVCBRecord.content`; string, optional) — Formatted SVCB content. See 'data' to set SVCB properties.
          - `data` (`dns-records_SVCBRecord.data`; object, optional) — Components of a SVCB record.
            - `priority` (`dns-records_SVCBRecord.data.priority`; number, optional) — Priority.
              - maximum: `65535` · minimum: `0` · example: `1`
            - `target` (`dns-records_SVCBRecord.data.target`; string, optional) — Target.
              - example: `"."`
            - `value` (`dns-records_SVCBRecord.data.value`; string, optional) — Value.
              - example: `"alpn=\"h3,h2\" ipv4hint=\"127.0.0.1\" ipv6hint=\"::1\""`
          - `type` (`dns-records_SVCBRecord.type`; string, optional) — Record type.
            - one of `"SVCB"` · example: `"SVCB"`
        - `dns-records_TLSARecord`
          - `content` (`dns-records_TLSARecord.content`; string, optional) — Formatted TLSA content. See 'data' to set TLSA properties.
          - `data` (`dns-records_TLSARecord.data`; object, optional) — Components of a TLSA record.
            - `certificate` (`dns-records_TLSARecord.data.certificate`; string, optional) — Certificate.
            - `matching_type` (`dns-records_TLSARecord.data.matching_type`; number, optional) — Matching Type.
              - maximum: `255` · minimum: `0` · example: `1`
            - `selector` (`dns-records_TLSARecord.data.selector`; number, optional) — Selector.
              - maximum: `255` · minimum: `0` · example: `0`
            - `usage` (`dns-records_TLSARecord.data.usage`; number, optional) — Usage.
              - maximum: `255` · minimum: `0` · example: `0`
          - `type` (`dns-records_TLSARecord.type`; string, optional) — Record type.
            - one of `"TLSA"` · example: `"TLSA"`
        - `dns-records_URIRecord`
          - `content` (`dns-records_URIRecord.content`; string, optional) — Formatted URI content. See 'data' to set URI properties.
          - `data` (`dns-records_URIRecord.data`; object, optional) — Components of a URI record.
            - `target` (`dns-records_URIRecord.data.target`; string, optional) — The record content.
              - example: `"http://example.com/example.html"`
            - `weight` (`dns-records_URIRecord.data.weight`; number, optional) — The record weight.
              - maximum: `65535` · minimum: `0` · example: `20`
          - `priority` (`dns-records_URIRecord.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
            - maximum: `65535` · minimum: `0` · example: `10`
          - `type` (`dns-records_URIRecord.type`; string, optional) — Record type.
            - one of `"URI"` · example: `"URI"`
- `puts` (`dns-records-for-a-zone-batch-dns-records.puts`; array of dns-records\_dns-record-batch-put, optional)
  - `id` (`dns-records-for-a-zone-batch-dns-records.puts.id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - and any of the following:
    - `dns-records_dns-record-without-data`
      - every option has:
        - `comment` (`<option>.comment`; string, optional) — Comments or notes about the DNS record. This field has no effect on DNS responses.
          - example: `"Domain verification record"`
        - `name` (`<option>.name`; string, optional) — Complete DNS record name, including the zone name, in Punycode.
          - maxLength: `255` · minLength: `1` · example: `"example.com"`
        - `proxied` (`<option>.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
          - default: `false` · example: `true`
        - `tags` (`<option>.tags`; array of string, optional) — Custom tags for the DNS record. This field has no effect on DNS responses.
          - default: `[]`
        - `ttl` (`<option>.ttl`; dns-records\_ttl, optional) — Time To Live (TTL) of the DNS record in seconds. Setting to 1 means 'automatic'. Value must be between 60 and 86400, with the minimum reduced to 30 for Enterprise zones.
          - default: `1` · example: `3600`
          - any of the following:
            - `number`
            - `number`: one of `1`
      - one of the following, each adding:
        - `dns-records_ARecord`
          - `settings` (`dns-records_ARecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_ARecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_ARecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_ARecord.content`; string, optional) — A valid IPv4 address.
            - format: `ipv4` · example: `"198.51.100.4"`
          - `private_routing` (`dns-records_ARecord.private_routing`; boolean, optional) — Enables private network routing to the origin.
            - default: `false` · example: `true`
          - `type` (`dns-records_ARecord.type`; string, optional) — Record type.
            - one of `"A"` · example: `"A"`
        - `dns-records_AAAARecord`
          - `settings` (`dns-records_AAAARecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_AAAARecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_AAAARecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_AAAARecord.content`; string, optional) — A valid IPv6 address.
            - format: `ipv6` · example: `"2400:cb00:2049::1"`
          - `private_routing` (`dns-records_AAAARecord.private_routing`; boolean, optional) — Enables private network routing to the origin.
            - default: `false` · example: `true`
          - `type` (`dns-records_AAAARecord.type`; string, optional) — Record type.
            - one of `"AAAA"` · example: `"AAAA"`
        - `dns-records_CNAMERecord`
          - `settings` (`dns-records_CNAMERecord.settings`; object, optional)
            - `flatten_cname` (`dns-records_CNAMERecord.settings.flatten_cname`; boolean, optional) — If enabled, causes the CNAME record to be resolved externally and the resulting address records (e.g., A and AAAA) to be returned instead of the CNAME record itself. This setting is unavailable for proxied records, since they are always flattened.
              - default: `false` · example: `true`
          - `content` (`dns-records_CNAMERecord.content`; string, optional) — A valid hostname. Must not match the record's name.
          - `type` (`dns-records_CNAMERecord.type`; string, optional) — Record type.
            - one of `"CNAME"` · example: `"CNAME"`
        - `dns-records_MXRecord`
          - `settings` (`dns-records_MXRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_MXRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_MXRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_MXRecord.content`; string, optional) — A valid mail server hostname.
            - format: `hostname` · example: `"mx.example.com"`
          - `priority` (`dns-records_MXRecord.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
            - maximum: `65535` · minimum: `0` · example: `10`
          - `type` (`dns-records_MXRecord.type`; string, optional) — Record type.
            - one of `"MX"` · example: `"MX"`
        - `dns-records_NSRecord`
          - `settings` (`dns-records_NSRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_NSRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_NSRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_NSRecord.content`; string, optional) — A valid name server host name.
            - example: `"ns1.example.com"`
          - `type` (`dns-records_NSRecord.type`; string, optional) — Record type.
            - one of `"NS"` · example: `"NS"`
        - `dns-records_OPENPGPKEYRecord`
          - `settings` (`dns-records_OPENPGPKEYRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_OPENPGPKEYRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_OPENPGPKEYRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_OPENPGPKEYRecord.content`; string, optional) — A single Base64-encoded OpenPGP Transferable Public Key (RFC 4880 Section 11.1)
          - `type` (`dns-records_OPENPGPKEYRecord.type`; string, optional) — Record type.
            - one of `"OPENPGPKEY"` · example: `"OPENPGPKEY"`
        - `dns-records_PTRRecord`
          - `settings` (`dns-records_PTRRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_PTRRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_PTRRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_PTRRecord.content`; string, optional) — Domain name pointing to the address.
            - example: `"example.com"`
          - `type` (`dns-records_PTRRecord.type`; string, optional) — Record type.
            - one of `"PTR"` · example: `"PTR"`
        - `dns-records_TXTRecord`
          - `settings` (`dns-records_TXTRecord.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`dns-records_TXTRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`dns-records_TXTRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `content` (`dns-records_TXTRecord.content`; string, optional) — Text content for the record. The content must consist of quoted "character strings" (RFC 1035), each with a length of up to 255 bytes. Strings exceeding this allowed maximum length are automatically split. Learn more at <https://www.cloudflare.com/learning/dns/dns-records/dns-txt-record/>.
            - example: `"\"v=spf1 include:example.com -all\""`
          - `type` (`dns-records_TXTRecord.type`; string, optional) — Record type.
            - one of `"TXT"` · example: `"TXT"`
    - `dns-records_dns-record-with-data`
      - every option has:
        - `comment` (`<option>.comment`; string, optional) — Comments or notes about the DNS record. This field has no effect on DNS responses.
          - example: `"Domain verification record"`
        - `name` (`<option>.name`; string, optional) — Complete DNS record name, including the zone name, in Punycode.
          - maxLength: `255` · minLength: `1` · example: `"example.com"`
        - `proxied` (`<option>.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
          - default: `false` · example: `true`
        - `settings` (`<option>.settings`; object, optional) — Settings for the DNS record.
          - `ipv4_only` (`<option>.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
            - default: `false` · example: `true`
          - `ipv6_only` (`<option>.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
            - default: `false` · example: `true`
        - `tags` (`<option>.tags`; array of string, optional) — Custom tags for the DNS record. This field has no effect on DNS responses.
          - default: `[]`
        - `ttl` (`<option>.ttl`; dns-records\_ttl, optional) — Time To Live (TTL) of the DNS record in seconds. Setting to 1 means 'automatic'. Value must be between 60 and 86400, with the minimum reduced to 30 for Enterprise zones.
          - default: `1` · example: `3600`
          - any of the following:
            - `number`
            - `number`: one of `1`
      - one of the following, each adding:
        - `dns-records_CAARecord`
          - `content` (`dns-records_CAARecord.content`; string, optional) — Formatted CAA content. See 'data' to set CAA properties.
          - `data` (`dns-records_CAARecord.data`; object, optional) — Components of a CAA record.
            - `flags` (`dns-records_CAARecord.data.flags`; number, optional) — Flags for the CAA record.
              - maximum: `255` · minimum: `0` · example: `1`
            - `tag` (`dns-records_CAARecord.data.tag`; string, optional) — Name of the property controlled by this record (e.g.: issue, issuewild, iodef).
              - example: `"issue"`
            - `value` (`dns-records_CAARecord.data.value`; string, optional) — Value of the record. This field's semantics depend on the chosen tag.
          - `type` (`dns-records_CAARecord.type`; string, optional) — Record type.
            - one of `"CAA"` · example: `"CAA"`
        - `dns-records_CERTRecord`
          - `content` (`dns-records_CERTRecord.content`; string, optional) — Formatted CERT content. See 'data' to set CERT properties.
          - `data` (`dns-records_CERTRecord.data`; object, optional) — Components of a CERT record.
            - `algorithm` (`dns-records_CERTRecord.data.algorithm`; number, optional) — Algorithm.
              - maximum: `255` · minimum: `0` · example: `8`
            - `certificate` (`dns-records_CERTRecord.data.certificate`; string, optional) — Certificate.
            - `key_tag` (`dns-records_CERTRecord.data.key_tag`; number, optional) — Key Tag.
              - maximum: `65535` · minimum: `0` · example: `1`
            - `type` (`dns-records_CERTRecord.data.type`; number, optional) — Type.
              - maximum: `65535` · minimum: `0` · example: `9`
          - `type` (`dns-records_CERTRecord.type`; string, optional) — Record type.
            - one of `"CERT"` · example: `"CERT"`
        - `dns-records_DNSKEYRecord`
          - `content` (`dns-records_DNSKEYRecord.content`; string, optional) — Formatted DNSKEY content. See 'data' to set DNSKEY properties.
          - `data` (`dns-records_DNSKEYRecord.data`; object, optional) — Components of a DNSKEY record.
            - `algorithm` (`dns-records_DNSKEYRecord.data.algorithm`; number, optional) — Algorithm.
              - maximum: `255` · minimum: `0` · example: `5`
            - `flags` (`dns-records_DNSKEYRecord.data.flags`; number, optional) — Flags.
              - maximum: `65535` · minimum: `0` · example: `1`
            - `protocol` (`dns-records_DNSKEYRecord.data.protocol`; number, optional) — Protocol.
              - maximum: `255` · minimum: `0` · example: `3`
            - `public_key` (`dns-records_DNSKEYRecord.data.public_key`; string, optional) — Public Key.
          - `type` (`dns-records_DNSKEYRecord.type`; string, optional) — Record type.
            - one of `"DNSKEY"` · example: `"DNSKEY"`
        - `dns-records_DSRecord`
          - `content` (`dns-records_DSRecord.content`; string, optional) — Formatted DS content. See 'data' to set DS properties.
          - `data` (`dns-records_DSRecord.data`; object, optional) — Components of a DS record.
            - `algorithm` (`dns-records_DSRecord.data.algorithm`; number, optional) — Algorithm.
              - maximum: `255` · minimum: `0` · example: `3`
            - `digest` (`dns-records_DSRecord.data.digest`; string, optional) — Digest.
            - `digest_type` (`dns-records_DSRecord.data.digest_type`; number, optional) — Digest Type.
              - maximum: `255` · minimum: `0` · example: `1`
            - `key_tag` (`dns-records_DSRecord.data.key_tag`; number, optional) — Key Tag.
              - maximum: `65535` · minimum: `0` · example: `1`
          - `type` (`dns-records_DSRecord.type`; string, optional) — Record type.
            - one of `"DS"` · example: `"DS"`
        - `dns-records_HTTPSRecord`
          - `content` (`dns-records_HTTPSRecord.content`; string, optional) — Formatted HTTPS content. See 'data' to set HTTPS properties.
          - `data` (`dns-records_HTTPSRecord.data`; object, optional) — Components of a HTTPS record.
            - `priority` (`dns-records_HTTPSRecord.data.priority`; number, optional) — Priority.
              - maximum: `65535` · minimum: `0` · example: `1`
            - `target` (`dns-records_HTTPSRecord.data.target`; string, optional) — Target.
              - example: `"."`
            - `value` (`dns-records_HTTPSRecord.data.value`; string, optional) — Value.
              - example: `"alpn=\"h3,h2\" ipv4hint=\"127.0.0.1\" ipv6hint=\"::1\""`
          - `type` (`dns-records_HTTPSRecord.type`; string, optional) — Record type.
            - one of `"HTTPS"` · example: `"HTTPS"`
        - `dns-records_LOCRecord`
          - `content` (`dns-records_LOCRecord.content`; string, optional) — Formatted LOC content. See 'data' to set LOC properties.
            - example: `"IN LOC 37 46 46 N 122 23 35 W 0m 100m 0m 0m"`
          - `data` (`dns-records_LOCRecord.data`; object, optional) — Components of a LOC record.
            - `altitude` (`dns-records_LOCRecord.data.altitude`; number, optional) — Altitude of location in meters.
              - maximum: `42849672.95` · minimum: `-100000` · example: `0`
            - `lat_degrees` (`dns-records_LOCRecord.data.lat_degrees`; number, optional) — Degrees of latitude.
              - maximum: `90` · minimum: `0` · example: `37`
            - `lat_direction` (`dns-records_LOCRecord.data.lat_direction`; string, optional) — Latitude direction.
              - one of `"N"`, `"S"` · example: `"N"`
            - `lat_minutes` (`dns-records_LOCRecord.data.lat_minutes`; number, optional) — Minutes of latitude.
              - maximum: `59` · minimum: `0` · example: `46`
            - `lat_seconds` (`dns-records_LOCRecord.data.lat_seconds`; number, optional) — Seconds of latitude.
              - maximum: `59.999` · minimum: `0` · example: `46`
            - `long_degrees` (`dns-records_LOCRecord.data.long_degrees`; number, optional) — Degrees of longitude.
              - maximum: `180` · minimum: `0` · example: `122`
            - `long_direction` (`dns-records_LOCRecord.data.long_direction`; string, optional) — Longitude direction.
              - one of `"E"`, `"W"` · example: `"W"`
            - `long_minutes` (`dns-records_LOCRecord.data.long_minutes`; number, optional) — Minutes of longitude.
              - maximum: `59` · minimum: `0` · example: `23`
            - `long_seconds` (`dns-records_LOCRecord.data.long_seconds`; number, optional) — Seconds of longitude.
              - maximum: `59.999` · minimum: `0` · example: `35`
            - `precision_horz` (`dns-records_LOCRecord.data.precision_horz`; number, optional) — Horizontal precision of location.
              - maximum: `90000000` · minimum: `0` · example: `0`
            - `precision_vert` (`dns-records_LOCRecord.data.precision_vert`; number, optional) — Vertical precision of location.
              - maximum: `90000000` · minimum: `0` · example: `0`
            - `size` (`dns-records_LOCRecord.data.size`; number, optional) — Size of location in meters.
              - maximum: `90000000` · minimum: `0` · example: `100`
          - `type` (`dns-records_LOCRecord.type`; string, optional) — Record type.
            - one of `"LOC"` · example: `"LOC"`
        - `dns-records_NAPTRRecord`
          - `content` (`dns-records_NAPTRRecord.content`; string, optional) — Formatted NAPTR content. See 'data' to set NAPTR properties.
          - `data` (`dns-records_NAPTRRecord.data`; object, optional) — Components of a NAPTR record.
            - `flags` (`dns-records_NAPTRRecord.data.flags`; string, optional) — Flags.
            - `order` (`dns-records_NAPTRRecord.data.order`; number, optional) — Order.
              - maximum: `65535` · minimum: `0` · example: `100`
            - `preference` (`dns-records_NAPTRRecord.data.preference`; number, optional) — Preference.
              - maximum: `65535` · minimum: `0` · example: `10`
            - `regex` (`dns-records_NAPTRRecord.data.regex`; string, optional) — Regex.
            - `replacement` (`dns-records_NAPTRRecord.data.replacement`; string, optional) — Replacement.
            - `service` (`dns-records_NAPTRRecord.data.service`; string, optional) — Service.
          - `type` (`dns-records_NAPTRRecord.type`; string, optional) — Record type.
            - one of `"NAPTR"` · example: `"NAPTR"`
        - `dns-records_SMIMEARecord`
          - `content` (`dns-records_SMIMEARecord.content`; string, optional) — Formatted SMIMEA content. See 'data' to set SMIMEA properties.
          - `data` (`dns-records_SMIMEARecord.data`; object, optional) — Components of a SMIMEA record.
            - `certificate` (`dns-records_SMIMEARecord.data.certificate`; string, optional) — Certificate.
            - `matching_type` (`dns-records_SMIMEARecord.data.matching_type`; number, optional) — Matching Type.
              - maximum: `255` · minimum: `0` · example: `0`
            - `selector` (`dns-records_SMIMEARecord.data.selector`; number, optional) — Selector.
              - maximum: `255` · minimum: `0` · example: `0`
            - `usage` (`dns-records_SMIMEARecord.data.usage`; number, optional) — Usage.
              - maximum: `255` · minimum: `0` · example: `3`
          - `type` (`dns-records_SMIMEARecord.type`; string, optional) — Record type.
            - one of `"SMIMEA"` · example: `"SMIMEA"`
        - `dns-records_SRVRecord`
          - `content` (`dns-records_SRVRecord.content`; string, optional) — Priority, weight, port, and SRV target. See 'data' for setting the individual component values.
            - example: `"10 IN SRV 5 8806 example.com."`
          - `data` (`dns-records_SRVRecord.data`; object, optional) — Components of a SRV record.
            - `port` (`dns-records_SRVRecord.data.port`; number, optional) — The port of the service.
              - maximum: `65535` · minimum: `0` · example: `8806`
            - `priority` (`dns-records_SRVRecord.data.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
              - maximum: `65535` · minimum: `0` · example: `10`
            - `target` (`dns-records_SRVRecord.data.target`; string, optional) — A valid hostname.
              - format: `hostname` · example: `"example.com"`
            - `weight` (`dns-records_SRVRecord.data.weight`; number, optional) — The record weight.
              - maximum: `65535` · minimum: `0` · example: `5`
          - `type` (`dns-records_SRVRecord.type`; string, optional) — Record type.
            - one of `"SRV"` · example: `"SRV"`
        - `dns-records_SSHFPRecord`
          - `content` (`dns-records_SSHFPRecord.content`; string, optional) — Formatted SSHFP content. See 'data' to set SSHFP properties.
          - `data` (`dns-records_SSHFPRecord.data`; object, optional) — Components of a SSHFP record.
            - `algorithm` (`dns-records_SSHFPRecord.data.algorithm`; number, optional) — Algorithm.
              - maximum: `255` · minimum: `0` · example: `2`
            - `fingerprint` (`dns-records_SSHFPRecord.data.fingerprint`; string, optional) — Fingerprint.
            - `type` (`dns-records_SSHFPRecord.data.type`; number, optional) — Type.
              - maximum: `255` · minimum: `0` · example: `1`
          - `type` (`dns-records_SSHFPRecord.type`; string, optional) — Record type.
            - one of `"SSHFP"` · example: `"SSHFP"`
        - `dns-records_SVCBRecord`
          - `content` (`dns-records_SVCBRecord.content`; string, optional) — Formatted SVCB content. See 'data' to set SVCB properties.
          - `data` (`dns-records_SVCBRecord.data`; object, optional) — Components of a SVCB record.
            - `priority` (`dns-records_SVCBRecord.data.priority`; number, optional) — Priority.
              - maximum: `65535` · minimum: `0` · example: `1`
            - `target` (`dns-records_SVCBRecord.data.target`; string, optional) — Target.
              - example: `"."`
            - `value` (`dns-records_SVCBRecord.data.value`; string, optional) — Value.
              - example: `"alpn=\"h3,h2\" ipv4hint=\"127.0.0.1\" ipv6hint=\"::1\""`
          - `type` (`dns-records_SVCBRecord.type`; string, optional) — Record type.
            - one of `"SVCB"` · example: `"SVCB"`
        - `dns-records_TLSARecord`
          - `content` (`dns-records_TLSARecord.content`; string, optional) — Formatted TLSA content. See 'data' to set TLSA properties.
          - `data` (`dns-records_TLSARecord.data`; object, optional) — Components of a TLSA record.
            - `certificate` (`dns-records_TLSARecord.data.certificate`; string, optional) — Certificate.
            - `matching_type` (`dns-records_TLSARecord.data.matching_type`; number, optional) — Matching Type.
              - maximum: `255` · minimum: `0` · example: `1`
            - `selector` (`dns-records_TLSARecord.data.selector`; number, optional) — Selector.
              - maximum: `255` · minimum: `0` · example: `0`
            - `usage` (`dns-records_TLSARecord.data.usage`; number, optional) — Usage.
              - maximum: `255` · minimum: `0` · example: `0`
          - `type` (`dns-records_TLSARecord.type`; string, optional) — Record type.
            - one of `"TLSA"` · example: `"TLSA"`
        - `dns-records_URIRecord`
          - `content` (`dns-records_URIRecord.content`; string, optional) — Formatted URI content. See 'data' to set URI properties.
          - `data` (`dns-records_URIRecord.data`; object, optional) — Components of a URI record.
            - `target` (`dns-records_URIRecord.data.target`; string, optional) — The record content.
              - example: `"http://example.com/example.html"`
            - `weight` (`dns-records_URIRecord.data.weight`; number, optional) — The record weight.
              - maximum: `65535` · minimum: `0` · example: `20`
          - `priority` (`dns-records_URIRecord.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
            - maximum: `65535` · minimum: `0` · example: `10`
          - `type` (`dns-records_URIRecord.type`; string, optional) — Record type.
            - one of `"URI"` · example: `"URI"`

## Example request

```json
{
  "deletes": [
    {
      "id": "023e105f4ecef8ad9ca31a8372d0c353"
    }
  ],
  "patches": [
    {
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "comment": "Domain verification record",
      "name": "example.com",
      "proxied": true,
      "settings": {
        "ipv4_only": true,
        "ipv6_only": true
      },
      "tags": [],
      "ttl": 3600,
      "content": "198.51.100.4",
      "private_routing": true,
      "type": "A"
    }
  ],
  "posts": [
    {
      "comment": "Domain verification record",
      "name": "example.com",
      "proxied": true,
      "settings": {
        "ipv4_only": true,
        "ipv6_only": true
      },
      "tags": [],
      "ttl": 3600,
      "content": "198.51.100.4",
      "private_routing": true,
      "type": "A"
    }
  ],
  "puts": [
    {
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "comment": "Domain verification record",
      "name": "example.com",
      "proxied": true,
      "settings": {
        "ipv4_only": true,
        "ipv6_only": true
      },
      "tags": [],
      "ttl": 3600,
      "content": "198.51.100.4",
      "private_routing": true,
      "type": "A"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf dns records bulk-apply
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.dns.records.batch({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(response.deletes);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.dns.records.batch(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/dns"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.DNS.Records.Batch(context.TODO(), dns.RecordBatchParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Deletes)
}

```

## Responses

### 200

Batch DNS Records response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "deletes": [
      {
        "comment": "Domain verification record",
        "name": "example.com",
        "proxied": true,
        "settings": {
          "ipv4_only": true,
          "ipv6_only": true
        },
        "tags": [],
        "ttl": 3600,
        "content": "198.51.100.4",
        "private_routing": true,
        "type": "A",
        "comment_modified_on": "2024-01-01T05:20:00.12345Z",
        "created_on": "2014-01-01T05:20:00.12345Z",
        "id": "023e105f4ecef8ad9ca31a8372d0c353",
        "meta": {
          "dead_glue": true,
          "is_glue": true,
          "shadowed_by": [
            "372e67954025e0ba6aaa6d586b9e0b59"
          ],
          "shadowed_records_count": 42
        },
        "modified_on": "2014-01-01T05:20:00.12345Z",
        "proxiable": true,
        "tags_modified_on": "2025-01-01T05:20:00.12345Z"
      }
    ],
    "patches": [
      {
        "comment": "Domain verification record",
        "name": "example.com",
        "proxied": true,
        "settings": {
          "ipv4_only": true,
          "ipv6_only": true
        },
        "tags": [],
        "ttl": 3600,
        "content": "198.51.100.4",
        "private_routing": true,
        "type": "A",
        "comment_modified_on": "2024-01-01T05:20:00.12345Z",
        "created_on": "2014-01-01T05:20:00.12345Z",
        "id": "023e105f4ecef8ad9ca31a8372d0c353",
        "meta": {
          "dead_glue": true,
          "is_glue": true,
          "shadowed_by": [
            "372e67954025e0ba6aaa6d586b9e0b59"
          ],
          "shadowed_records_count": 42
        },
        "modified_on": "2014-01-01T05:20:00.12345Z",
        "proxiable": true,
        "tags_modified_on": "2025-01-01T05:20:00.12345Z"
      }
    ],
    "posts": [
      {
        "comment": "Domain verification record",
        "name": "example.com",
        "proxied": true,
        "settings": {
          "ipv4_only": true,
          "ipv6_only": true
        },
        "tags": [],
        "ttl": 3600,
        "content": "198.51.100.4",
        "private_routing": true,
        "type": "A",
        "comment_modified_on": "2024-01-01T05:20:00.12345Z",
        "created_on": "2014-01-01T05:20:00.12345Z",
        "id": "023e105f4ecef8ad9ca31a8372d0c353",
        "meta": {
          "dead_glue": true,
          "is_glue": true,
          "shadowed_by": [
            "372e67954025e0ba6aaa6d586b9e0b59"
          ],
          "shadowed_records_count": 42
        },
        "modified_on": "2014-01-01T05:20:00.12345Z",
        "proxiable": true,
        "tags_modified_on": "2025-01-01T05:20:00.12345Z"
      }
    ],
    "puts": [
      {
        "comment": "Domain verification record",
        "name": "example.com",
        "proxied": true,
        "settings": {
          "ipv4_only": true,
          "ipv6_only": true
        },
        "tags": [],
        "ttl": 3600,
        "content": "198.51.100.4",
        "private_routing": true,
        "type": "A",
        "comment_modified_on": "2024-01-01T05:20:00.12345Z",
        "created_on": "2014-01-01T05:20:00.12345Z",
        "id": "023e105f4ecef8ad9ca31a8372d0c353",
        "meta": {
          "dead_glue": true,
          "is_glue": true,
          "shadowed_by": [
            "372e67954025e0ba6aaa6d586b9e0b59"
          ],
          "shadowed_records_count": 42
        },
        "modified_on": "2014-01-01T05:20:00.12345Z",
        "proxiable": true,
        "tags_modified_on": "2025-01-01T05:20:00.12345Z"
      }
    ]
  }
}
```

- `errors` (`dns-records-for-a-zone-batch-dns-records.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-records-for-a-zone-batch-dns-records.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-records-for-a-zone-batch-dns-records.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-records-for-a-zone-batch-dns-records.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-records-for-a-zone-batch-dns-records.response.200.errors.source`; object, optional)
    - `pointer` (`dns-records-for-a-zone-batch-dns-records.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-records-for-a-zone-batch-dns-records.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-records-for-a-zone-batch-dns-records.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-records-for-a-zone-batch-dns-records.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-records-for-a-zone-batch-dns-records.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-records-for-a-zone-batch-dns-records.response.200.messages.source`; object, optional)
    - `pointer` (`dns-records-for-a-zone-batch-dns-records.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-records-for-a-zone-batch-dns-records.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dns-records-for-a-zone-batch-dns-records.response.200.result`; object, optional)
  - `deletes` (`dns-records-for-a-zone-batch-dns-records.response.200.result.deletes`; array of dns-records\_dns-record-response, optional)
    - `created_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.deletes.created_on`; string, required) — When the record was created.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `id` (`dns-records-for-a-zone-batch-dns-records.response.200.result.deletes.id`; string, required) — Identifier.
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `meta` (`dns-records-for-a-zone-batch-dns-records.response.200.result.deletes.meta`; object, required) — Extra Cloudflare-specific metadata about the record.
      - `dead_glue` (`dns-records-for-a-zone-batch-dns-records.response.200.result.deletes.meta.dead_glue`; boolean, optional) — Whether this glue record is not served because a shallower NS delegation takes precedence over the deeper delegation that needs it. Present only when true; reachable glue carries only `is_glue`. See [Unreachable glue records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records#unreachable-glue-records).
        - example: `true`
      - `is_glue` (`dns-records-for-a-zone-batch-dns-records.response.200.result.deletes.meta.is_glue`; boolean, optional) — Whether this A or AAAA record is glue for a subdomain NS delegation. See [Glue records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records#glue-records).
        - example: `true`
      - `shadowed_by` (`dns-records-for-a-zone-batch-dns-records.response.200.result.deletes.meta.shadowed_by`; array of string, optional) — IDs of the NS records that shadow this record. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
      - `shadowed_records_count` (`dns-records-for-a-zone-batch-dns-records.response.200.result.deletes.meta.shadowed_records_count`; integer, optional) — Number of records shadowed by this NS delegation. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
        - maximum: `10000` · minimum: `0` · example: `42`
    - `modified_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.deletes.modified_on`; string, required) — When the record was last modified.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `proxiable` (`dns-records-for-a-zone-batch-dns-records.response.200.result.deletes.proxiable`; boolean, required) — Whether the record can be proxied by Cloudflare or not.
      - example: `true`
    - `comment_modified_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.deletes.comment_modified_on`; string, optional) — When the record comment was last modified. Omitted if there is no comment.
      - format: `date-time` · example: `"2024-01-01T05:20:00.12345Z"`
    - `tags_modified_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.deletes.tags_modified_on`; string, optional) — When the record tags were last modified. Omitted if there are no tags.
      - format: `date-time` · example: `"2025-01-01T05:20:00.12345Z"`
    - and any of the following:
      - `dns-records_dns-record-without-data`
        - every option has:
          - `comment` (`<option>.comment`; string, optional) — Comments or notes about the DNS record. This field has no effect on DNS responses.
            - example: `"Domain verification record"`
          - `name` (`<option>.name`; string, optional) — Complete DNS record name, including the zone name, in Punycode.
            - maxLength: `255` · minLength: `1` · example: `"example.com"`
          - `proxied` (`<option>.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
            - default: `false` · example: `true`
          - `tags` (`<option>.tags`; array of string, optional) — Custom tags for the DNS record. This field has no effect on DNS responses.
            - default: `[]`
          - `ttl` (`<option>.ttl`; dns-records\_ttl, optional) — Time To Live (TTL) of the DNS record in seconds. Setting to 1 means 'automatic'. Value must be between 60 and 86400, with the minimum reduced to 30 for Enterprise zones.
            - default: `1` · example: `3600`
            - any of the following:
              - `number`
              - `number`: one of `1`
        - one of the following, each adding:
          - `dns-records_ARecord`
            - `settings` (`dns-records_ARecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_ARecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_ARecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_ARecord.content`; string, optional) — A valid IPv4 address.
              - format: `ipv4` · example: `"198.51.100.4"`
            - `private_routing` (`dns-records_ARecord.private_routing`; boolean, optional) — Enables private network routing to the origin.
              - default: `false` · example: `true`
            - `type` (`dns-records_ARecord.type`; string, optional) — Record type.
              - one of `"A"` · example: `"A"`
          - `dns-records_AAAARecord`
            - `settings` (`dns-records_AAAARecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_AAAARecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_AAAARecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_AAAARecord.content`; string, optional) — A valid IPv6 address.
              - format: `ipv6` · example: `"2400:cb00:2049::1"`
            - `private_routing` (`dns-records_AAAARecord.private_routing`; boolean, optional) — Enables private network routing to the origin.
              - default: `false` · example: `true`
            - `type` (`dns-records_AAAARecord.type`; string, optional) — Record type.
              - one of `"AAAA"` · example: `"AAAA"`
          - `dns-records_CNAMERecord`
            - `settings` (`dns-records_CNAMERecord.settings`; object, optional)
              - `flatten_cname` (`dns-records_CNAMERecord.settings.flatten_cname`; boolean, optional) — If enabled, causes the CNAME record to be resolved externally and the resulting address records (e.g., A and AAAA) to be returned instead of the CNAME record itself. This setting is unavailable for proxied records, since they are always flattened.
                - default: `false` · example: `true`
            - `content` (`dns-records_CNAMERecord.content`; string, optional) — A valid hostname. Must not match the record's name.
            - `type` (`dns-records_CNAMERecord.type`; string, optional) — Record type.
              - one of `"CNAME"` · example: `"CNAME"`
          - `dns-records_MXRecord`
            - `settings` (`dns-records_MXRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_MXRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_MXRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_MXRecord.content`; string, optional) — A valid mail server hostname.
              - format: `hostname` · example: `"mx.example.com"`
            - `priority` (`dns-records_MXRecord.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
              - maximum: `65535` · minimum: `0` · example: `10`
            - `type` (`dns-records_MXRecord.type`; string, optional) — Record type.
              - one of `"MX"` · example: `"MX"`
          - `dns-records_NSRecord`
            - `settings` (`dns-records_NSRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_NSRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_NSRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_NSRecord.content`; string, optional) — A valid name server host name.
              - example: `"ns1.example.com"`
            - `type` (`dns-records_NSRecord.type`; string, optional) — Record type.
              - one of `"NS"` · example: `"NS"`
          - `dns-records_OPENPGPKEYRecord`
            - `settings` (`dns-records_OPENPGPKEYRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_OPENPGPKEYRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_OPENPGPKEYRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_OPENPGPKEYRecord.content`; string, optional) — A single Base64-encoded OpenPGP Transferable Public Key (RFC 4880 Section 11.1)
            - `type` (`dns-records_OPENPGPKEYRecord.type`; string, optional) — Record type.
              - one of `"OPENPGPKEY"` · example: `"OPENPGPKEY"`
          - `dns-records_PTRRecord`
            - `settings` (`dns-records_PTRRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_PTRRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_PTRRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_PTRRecord.content`; string, optional) — Domain name pointing to the address.
              - example: `"example.com"`
            - `type` (`dns-records_PTRRecord.type`; string, optional) — Record type.
              - one of `"PTR"` · example: `"PTR"`
          - `dns-records_TXTRecord`
            - `settings` (`dns-records_TXTRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_TXTRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_TXTRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_TXTRecord.content`; string, optional) — Text content for the record. The content must consist of quoted "character strings" (RFC 1035), each with a length of up to 255 bytes. Strings exceeding this allowed maximum length are automatically split. Learn more at <https://www.cloudflare.com/learning/dns/dns-records/dns-txt-record/>.
              - example: `"\"v=spf1 include:example.com -all\""`
            - `type` (`dns-records_TXTRecord.type`; string, optional) — Record type.
              - one of `"TXT"` · example: `"TXT"`
      - `dns-records_dns-record-with-data`
        - every option has:
          - `comment` (`<option>.comment`; string, optional) — Comments or notes about the DNS record. This field has no effect on DNS responses.
            - example: `"Domain verification record"`
          - `name` (`<option>.name`; string, optional) — Complete DNS record name, including the zone name, in Punycode.
            - maxLength: `255` · minLength: `1` · example: `"example.com"`
          - `proxied` (`<option>.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
            - default: `false` · example: `true`
          - `settings` (`<option>.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`<option>.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`<option>.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `tags` (`<option>.tags`; array of string, optional) — Custom tags for the DNS record. This field has no effect on DNS responses.
            - default: `[]`
          - `ttl` (`<option>.ttl`; dns-records\_ttl, optional) — Time To Live (TTL) of the DNS record in seconds. Setting to 1 means 'automatic'. Value must be between 60 and 86400, with the minimum reduced to 30 for Enterprise zones.
            - default: `1` · example: `3600`
            - any of the following:
              - `number`
              - `number`: one of `1`
        - one of the following, each adding:
          - `dns-records_CAARecord`
            - `content` (`dns-records_CAARecord.content`; string, optional) — Formatted CAA content. See 'data' to set CAA properties.
            - `data` (`dns-records_CAARecord.data`; object, optional) — Components of a CAA record.
              - `flags` (`dns-records_CAARecord.data.flags`; number, optional) — Flags for the CAA record.
                - maximum: `255` · minimum: `0` · example: `1`
              - `tag` (`dns-records_CAARecord.data.tag`; string, optional) — Name of the property controlled by this record (e.g.: issue, issuewild, iodef).
                - example: `"issue"`
              - `value` (`dns-records_CAARecord.data.value`; string, optional) — Value of the record. This field's semantics depend on the chosen tag.
            - `type` (`dns-records_CAARecord.type`; string, optional) — Record type.
              - one of `"CAA"` · example: `"CAA"`
          - `dns-records_CERTRecord`
            - `content` (`dns-records_CERTRecord.content`; string, optional) — Formatted CERT content. See 'data' to set CERT properties.
            - `data` (`dns-records_CERTRecord.data`; object, optional) — Components of a CERT record.
              - `algorithm` (`dns-records_CERTRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `8`
              - `certificate` (`dns-records_CERTRecord.data.certificate`; string, optional) — Certificate.
              - `key_tag` (`dns-records_CERTRecord.data.key_tag`; number, optional) — Key Tag.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `type` (`dns-records_CERTRecord.data.type`; number, optional) — Type.
                - maximum: `65535` · minimum: `0` · example: `9`
            - `type` (`dns-records_CERTRecord.type`; string, optional) — Record type.
              - one of `"CERT"` · example: `"CERT"`
          - `dns-records_DNSKEYRecord`
            - `content` (`dns-records_DNSKEYRecord.content`; string, optional) — Formatted DNSKEY content. See 'data' to set DNSKEY properties.
            - `data` (`dns-records_DNSKEYRecord.data`; object, optional) — Components of a DNSKEY record.
              - `algorithm` (`dns-records_DNSKEYRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `5`
              - `flags` (`dns-records_DNSKEYRecord.data.flags`; number, optional) — Flags.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `protocol` (`dns-records_DNSKEYRecord.data.protocol`; number, optional) — Protocol.
                - maximum: `255` · minimum: `0` · example: `3`
              - `public_key` (`dns-records_DNSKEYRecord.data.public_key`; string, optional) — Public Key.
            - `type` (`dns-records_DNSKEYRecord.type`; string, optional) — Record type.
              - one of `"DNSKEY"` · example: `"DNSKEY"`
          - `dns-records_DSRecord`
            - `content` (`dns-records_DSRecord.content`; string, optional) — Formatted DS content. See 'data' to set DS properties.
            - `data` (`dns-records_DSRecord.data`; object, optional) — Components of a DS record.
              - `algorithm` (`dns-records_DSRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `3`
              - `digest` (`dns-records_DSRecord.data.digest`; string, optional) — Digest.
              - `digest_type` (`dns-records_DSRecord.data.digest_type`; number, optional) — Digest Type.
                - maximum: `255` · minimum: `0` · example: `1`
              - `key_tag` (`dns-records_DSRecord.data.key_tag`; number, optional) — Key Tag.
                - maximum: `65535` · minimum: `0` · example: `1`
            - `type` (`dns-records_DSRecord.type`; string, optional) — Record type.
              - one of `"DS"` · example: `"DS"`
          - `dns-records_HTTPSRecord`
            - `content` (`dns-records_HTTPSRecord.content`; string, optional) — Formatted HTTPS content. See 'data' to set HTTPS properties.
            - `data` (`dns-records_HTTPSRecord.data`; object, optional) — Components of a HTTPS record.
              - `priority` (`dns-records_HTTPSRecord.data.priority`; number, optional) — Priority.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `target` (`dns-records_HTTPSRecord.data.target`; string, optional) — Target.
                - example: `"."`
              - `value` (`dns-records_HTTPSRecord.data.value`; string, optional) — Value.
                - example: `"alpn=\"h3,h2\" ipv4hint=\"127.0.0.1\" ipv6hint=\"::1\""`
            - `type` (`dns-records_HTTPSRecord.type`; string, optional) — Record type.
              - one of `"HTTPS"` · example: `"HTTPS"`
          - `dns-records_LOCRecord`
            - `content` (`dns-records_LOCRecord.content`; string, optional) — Formatted LOC content. See 'data' to set LOC properties.
              - example: `"IN LOC 37 46 46 N 122 23 35 W 0m 100m 0m 0m"`
            - `data` (`dns-records_LOCRecord.data`; object, optional) — Components of a LOC record.
              - `altitude` (`dns-records_LOCRecord.data.altitude`; number, optional) — Altitude of location in meters.
                - maximum: `42849672.95` · minimum: `-100000` · example: `0`
              - `lat_degrees` (`dns-records_LOCRecord.data.lat_degrees`; number, optional) — Degrees of latitude.
                - maximum: `90` · minimum: `0` · example: `37`
              - `lat_direction` (`dns-records_LOCRecord.data.lat_direction`; string, optional) — Latitude direction.
                - one of `"N"`, `"S"` · example: `"N"`
              - `lat_minutes` (`dns-records_LOCRecord.data.lat_minutes`; number, optional) — Minutes of latitude.
                - maximum: `59` · minimum: `0` · example: `46`
              - `lat_seconds` (`dns-records_LOCRecord.data.lat_seconds`; number, optional) — Seconds of latitude.
                - maximum: `59.999` · minimum: `0` · example: `46`
              - `long_degrees` (`dns-records_LOCRecord.data.long_degrees`; number, optional) — Degrees of longitude.
                - maximum: `180` · minimum: `0` · example: `122`
              - `long_direction` (`dns-records_LOCRecord.data.long_direction`; string, optional) — Longitude direction.
                - one of `"E"`, `"W"` · example: `"W"`
              - `long_minutes` (`dns-records_LOCRecord.data.long_minutes`; number, optional) — Minutes of longitude.
                - maximum: `59` · minimum: `0` · example: `23`
              - `long_seconds` (`dns-records_LOCRecord.data.long_seconds`; number, optional) — Seconds of longitude.
                - maximum: `59.999` · minimum: `0` · example: `35`
              - `precision_horz` (`dns-records_LOCRecord.data.precision_horz`; number, optional) — Horizontal precision of location.
                - maximum: `90000000` · minimum: `0` · example: `0`
              - `precision_vert` (`dns-records_LOCRecord.data.precision_vert`; number, optional) — Vertical precision of location.
                - maximum: `90000000` · minimum: `0` · example: `0`
              - `size` (`dns-records_LOCRecord.data.size`; number, optional) — Size of location in meters.
                - maximum: `90000000` · minimum: `0` · example: `100`
            - `type` (`dns-records_LOCRecord.type`; string, optional) — Record type.
              - one of `"LOC"` · example: `"LOC"`
          - `dns-records_NAPTRRecord`
            - `content` (`dns-records_NAPTRRecord.content`; string, optional) — Formatted NAPTR content. See 'data' to set NAPTR properties.
            - `data` (`dns-records_NAPTRRecord.data`; object, optional) — Components of a NAPTR record.
              - `flags` (`dns-records_NAPTRRecord.data.flags`; string, optional) — Flags.
              - `order` (`dns-records_NAPTRRecord.data.order`; number, optional) — Order.
                - maximum: `65535` · minimum: `0` · example: `100`
              - `preference` (`dns-records_NAPTRRecord.data.preference`; number, optional) — Preference.
                - maximum: `65535` · minimum: `0` · example: `10`
              - `regex` (`dns-records_NAPTRRecord.data.regex`; string, optional) — Regex.
              - `replacement` (`dns-records_NAPTRRecord.data.replacement`; string, optional) — Replacement.
              - `service` (`dns-records_NAPTRRecord.data.service`; string, optional) — Service.
            - `type` (`dns-records_NAPTRRecord.type`; string, optional) — Record type.
              - one of `"NAPTR"` · example: `"NAPTR"`
          - `dns-records_SMIMEARecord`
            - `content` (`dns-records_SMIMEARecord.content`; string, optional) — Formatted SMIMEA content. See 'data' to set SMIMEA properties.
            - `data` (`dns-records_SMIMEARecord.data`; object, optional) — Components of a SMIMEA record.
              - `certificate` (`dns-records_SMIMEARecord.data.certificate`; string, optional) — Certificate.
              - `matching_type` (`dns-records_SMIMEARecord.data.matching_type`; number, optional) — Matching Type.
                - maximum: `255` · minimum: `0` · example: `0`
              - `selector` (`dns-records_SMIMEARecord.data.selector`; number, optional) — Selector.
                - maximum: `255` · minimum: `0` · example: `0`
              - `usage` (`dns-records_SMIMEARecord.data.usage`; number, optional) — Usage.
                - maximum: `255` · minimum: `0` · example: `3`
            - `type` (`dns-records_SMIMEARecord.type`; string, optional) — Record type.
              - one of `"SMIMEA"` · example: `"SMIMEA"`
          - `dns-records_SRVRecord`
            - `content` (`dns-records_SRVRecord.content`; string, optional) — Priority, weight, port, and SRV target. See 'data' for setting the individual component values.
              - example: `"10 IN SRV 5 8806 example.com."`
            - `data` (`dns-records_SRVRecord.data`; object, optional) — Components of a SRV record.
              - `port` (`dns-records_SRVRecord.data.port`; number, optional) — The port of the service.
                - maximum: `65535` · minimum: `0` · example: `8806`
              - `priority` (`dns-records_SRVRecord.data.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
                - maximum: `65535` · minimum: `0` · example: `10`
              - `target` (`dns-records_SRVRecord.data.target`; string, optional) — A valid hostname.
                - format: `hostname` · example: `"example.com"`
              - `weight` (`dns-records_SRVRecord.data.weight`; number, optional) — The record weight.
                - maximum: `65535` · minimum: `0` · example: `5`
            - `type` (`dns-records_SRVRecord.type`; string, optional) — Record type.
              - one of `"SRV"` · example: `"SRV"`
          - `dns-records_SSHFPRecord`
            - `content` (`dns-records_SSHFPRecord.content`; string, optional) — Formatted SSHFP content. See 'data' to set SSHFP properties.
            - `data` (`dns-records_SSHFPRecord.data`; object, optional) — Components of a SSHFP record.
              - `algorithm` (`dns-records_SSHFPRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `2`
              - `fingerprint` (`dns-records_SSHFPRecord.data.fingerprint`; string, optional) — Fingerprint.
              - `type` (`dns-records_SSHFPRecord.data.type`; number, optional) — Type.
                - maximum: `255` · minimum: `0` · example: `1`
            - `type` (`dns-records_SSHFPRecord.type`; string, optional) — Record type.
              - one of `"SSHFP"` · example: `"SSHFP"`
          - `dns-records_SVCBRecord`
            - `content` (`dns-records_SVCBRecord.content`; string, optional) — Formatted SVCB content. See 'data' to set SVCB properties.
            - `data` (`dns-records_SVCBRecord.data`; object, optional) — Components of a SVCB record.
              - `priority` (`dns-records_SVCBRecord.data.priority`; number, optional) — Priority.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `target` (`dns-records_SVCBRecord.data.target`; string, optional) — Target.
                - example: `"."`
              - `value` (`dns-records_SVCBRecord.data.value`; string, optional) — Value.
                - example: `"alpn=\"h3,h2\" ipv4hint=\"127.0.0.1\" ipv6hint=\"::1\""`
            - `type` (`dns-records_SVCBRecord.type`; string, optional) — Record type.
              - one of `"SVCB"` · example: `"SVCB"`
          - `dns-records_TLSARecord`
            - `content` (`dns-records_TLSARecord.content`; string, optional) — Formatted TLSA content. See 'data' to set TLSA properties.
            - `data` (`dns-records_TLSARecord.data`; object, optional) — Components of a TLSA record.
              - `certificate` (`dns-records_TLSARecord.data.certificate`; string, optional) — Certificate.
              - `matching_type` (`dns-records_TLSARecord.data.matching_type`; number, optional) — Matching Type.
                - maximum: `255` · minimum: `0` · example: `1`
              - `selector` (`dns-records_TLSARecord.data.selector`; number, optional) — Selector.
                - maximum: `255` · minimum: `0` · example: `0`
              - `usage` (`dns-records_TLSARecord.data.usage`; number, optional) — Usage.
                - maximum: `255` · minimum: `0` · example: `0`
            - `type` (`dns-records_TLSARecord.type`; string, optional) — Record type.
              - one of `"TLSA"` · example: `"TLSA"`
          - `dns-records_URIRecord`
            - `content` (`dns-records_URIRecord.content`; string, optional) — Formatted URI content. See 'data' to set URI properties.
            - `data` (`dns-records_URIRecord.data`; object, optional) — Components of a URI record.
              - `target` (`dns-records_URIRecord.data.target`; string, optional) — The record content.
                - example: `"http://example.com/example.html"`
              - `weight` (`dns-records_URIRecord.data.weight`; number, optional) — The record weight.
                - maximum: `65535` · minimum: `0` · example: `20`
            - `priority` (`dns-records_URIRecord.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
              - maximum: `65535` · minimum: `0` · example: `10`
            - `type` (`dns-records_URIRecord.type`; string, optional) — Record type.
              - one of `"URI"` · example: `"URI"`
  - `patches` (`dns-records-for-a-zone-batch-dns-records.response.200.result.patches`; array of dns-records\_dns-record-response, optional)
    - `created_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.patches.created_on`; string, required) — When the record was created.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `id` (`dns-records-for-a-zone-batch-dns-records.response.200.result.patches.id`; string, required) — Identifier.
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `meta` (`dns-records-for-a-zone-batch-dns-records.response.200.result.patches.meta`; object, required) — Extra Cloudflare-specific metadata about the record.
      - `dead_glue` (`dns-records-for-a-zone-batch-dns-records.response.200.result.patches.meta.dead_glue`; boolean, optional) — Whether this glue record is not served because a shallower NS delegation takes precedence over the deeper delegation that needs it. Present only when true; reachable glue carries only `is_glue`. See [Unreachable glue records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records#unreachable-glue-records).
        - example: `true`
      - `is_glue` (`dns-records-for-a-zone-batch-dns-records.response.200.result.patches.meta.is_glue`; boolean, optional) — Whether this A or AAAA record is glue for a subdomain NS delegation. See [Glue records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records#glue-records).
        - example: `true`
      - `shadowed_by` (`dns-records-for-a-zone-batch-dns-records.response.200.result.patches.meta.shadowed_by`; array of string, optional) — IDs of the NS records that shadow this record. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
      - `shadowed_records_count` (`dns-records-for-a-zone-batch-dns-records.response.200.result.patches.meta.shadowed_records_count`; integer, optional) — Number of records shadowed by this NS delegation. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
        - maximum: `10000` · minimum: `0` · example: `42`
    - `modified_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.patches.modified_on`; string, required) — When the record was last modified.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `proxiable` (`dns-records-for-a-zone-batch-dns-records.response.200.result.patches.proxiable`; boolean, required) — Whether the record can be proxied by Cloudflare or not.
      - example: `true`
    - `comment_modified_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.patches.comment_modified_on`; string, optional) — When the record comment was last modified. Omitted if there is no comment.
      - format: `date-time` · example: `"2024-01-01T05:20:00.12345Z"`
    - `tags_modified_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.patches.tags_modified_on`; string, optional) — When the record tags were last modified. Omitted if there are no tags.
      - format: `date-time` · example: `"2025-01-01T05:20:00.12345Z"`
    - and any of the following:
      - `dns-records_dns-record-without-data`
        - every option has:
          - `comment` (`<option>.comment`; string, optional) — Comments or notes about the DNS record. This field has no effect on DNS responses.
            - example: `"Domain verification record"`
          - `name` (`<option>.name`; string, optional) — Complete DNS record name, including the zone name, in Punycode.
            - maxLength: `255` · minLength: `1` · example: `"example.com"`
          - `proxied` (`<option>.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
            - default: `false` · example: `true`
          - `tags` (`<option>.tags`; array of string, optional) — Custom tags for the DNS record. This field has no effect on DNS responses.
            - default: `[]`
          - `ttl` (`<option>.ttl`; dns-records\_ttl, optional) — Time To Live (TTL) of the DNS record in seconds. Setting to 1 means 'automatic'. Value must be between 60 and 86400, with the minimum reduced to 30 for Enterprise zones.
            - default: `1` · example: `3600`
            - any of the following:
              - `number`
              - `number`: one of `1`
        - one of the following, each adding:
          - `dns-records_ARecord`
            - `settings` (`dns-records_ARecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_ARecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_ARecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_ARecord.content`; string, optional) — A valid IPv4 address.
              - format: `ipv4` · example: `"198.51.100.4"`
            - `private_routing` (`dns-records_ARecord.private_routing`; boolean, optional) — Enables private network routing to the origin.
              - default: `false` · example: `true`
            - `type` (`dns-records_ARecord.type`; string, optional) — Record type.
              - one of `"A"` · example: `"A"`
          - `dns-records_AAAARecord`
            - `settings` (`dns-records_AAAARecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_AAAARecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_AAAARecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_AAAARecord.content`; string, optional) — A valid IPv6 address.
              - format: `ipv6` · example: `"2400:cb00:2049::1"`
            - `private_routing` (`dns-records_AAAARecord.private_routing`; boolean, optional) — Enables private network routing to the origin.
              - default: `false` · example: `true`
            - `type` (`dns-records_AAAARecord.type`; string, optional) — Record type.
              - one of `"AAAA"` · example: `"AAAA"`
          - `dns-records_CNAMERecord`
            - `settings` (`dns-records_CNAMERecord.settings`; object, optional)
              - `flatten_cname` (`dns-records_CNAMERecord.settings.flatten_cname`; boolean, optional) — If enabled, causes the CNAME record to be resolved externally and the resulting address records (e.g., A and AAAA) to be returned instead of the CNAME record itself. This setting is unavailable for proxied records, since they are always flattened.
                - default: `false` · example: `true`
            - `content` (`dns-records_CNAMERecord.content`; string, optional) — A valid hostname. Must not match the record's name.
            - `type` (`dns-records_CNAMERecord.type`; string, optional) — Record type.
              - one of `"CNAME"` · example: `"CNAME"`
          - `dns-records_MXRecord`
            - `settings` (`dns-records_MXRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_MXRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_MXRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_MXRecord.content`; string, optional) — A valid mail server hostname.
              - format: `hostname` · example: `"mx.example.com"`
            - `priority` (`dns-records_MXRecord.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
              - maximum: `65535` · minimum: `0` · example: `10`
            - `type` (`dns-records_MXRecord.type`; string, optional) — Record type.
              - one of `"MX"` · example: `"MX"`
          - `dns-records_NSRecord`
            - `settings` (`dns-records_NSRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_NSRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_NSRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_NSRecord.content`; string, optional) — A valid name server host name.
              - example: `"ns1.example.com"`
            - `type` (`dns-records_NSRecord.type`; string, optional) — Record type.
              - one of `"NS"` · example: `"NS"`
          - `dns-records_OPENPGPKEYRecord`
            - `settings` (`dns-records_OPENPGPKEYRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_OPENPGPKEYRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_OPENPGPKEYRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_OPENPGPKEYRecord.content`; string, optional) — A single Base64-encoded OpenPGP Transferable Public Key (RFC 4880 Section 11.1)
            - `type` (`dns-records_OPENPGPKEYRecord.type`; string, optional) — Record type.
              - one of `"OPENPGPKEY"` · example: `"OPENPGPKEY"`
          - `dns-records_PTRRecord`
            - `settings` (`dns-records_PTRRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_PTRRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_PTRRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_PTRRecord.content`; string, optional) — Domain name pointing to the address.
              - example: `"example.com"`
            - `type` (`dns-records_PTRRecord.type`; string, optional) — Record type.
              - one of `"PTR"` · example: `"PTR"`
          - `dns-records_TXTRecord`
            - `settings` (`dns-records_TXTRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_TXTRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_TXTRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_TXTRecord.content`; string, optional) — Text content for the record. The content must consist of quoted "character strings" (RFC 1035), each with a length of up to 255 bytes. Strings exceeding this allowed maximum length are automatically split. Learn more at <https://www.cloudflare.com/learning/dns/dns-records/dns-txt-record/>.
              - example: `"\"v=spf1 include:example.com -all\""`
            - `type` (`dns-records_TXTRecord.type`; string, optional) — Record type.
              - one of `"TXT"` · example: `"TXT"`
      - `dns-records_dns-record-with-data`
        - every option has:
          - `comment` (`<option>.comment`; string, optional) — Comments or notes about the DNS record. This field has no effect on DNS responses.
            - example: `"Domain verification record"`
          - `name` (`<option>.name`; string, optional) — Complete DNS record name, including the zone name, in Punycode.
            - maxLength: `255` · minLength: `1` · example: `"example.com"`
          - `proxied` (`<option>.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
            - default: `false` · example: `true`
          - `settings` (`<option>.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`<option>.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`<option>.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `tags` (`<option>.tags`; array of string, optional) — Custom tags for the DNS record. This field has no effect on DNS responses.
            - default: `[]`
          - `ttl` (`<option>.ttl`; dns-records\_ttl, optional) — Time To Live (TTL) of the DNS record in seconds. Setting to 1 means 'automatic'. Value must be between 60 and 86400, with the minimum reduced to 30 for Enterprise zones.
            - default: `1` · example: `3600`
            - any of the following:
              - `number`
              - `number`: one of `1`
        - one of the following, each adding:
          - `dns-records_CAARecord`
            - `content` (`dns-records_CAARecord.content`; string, optional) — Formatted CAA content. See 'data' to set CAA properties.
            - `data` (`dns-records_CAARecord.data`; object, optional) — Components of a CAA record.
              - `flags` (`dns-records_CAARecord.data.flags`; number, optional) — Flags for the CAA record.
                - maximum: `255` · minimum: `0` · example: `1`
              - `tag` (`dns-records_CAARecord.data.tag`; string, optional) — Name of the property controlled by this record (e.g.: issue, issuewild, iodef).
                - example: `"issue"`
              - `value` (`dns-records_CAARecord.data.value`; string, optional) — Value of the record. This field's semantics depend on the chosen tag.
            - `type` (`dns-records_CAARecord.type`; string, optional) — Record type.
              - one of `"CAA"` · example: `"CAA"`
          - `dns-records_CERTRecord`
            - `content` (`dns-records_CERTRecord.content`; string, optional) — Formatted CERT content. See 'data' to set CERT properties.
            - `data` (`dns-records_CERTRecord.data`; object, optional) — Components of a CERT record.
              - `algorithm` (`dns-records_CERTRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `8`
              - `certificate` (`dns-records_CERTRecord.data.certificate`; string, optional) — Certificate.
              - `key_tag` (`dns-records_CERTRecord.data.key_tag`; number, optional) — Key Tag.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `type` (`dns-records_CERTRecord.data.type`; number, optional) — Type.
                - maximum: `65535` · minimum: `0` · example: `9`
            - `type` (`dns-records_CERTRecord.type`; string, optional) — Record type.
              - one of `"CERT"` · example: `"CERT"`
          - `dns-records_DNSKEYRecord`
            - `content` (`dns-records_DNSKEYRecord.content`; string, optional) — Formatted DNSKEY content. See 'data' to set DNSKEY properties.
            - `data` (`dns-records_DNSKEYRecord.data`; object, optional) — Components of a DNSKEY record.
              - `algorithm` (`dns-records_DNSKEYRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `5`
              - `flags` (`dns-records_DNSKEYRecord.data.flags`; number, optional) — Flags.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `protocol` (`dns-records_DNSKEYRecord.data.protocol`; number, optional) — Protocol.
                - maximum: `255` · minimum: `0` · example: `3`
              - `public_key` (`dns-records_DNSKEYRecord.data.public_key`; string, optional) — Public Key.
            - `type` (`dns-records_DNSKEYRecord.type`; string, optional) — Record type.
              - one of `"DNSKEY"` · example: `"DNSKEY"`
          - `dns-records_DSRecord`
            - `content` (`dns-records_DSRecord.content`; string, optional) — Formatted DS content. See 'data' to set DS properties.
            - `data` (`dns-records_DSRecord.data`; object, optional) — Components of a DS record.
              - `algorithm` (`dns-records_DSRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `3`
              - `digest` (`dns-records_DSRecord.data.digest`; string, optional) — Digest.
              - `digest_type` (`dns-records_DSRecord.data.digest_type`; number, optional) — Digest Type.
                - maximum: `255` · minimum: `0` · example: `1`
              - `key_tag` (`dns-records_DSRecord.data.key_tag`; number, optional) — Key Tag.
                - maximum: `65535` · minimum: `0` · example: `1`
            - `type` (`dns-records_DSRecord.type`; string, optional) — Record type.
              - one of `"DS"` · example: `"DS"`
          - `dns-records_HTTPSRecord`
            - `content` (`dns-records_HTTPSRecord.content`; string, optional) — Formatted HTTPS content. See 'data' to set HTTPS properties.
            - `data` (`dns-records_HTTPSRecord.data`; object, optional) — Components of a HTTPS record.
              - `priority` (`dns-records_HTTPSRecord.data.priority`; number, optional) — Priority.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `target` (`dns-records_HTTPSRecord.data.target`; string, optional) — Target.
                - example: `"."`
              - `value` (`dns-records_HTTPSRecord.data.value`; string, optional) — Value.
                - example: `"alpn=\"h3,h2\" ipv4hint=\"127.0.0.1\" ipv6hint=\"::1\""`
            - `type` (`dns-records_HTTPSRecord.type`; string, optional) — Record type.
              - one of `"HTTPS"` · example: `"HTTPS"`
          - `dns-records_LOCRecord`
            - `content` (`dns-records_LOCRecord.content`; string, optional) — Formatted LOC content. See 'data' to set LOC properties.
              - example: `"IN LOC 37 46 46 N 122 23 35 W 0m 100m 0m 0m"`
            - `data` (`dns-records_LOCRecord.data`; object, optional) — Components of a LOC record.
              - `altitude` (`dns-records_LOCRecord.data.altitude`; number, optional) — Altitude of location in meters.
                - maximum: `42849672.95` · minimum: `-100000` · example: `0`
              - `lat_degrees` (`dns-records_LOCRecord.data.lat_degrees`; number, optional) — Degrees of latitude.
                - maximum: `90` · minimum: `0` · example: `37`
              - `lat_direction` (`dns-records_LOCRecord.data.lat_direction`; string, optional) — Latitude direction.
                - one of `"N"`, `"S"` · example: `"N"`
              - `lat_minutes` (`dns-records_LOCRecord.data.lat_minutes`; number, optional) — Minutes of latitude.
                - maximum: `59` · minimum: `0` · example: `46`
              - `lat_seconds` (`dns-records_LOCRecord.data.lat_seconds`; number, optional) — Seconds of latitude.
                - maximum: `59.999` · minimum: `0` · example: `46`
              - `long_degrees` (`dns-records_LOCRecord.data.long_degrees`; number, optional) — Degrees of longitude.
                - maximum: `180` · minimum: `0` · example: `122`
              - `long_direction` (`dns-records_LOCRecord.data.long_direction`; string, optional) — Longitude direction.
                - one of `"E"`, `"W"` · example: `"W"`
              - `long_minutes` (`dns-records_LOCRecord.data.long_minutes`; number, optional) — Minutes of longitude.
                - maximum: `59` · minimum: `0` · example: `23`
              - `long_seconds` (`dns-records_LOCRecord.data.long_seconds`; number, optional) — Seconds of longitude.
                - maximum: `59.999` · minimum: `0` · example: `35`
              - `precision_horz` (`dns-records_LOCRecord.data.precision_horz`; number, optional) — Horizontal precision of location.
                - maximum: `90000000` · minimum: `0` · example: `0`
              - `precision_vert` (`dns-records_LOCRecord.data.precision_vert`; number, optional) — Vertical precision of location.
                - maximum: `90000000` · minimum: `0` · example: `0`
              - `size` (`dns-records_LOCRecord.data.size`; number, optional) — Size of location in meters.
                - maximum: `90000000` · minimum: `0` · example: `100`
            - `type` (`dns-records_LOCRecord.type`; string, optional) — Record type.
              - one of `"LOC"` · example: `"LOC"`
          - `dns-records_NAPTRRecord`
            - `content` (`dns-records_NAPTRRecord.content`; string, optional) — Formatted NAPTR content. See 'data' to set NAPTR properties.
            - `data` (`dns-records_NAPTRRecord.data`; object, optional) — Components of a NAPTR record.
              - `flags` (`dns-records_NAPTRRecord.data.flags`; string, optional) — Flags.
              - `order` (`dns-records_NAPTRRecord.data.order`; number, optional) — Order.
                - maximum: `65535` · minimum: `0` · example: `100`
              - `preference` (`dns-records_NAPTRRecord.data.preference`; number, optional) — Preference.
                - maximum: `65535` · minimum: `0` · example: `10`
              - `regex` (`dns-records_NAPTRRecord.data.regex`; string, optional) — Regex.
              - `replacement` (`dns-records_NAPTRRecord.data.replacement`; string, optional) — Replacement.
              - `service` (`dns-records_NAPTRRecord.data.service`; string, optional) — Service.
            - `type` (`dns-records_NAPTRRecord.type`; string, optional) — Record type.
              - one of `"NAPTR"` · example: `"NAPTR"`
          - `dns-records_SMIMEARecord`
            - `content` (`dns-records_SMIMEARecord.content`; string, optional) — Formatted SMIMEA content. See 'data' to set SMIMEA properties.
            - `data` (`dns-records_SMIMEARecord.data`; object, optional) — Components of a SMIMEA record.
              - `certificate` (`dns-records_SMIMEARecord.data.certificate`; string, optional) — Certificate.
              - `matching_type` (`dns-records_SMIMEARecord.data.matching_type`; number, optional) — Matching Type.
                - maximum: `255` · minimum: `0` · example: `0`
              - `selector` (`dns-records_SMIMEARecord.data.selector`; number, optional) — Selector.
                - maximum: `255` · minimum: `0` · example: `0`
              - `usage` (`dns-records_SMIMEARecord.data.usage`; number, optional) — Usage.
                - maximum: `255` · minimum: `0` · example: `3`
            - `type` (`dns-records_SMIMEARecord.type`; string, optional) — Record type.
              - one of `"SMIMEA"` · example: `"SMIMEA"`
          - `dns-records_SRVRecord`
            - `content` (`dns-records_SRVRecord.content`; string, optional) — Priority, weight, port, and SRV target. See 'data' for setting the individual component values.
              - example: `"10 IN SRV 5 8806 example.com."`
            - `data` (`dns-records_SRVRecord.data`; object, optional) — Components of a SRV record.
              - `port` (`dns-records_SRVRecord.data.port`; number, optional) — The port of the service.
                - maximum: `65535` · minimum: `0` · example: `8806`
              - `priority` (`dns-records_SRVRecord.data.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
                - maximum: `65535` · minimum: `0` · example: `10`
              - `target` (`dns-records_SRVRecord.data.target`; string, optional) — A valid hostname.
                - format: `hostname` · example: `"example.com"`
              - `weight` (`dns-records_SRVRecord.data.weight`; number, optional) — The record weight.
                - maximum: `65535` · minimum: `0` · example: `5`
            - `type` (`dns-records_SRVRecord.type`; string, optional) — Record type.
              - one of `"SRV"` · example: `"SRV"`
          - `dns-records_SSHFPRecord`
            - `content` (`dns-records_SSHFPRecord.content`; string, optional) — Formatted SSHFP content. See 'data' to set SSHFP properties.
            - `data` (`dns-records_SSHFPRecord.data`; object, optional) — Components of a SSHFP record.
              - `algorithm` (`dns-records_SSHFPRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `2`
              - `fingerprint` (`dns-records_SSHFPRecord.data.fingerprint`; string, optional) — Fingerprint.
              - `type` (`dns-records_SSHFPRecord.data.type`; number, optional) — Type.
                - maximum: `255` · minimum: `0` · example: `1`
            - `type` (`dns-records_SSHFPRecord.type`; string, optional) — Record type.
              - one of `"SSHFP"` · example: `"SSHFP"`
          - `dns-records_SVCBRecord`
            - `content` (`dns-records_SVCBRecord.content`; string, optional) — Formatted SVCB content. See 'data' to set SVCB properties.
            - `data` (`dns-records_SVCBRecord.data`; object, optional) — Components of a SVCB record.
              - `priority` (`dns-records_SVCBRecord.data.priority`; number, optional) — Priority.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `target` (`dns-records_SVCBRecord.data.target`; string, optional) — Target.
                - example: `"."`
              - `value` (`dns-records_SVCBRecord.data.value`; string, optional) — Value.
                - example: `"alpn=\"h3,h2\" ipv4hint=\"127.0.0.1\" ipv6hint=\"::1\""`
            - `type` (`dns-records_SVCBRecord.type`; string, optional) — Record type.
              - one of `"SVCB"` · example: `"SVCB"`
          - `dns-records_TLSARecord`
            - `content` (`dns-records_TLSARecord.content`; string, optional) — Formatted TLSA content. See 'data' to set TLSA properties.
            - `data` (`dns-records_TLSARecord.data`; object, optional) — Components of a TLSA record.
              - `certificate` (`dns-records_TLSARecord.data.certificate`; string, optional) — Certificate.
              - `matching_type` (`dns-records_TLSARecord.data.matching_type`; number, optional) — Matching Type.
                - maximum: `255` · minimum: `0` · example: `1`
              - `selector` (`dns-records_TLSARecord.data.selector`; number, optional) — Selector.
                - maximum: `255` · minimum: `0` · example: `0`
              - `usage` (`dns-records_TLSARecord.data.usage`; number, optional) — Usage.
                - maximum: `255` · minimum: `0` · example: `0`
            - `type` (`dns-records_TLSARecord.type`; string, optional) — Record type.
              - one of `"TLSA"` · example: `"TLSA"`
          - `dns-records_URIRecord`
            - `content` (`dns-records_URIRecord.content`; string, optional) — Formatted URI content. See 'data' to set URI properties.
            - `data` (`dns-records_URIRecord.data`; object, optional) — Components of a URI record.
              - `target` (`dns-records_URIRecord.data.target`; string, optional) — The record content.
                - example: `"http://example.com/example.html"`
              - `weight` (`dns-records_URIRecord.data.weight`; number, optional) — The record weight.
                - maximum: `65535` · minimum: `0` · example: `20`
            - `priority` (`dns-records_URIRecord.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
              - maximum: `65535` · minimum: `0` · example: `10`
            - `type` (`dns-records_URIRecord.type`; string, optional) — Record type.
              - one of `"URI"` · example: `"URI"`
  - `posts` (`dns-records-for-a-zone-batch-dns-records.response.200.result.posts`; array of dns-records\_dns-record-response, optional)
    - `created_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.posts.created_on`; string, required) — When the record was created.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `id` (`dns-records-for-a-zone-batch-dns-records.response.200.result.posts.id`; string, required) — Identifier.
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `meta` (`dns-records-for-a-zone-batch-dns-records.response.200.result.posts.meta`; object, required) — Extra Cloudflare-specific metadata about the record.
      - `dead_glue` (`dns-records-for-a-zone-batch-dns-records.response.200.result.posts.meta.dead_glue`; boolean, optional) — Whether this glue record is not served because a shallower NS delegation takes precedence over the deeper delegation that needs it. Present only when true; reachable glue carries only `is_glue`. See [Unreachable glue records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records#unreachable-glue-records).
        - example: `true`
      - `is_glue` (`dns-records-for-a-zone-batch-dns-records.response.200.result.posts.meta.is_glue`; boolean, optional) — Whether this A or AAAA record is glue for a subdomain NS delegation. See [Glue records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records#glue-records).
        - example: `true`
      - `shadowed_by` (`dns-records-for-a-zone-batch-dns-records.response.200.result.posts.meta.shadowed_by`; array of string, optional) — IDs of the NS records that shadow this record. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
      - `shadowed_records_count` (`dns-records-for-a-zone-batch-dns-records.response.200.result.posts.meta.shadowed_records_count`; integer, optional) — Number of records shadowed by this NS delegation. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
        - maximum: `10000` · minimum: `0` · example: `42`
    - `modified_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.posts.modified_on`; string, required) — When the record was last modified.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `proxiable` (`dns-records-for-a-zone-batch-dns-records.response.200.result.posts.proxiable`; boolean, required) — Whether the record can be proxied by Cloudflare or not.
      - example: `true`
    - `comment_modified_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.posts.comment_modified_on`; string, optional) — When the record comment was last modified. Omitted if there is no comment.
      - format: `date-time` · example: `"2024-01-01T05:20:00.12345Z"`
    - `tags_modified_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.posts.tags_modified_on`; string, optional) — When the record tags were last modified. Omitted if there are no tags.
      - format: `date-time` · example: `"2025-01-01T05:20:00.12345Z"`
    - and any of the following:
      - `dns-records_dns-record-without-data`
        - every option has:
          - `comment` (`<option>.comment`; string, optional) — Comments or notes about the DNS record. This field has no effect on DNS responses.
            - example: `"Domain verification record"`
          - `name` (`<option>.name`; string, optional) — Complete DNS record name, including the zone name, in Punycode.
            - maxLength: `255` · minLength: `1` · example: `"example.com"`
          - `proxied` (`<option>.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
            - default: `false` · example: `true`
          - `tags` (`<option>.tags`; array of string, optional) — Custom tags for the DNS record. This field has no effect on DNS responses.
            - default: `[]`
          - `ttl` (`<option>.ttl`; dns-records\_ttl, optional) — Time To Live (TTL) of the DNS record in seconds. Setting to 1 means 'automatic'. Value must be between 60 and 86400, with the minimum reduced to 30 for Enterprise zones.
            - default: `1` · example: `3600`
            - any of the following:
              - `number`
              - `number`: one of `1`
        - one of the following, each adding:
          - `dns-records_ARecord`
            - `settings` (`dns-records_ARecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_ARecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_ARecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_ARecord.content`; string, optional) — A valid IPv4 address.
              - format: `ipv4` · example: `"198.51.100.4"`
            - `private_routing` (`dns-records_ARecord.private_routing`; boolean, optional) — Enables private network routing to the origin.
              - default: `false` · example: `true`
            - `type` (`dns-records_ARecord.type`; string, optional) — Record type.
              - one of `"A"` · example: `"A"`
          - `dns-records_AAAARecord`
            - `settings` (`dns-records_AAAARecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_AAAARecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_AAAARecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_AAAARecord.content`; string, optional) — A valid IPv6 address.
              - format: `ipv6` · example: `"2400:cb00:2049::1"`
            - `private_routing` (`dns-records_AAAARecord.private_routing`; boolean, optional) — Enables private network routing to the origin.
              - default: `false` · example: `true`
            - `type` (`dns-records_AAAARecord.type`; string, optional) — Record type.
              - one of `"AAAA"` · example: `"AAAA"`
          - `dns-records_CNAMERecord`
            - `settings` (`dns-records_CNAMERecord.settings`; object, optional)
              - `flatten_cname` (`dns-records_CNAMERecord.settings.flatten_cname`; boolean, optional) — If enabled, causes the CNAME record to be resolved externally and the resulting address records (e.g., A and AAAA) to be returned instead of the CNAME record itself. This setting is unavailable for proxied records, since they are always flattened.
                - default: `false` · example: `true`
            - `content` (`dns-records_CNAMERecord.content`; string, optional) — A valid hostname. Must not match the record's name.
            - `type` (`dns-records_CNAMERecord.type`; string, optional) — Record type.
              - one of `"CNAME"` · example: `"CNAME"`
          - `dns-records_MXRecord`
            - `settings` (`dns-records_MXRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_MXRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_MXRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_MXRecord.content`; string, optional) — A valid mail server hostname.
              - format: `hostname` · example: `"mx.example.com"`
            - `priority` (`dns-records_MXRecord.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
              - maximum: `65535` · minimum: `0` · example: `10`
            - `type` (`dns-records_MXRecord.type`; string, optional) — Record type.
              - one of `"MX"` · example: `"MX"`
          - `dns-records_NSRecord`
            - `settings` (`dns-records_NSRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_NSRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_NSRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_NSRecord.content`; string, optional) — A valid name server host name.
              - example: `"ns1.example.com"`
            - `type` (`dns-records_NSRecord.type`; string, optional) — Record type.
              - one of `"NS"` · example: `"NS"`
          - `dns-records_OPENPGPKEYRecord`
            - `settings` (`dns-records_OPENPGPKEYRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_OPENPGPKEYRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_OPENPGPKEYRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_OPENPGPKEYRecord.content`; string, optional) — A single Base64-encoded OpenPGP Transferable Public Key (RFC 4880 Section 11.1)
            - `type` (`dns-records_OPENPGPKEYRecord.type`; string, optional) — Record type.
              - one of `"OPENPGPKEY"` · example: `"OPENPGPKEY"`
          - `dns-records_PTRRecord`
            - `settings` (`dns-records_PTRRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_PTRRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_PTRRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_PTRRecord.content`; string, optional) — Domain name pointing to the address.
              - example: `"example.com"`
            - `type` (`dns-records_PTRRecord.type`; string, optional) — Record type.
              - one of `"PTR"` · example: `"PTR"`
          - `dns-records_TXTRecord`
            - `settings` (`dns-records_TXTRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_TXTRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_TXTRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_TXTRecord.content`; string, optional) — Text content for the record. The content must consist of quoted "character strings" (RFC 1035), each with a length of up to 255 bytes. Strings exceeding this allowed maximum length are automatically split. Learn more at <https://www.cloudflare.com/learning/dns/dns-records/dns-txt-record/>.
              - example: `"\"v=spf1 include:example.com -all\""`
            - `type` (`dns-records_TXTRecord.type`; string, optional) — Record type.
              - one of `"TXT"` · example: `"TXT"`
      - `dns-records_dns-record-with-data`
        - every option has:
          - `comment` (`<option>.comment`; string, optional) — Comments or notes about the DNS record. This field has no effect on DNS responses.
            - example: `"Domain verification record"`
          - `name` (`<option>.name`; string, optional) — Complete DNS record name, including the zone name, in Punycode.
            - maxLength: `255` · minLength: `1` · example: `"example.com"`
          - `proxied` (`<option>.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
            - default: `false` · example: `true`
          - `settings` (`<option>.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`<option>.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`<option>.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `tags` (`<option>.tags`; array of string, optional) — Custom tags for the DNS record. This field has no effect on DNS responses.
            - default: `[]`
          - `ttl` (`<option>.ttl`; dns-records\_ttl, optional) — Time To Live (TTL) of the DNS record in seconds. Setting to 1 means 'automatic'. Value must be between 60 and 86400, with the minimum reduced to 30 for Enterprise zones.
            - default: `1` · example: `3600`
            - any of the following:
              - `number`
              - `number`: one of `1`
        - one of the following, each adding:
          - `dns-records_CAARecord`
            - `content` (`dns-records_CAARecord.content`; string, optional) — Formatted CAA content. See 'data' to set CAA properties.
            - `data` (`dns-records_CAARecord.data`; object, optional) — Components of a CAA record.
              - `flags` (`dns-records_CAARecord.data.flags`; number, optional) — Flags for the CAA record.
                - maximum: `255` · minimum: `0` · example: `1`
              - `tag` (`dns-records_CAARecord.data.tag`; string, optional) — Name of the property controlled by this record (e.g.: issue, issuewild, iodef).
                - example: `"issue"`
              - `value` (`dns-records_CAARecord.data.value`; string, optional) — Value of the record. This field's semantics depend on the chosen tag.
            - `type` (`dns-records_CAARecord.type`; string, optional) — Record type.
              - one of `"CAA"` · example: `"CAA"`
          - `dns-records_CERTRecord`
            - `content` (`dns-records_CERTRecord.content`; string, optional) — Formatted CERT content. See 'data' to set CERT properties.
            - `data` (`dns-records_CERTRecord.data`; object, optional) — Components of a CERT record.
              - `algorithm` (`dns-records_CERTRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `8`
              - `certificate` (`dns-records_CERTRecord.data.certificate`; string, optional) — Certificate.
              - `key_tag` (`dns-records_CERTRecord.data.key_tag`; number, optional) — Key Tag.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `type` (`dns-records_CERTRecord.data.type`; number, optional) — Type.
                - maximum: `65535` · minimum: `0` · example: `9`
            - `type` (`dns-records_CERTRecord.type`; string, optional) — Record type.
              - one of `"CERT"` · example: `"CERT"`
          - `dns-records_DNSKEYRecord`
            - `content` (`dns-records_DNSKEYRecord.content`; string, optional) — Formatted DNSKEY content. See 'data' to set DNSKEY properties.
            - `data` (`dns-records_DNSKEYRecord.data`; object, optional) — Components of a DNSKEY record.
              - `algorithm` (`dns-records_DNSKEYRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `5`
              - `flags` (`dns-records_DNSKEYRecord.data.flags`; number, optional) — Flags.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `protocol` (`dns-records_DNSKEYRecord.data.protocol`; number, optional) — Protocol.
                - maximum: `255` · minimum: `0` · example: `3`
              - `public_key` (`dns-records_DNSKEYRecord.data.public_key`; string, optional) — Public Key.
            - `type` (`dns-records_DNSKEYRecord.type`; string, optional) — Record type.
              - one of `"DNSKEY"` · example: `"DNSKEY"`
          - `dns-records_DSRecord`
            - `content` (`dns-records_DSRecord.content`; string, optional) — Formatted DS content. See 'data' to set DS properties.
            - `data` (`dns-records_DSRecord.data`; object, optional) — Components of a DS record.
              - `algorithm` (`dns-records_DSRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `3`
              - `digest` (`dns-records_DSRecord.data.digest`; string, optional) — Digest.
              - `digest_type` (`dns-records_DSRecord.data.digest_type`; number, optional) — Digest Type.
                - maximum: `255` · minimum: `0` · example: `1`
              - `key_tag` (`dns-records_DSRecord.data.key_tag`; number, optional) — Key Tag.
                - maximum: `65535` · minimum: `0` · example: `1`
            - `type` (`dns-records_DSRecord.type`; string, optional) — Record type.
              - one of `"DS"` · example: `"DS"`
          - `dns-records_HTTPSRecord`
            - `content` (`dns-records_HTTPSRecord.content`; string, optional) — Formatted HTTPS content. See 'data' to set HTTPS properties.
            - `data` (`dns-records_HTTPSRecord.data`; object, optional) — Components of a HTTPS record.
              - `priority` (`dns-records_HTTPSRecord.data.priority`; number, optional) — Priority.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `target` (`dns-records_HTTPSRecord.data.target`; string, optional) — Target.
                - example: `"."`
              - `value` (`dns-records_HTTPSRecord.data.value`; string, optional) — Value.
                - example: `"alpn=\"h3,h2\" ipv4hint=\"127.0.0.1\" ipv6hint=\"::1\""`
            - `type` (`dns-records_HTTPSRecord.type`; string, optional) — Record type.
              - one of `"HTTPS"` · example: `"HTTPS"`
          - `dns-records_LOCRecord`
            - `content` (`dns-records_LOCRecord.content`; string, optional) — Formatted LOC content. See 'data' to set LOC properties.
              - example: `"IN LOC 37 46 46 N 122 23 35 W 0m 100m 0m 0m"`
            - `data` (`dns-records_LOCRecord.data`; object, optional) — Components of a LOC record.
              - `altitude` (`dns-records_LOCRecord.data.altitude`; number, optional) — Altitude of location in meters.
                - maximum: `42849672.95` · minimum: `-100000` · example: `0`
              - `lat_degrees` (`dns-records_LOCRecord.data.lat_degrees`; number, optional) — Degrees of latitude.
                - maximum: `90` · minimum: `0` · example: `37`
              - `lat_direction` (`dns-records_LOCRecord.data.lat_direction`; string, optional) — Latitude direction.
                - one of `"N"`, `"S"` · example: `"N"`
              - `lat_minutes` (`dns-records_LOCRecord.data.lat_minutes`; number, optional) — Minutes of latitude.
                - maximum: `59` · minimum: `0` · example: `46`
              - `lat_seconds` (`dns-records_LOCRecord.data.lat_seconds`; number, optional) — Seconds of latitude.
                - maximum: `59.999` · minimum: `0` · example: `46`
              - `long_degrees` (`dns-records_LOCRecord.data.long_degrees`; number, optional) — Degrees of longitude.
                - maximum: `180` · minimum: `0` · example: `122`
              - `long_direction` (`dns-records_LOCRecord.data.long_direction`; string, optional) — Longitude direction.
                - one of `"E"`, `"W"` · example: `"W"`
              - `long_minutes` (`dns-records_LOCRecord.data.long_minutes`; number, optional) — Minutes of longitude.
                - maximum: `59` · minimum: `0` · example: `23`
              - `long_seconds` (`dns-records_LOCRecord.data.long_seconds`; number, optional) — Seconds of longitude.
                - maximum: `59.999` · minimum: `0` · example: `35`
              - `precision_horz` (`dns-records_LOCRecord.data.precision_horz`; number, optional) — Horizontal precision of location.
                - maximum: `90000000` · minimum: `0` · example: `0`
              - `precision_vert` (`dns-records_LOCRecord.data.precision_vert`; number, optional) — Vertical precision of location.
                - maximum: `90000000` · minimum: `0` · example: `0`
              - `size` (`dns-records_LOCRecord.data.size`; number, optional) — Size of location in meters.
                - maximum: `90000000` · minimum: `0` · example: `100`
            - `type` (`dns-records_LOCRecord.type`; string, optional) — Record type.
              - one of `"LOC"` · example: `"LOC"`
          - `dns-records_NAPTRRecord`
            - `content` (`dns-records_NAPTRRecord.content`; string, optional) — Formatted NAPTR content. See 'data' to set NAPTR properties.
            - `data` (`dns-records_NAPTRRecord.data`; object, optional) — Components of a NAPTR record.
              - `flags` (`dns-records_NAPTRRecord.data.flags`; string, optional) — Flags.
              - `order` (`dns-records_NAPTRRecord.data.order`; number, optional) — Order.
                - maximum: `65535` · minimum: `0` · example: `100`
              - `preference` (`dns-records_NAPTRRecord.data.preference`; number, optional) — Preference.
                - maximum: `65535` · minimum: `0` · example: `10`
              - `regex` (`dns-records_NAPTRRecord.data.regex`; string, optional) — Regex.
              - `replacement` (`dns-records_NAPTRRecord.data.replacement`; string, optional) — Replacement.
              - `service` (`dns-records_NAPTRRecord.data.service`; string, optional) — Service.
            - `type` (`dns-records_NAPTRRecord.type`; string, optional) — Record type.
              - one of `"NAPTR"` · example: `"NAPTR"`
          - `dns-records_SMIMEARecord`
            - `content` (`dns-records_SMIMEARecord.content`; string, optional) — Formatted SMIMEA content. See 'data' to set SMIMEA properties.
            - `data` (`dns-records_SMIMEARecord.data`; object, optional) — Components of a SMIMEA record.
              - `certificate` (`dns-records_SMIMEARecord.data.certificate`; string, optional) — Certificate.
              - `matching_type` (`dns-records_SMIMEARecord.data.matching_type`; number, optional) — Matching Type.
                - maximum: `255` · minimum: `0` · example: `0`
              - `selector` (`dns-records_SMIMEARecord.data.selector`; number, optional) — Selector.
                - maximum: `255` · minimum: `0` · example: `0`
              - `usage` (`dns-records_SMIMEARecord.data.usage`; number, optional) — Usage.
                - maximum: `255` · minimum: `0` · example: `3`
            - `type` (`dns-records_SMIMEARecord.type`; string, optional) — Record type.
              - one of `"SMIMEA"` · example: `"SMIMEA"`
          - `dns-records_SRVRecord`
            - `content` (`dns-records_SRVRecord.content`; string, optional) — Priority, weight, port, and SRV target. See 'data' for setting the individual component values.
              - example: `"10 IN SRV 5 8806 example.com."`
            - `data` (`dns-records_SRVRecord.data`; object, optional) — Components of a SRV record.
              - `port` (`dns-records_SRVRecord.data.port`; number, optional) — The port of the service.
                - maximum: `65535` · minimum: `0` · example: `8806`
              - `priority` (`dns-records_SRVRecord.data.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
                - maximum: `65535` · minimum: `0` · example: `10`
              - `target` (`dns-records_SRVRecord.data.target`; string, optional) — A valid hostname.
                - format: `hostname` · example: `"example.com"`
              - `weight` (`dns-records_SRVRecord.data.weight`; number, optional) — The record weight.
                - maximum: `65535` · minimum: `0` · example: `5`
            - `type` (`dns-records_SRVRecord.type`; string, optional) — Record type.
              - one of `"SRV"` · example: `"SRV"`
          - `dns-records_SSHFPRecord`
            - `content` (`dns-records_SSHFPRecord.content`; string, optional) — Formatted SSHFP content. See 'data' to set SSHFP properties.
            - `data` (`dns-records_SSHFPRecord.data`; object, optional) — Components of a SSHFP record.
              - `algorithm` (`dns-records_SSHFPRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `2`
              - `fingerprint` (`dns-records_SSHFPRecord.data.fingerprint`; string, optional) — Fingerprint.
              - `type` (`dns-records_SSHFPRecord.data.type`; number, optional) — Type.
                - maximum: `255` · minimum: `0` · example: `1`
            - `type` (`dns-records_SSHFPRecord.type`; string, optional) — Record type.
              - one of `"SSHFP"` · example: `"SSHFP"`
          - `dns-records_SVCBRecord`
            - `content` (`dns-records_SVCBRecord.content`; string, optional) — Formatted SVCB content. See 'data' to set SVCB properties.
            - `data` (`dns-records_SVCBRecord.data`; object, optional) — Components of a SVCB record.
              - `priority` (`dns-records_SVCBRecord.data.priority`; number, optional) — Priority.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `target` (`dns-records_SVCBRecord.data.target`; string, optional) — Target.
                - example: `"."`
              - `value` (`dns-records_SVCBRecord.data.value`; string, optional) — Value.
                - example: `"alpn=\"h3,h2\" ipv4hint=\"127.0.0.1\" ipv6hint=\"::1\""`
            - `type` (`dns-records_SVCBRecord.type`; string, optional) — Record type.
              - one of `"SVCB"` · example: `"SVCB"`
          - `dns-records_TLSARecord`
            - `content` (`dns-records_TLSARecord.content`; string, optional) — Formatted TLSA content. See 'data' to set TLSA properties.
            - `data` (`dns-records_TLSARecord.data`; object, optional) — Components of a TLSA record.
              - `certificate` (`dns-records_TLSARecord.data.certificate`; string, optional) — Certificate.
              - `matching_type` (`dns-records_TLSARecord.data.matching_type`; number, optional) — Matching Type.
                - maximum: `255` · minimum: `0` · example: `1`
              - `selector` (`dns-records_TLSARecord.data.selector`; number, optional) — Selector.
                - maximum: `255` · minimum: `0` · example: `0`
              - `usage` (`dns-records_TLSARecord.data.usage`; number, optional) — Usage.
                - maximum: `255` · minimum: `0` · example: `0`
            - `type` (`dns-records_TLSARecord.type`; string, optional) — Record type.
              - one of `"TLSA"` · example: `"TLSA"`
          - `dns-records_URIRecord`
            - `content` (`dns-records_URIRecord.content`; string, optional) — Formatted URI content. See 'data' to set URI properties.
            - `data` (`dns-records_URIRecord.data`; object, optional) — Components of a URI record.
              - `target` (`dns-records_URIRecord.data.target`; string, optional) — The record content.
                - example: `"http://example.com/example.html"`
              - `weight` (`dns-records_URIRecord.data.weight`; number, optional) — The record weight.
                - maximum: `65535` · minimum: `0` · example: `20`
            - `priority` (`dns-records_URIRecord.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
              - maximum: `65535` · minimum: `0` · example: `10`
            - `type` (`dns-records_URIRecord.type`; string, optional) — Record type.
              - one of `"URI"` · example: `"URI"`
  - `puts` (`dns-records-for-a-zone-batch-dns-records.response.200.result.puts`; array of dns-records\_dns-record-response, optional)
    - `created_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.puts.created_on`; string, required) — When the record was created.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `id` (`dns-records-for-a-zone-batch-dns-records.response.200.result.puts.id`; string, required) — Identifier.
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `meta` (`dns-records-for-a-zone-batch-dns-records.response.200.result.puts.meta`; object, required) — Extra Cloudflare-specific metadata about the record.
      - `dead_glue` (`dns-records-for-a-zone-batch-dns-records.response.200.result.puts.meta.dead_glue`; boolean, optional) — Whether this glue record is not served because a shallower NS delegation takes precedence over the deeper delegation that needs it. Present only when true; reachable glue carries only `is_glue`. See [Unreachable glue records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records#unreachable-glue-records).
        - example: `true`
      - `is_glue` (`dns-records-for-a-zone-batch-dns-records.response.200.result.puts.meta.is_glue`; boolean, optional) — Whether this A or AAAA record is glue for a subdomain NS delegation. See [Glue records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records#glue-records).
        - example: `true`
      - `shadowed_by` (`dns-records-for-a-zone-batch-dns-records.response.200.result.puts.meta.shadowed_by`; array of string, optional) — IDs of the NS records that shadow this record. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
      - `shadowed_records_count` (`dns-records-for-a-zone-batch-dns-records.response.200.result.puts.meta.shadowed_records_count`; integer, optional) — Number of records shadowed by this NS delegation. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
        - maximum: `10000` · minimum: `0` · example: `42`
    - `modified_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.puts.modified_on`; string, required) — When the record was last modified.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `proxiable` (`dns-records-for-a-zone-batch-dns-records.response.200.result.puts.proxiable`; boolean, required) — Whether the record can be proxied by Cloudflare or not.
      - example: `true`
    - `comment_modified_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.puts.comment_modified_on`; string, optional) — When the record comment was last modified. Omitted if there is no comment.
      - format: `date-time` · example: `"2024-01-01T05:20:00.12345Z"`
    - `tags_modified_on` (`dns-records-for-a-zone-batch-dns-records.response.200.result.puts.tags_modified_on`; string, optional) — When the record tags were last modified. Omitted if there are no tags.
      - format: `date-time` · example: `"2025-01-01T05:20:00.12345Z"`
    - and any of the following:
      - `dns-records_dns-record-without-data`
        - every option has:
          - `comment` (`<option>.comment`; string, optional) — Comments or notes about the DNS record. This field has no effect on DNS responses.
            - example: `"Domain verification record"`
          - `name` (`<option>.name`; string, optional) — Complete DNS record name, including the zone name, in Punycode.
            - maxLength: `255` · minLength: `1` · example: `"example.com"`
          - `proxied` (`<option>.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
            - default: `false` · example: `true`
          - `tags` (`<option>.tags`; array of string, optional) — Custom tags for the DNS record. This field has no effect on DNS responses.
            - default: `[]`
          - `ttl` (`<option>.ttl`; dns-records\_ttl, optional) — Time To Live (TTL) of the DNS record in seconds. Setting to 1 means 'automatic'. Value must be between 60 and 86400, with the minimum reduced to 30 for Enterprise zones.
            - default: `1` · example: `3600`
            - any of the following:
              - `number`
              - `number`: one of `1`
        - one of the following, each adding:
          - `dns-records_ARecord`
            - `settings` (`dns-records_ARecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_ARecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_ARecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_ARecord.content`; string, optional) — A valid IPv4 address.
              - format: `ipv4` · example: `"198.51.100.4"`
            - `private_routing` (`dns-records_ARecord.private_routing`; boolean, optional) — Enables private network routing to the origin.
              - default: `false` · example: `true`
            - `type` (`dns-records_ARecord.type`; string, optional) — Record type.
              - one of `"A"` · example: `"A"`
          - `dns-records_AAAARecord`
            - `settings` (`dns-records_AAAARecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_AAAARecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_AAAARecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_AAAARecord.content`; string, optional) — A valid IPv6 address.
              - format: `ipv6` · example: `"2400:cb00:2049::1"`
            - `private_routing` (`dns-records_AAAARecord.private_routing`; boolean, optional) — Enables private network routing to the origin.
              - default: `false` · example: `true`
            - `type` (`dns-records_AAAARecord.type`; string, optional) — Record type.
              - one of `"AAAA"` · example: `"AAAA"`
          - `dns-records_CNAMERecord`
            - `settings` (`dns-records_CNAMERecord.settings`; object, optional)
              - `flatten_cname` (`dns-records_CNAMERecord.settings.flatten_cname`; boolean, optional) — If enabled, causes the CNAME record to be resolved externally and the resulting address records (e.g., A and AAAA) to be returned instead of the CNAME record itself. This setting is unavailable for proxied records, since they are always flattened.
                - default: `false` · example: `true`
            - `content` (`dns-records_CNAMERecord.content`; string, optional) — A valid hostname. Must not match the record's name.
            - `type` (`dns-records_CNAMERecord.type`; string, optional) — Record type.
              - one of `"CNAME"` · example: `"CNAME"`
          - `dns-records_MXRecord`
            - `settings` (`dns-records_MXRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_MXRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_MXRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_MXRecord.content`; string, optional) — A valid mail server hostname.
              - format: `hostname` · example: `"mx.example.com"`
            - `priority` (`dns-records_MXRecord.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
              - maximum: `65535` · minimum: `0` · example: `10`
            - `type` (`dns-records_MXRecord.type`; string, optional) — Record type.
              - one of `"MX"` · example: `"MX"`
          - `dns-records_NSRecord`
            - `settings` (`dns-records_NSRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_NSRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_NSRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_NSRecord.content`; string, optional) — A valid name server host name.
              - example: `"ns1.example.com"`
            - `type` (`dns-records_NSRecord.type`; string, optional) — Record type.
              - one of `"NS"` · example: `"NS"`
          - `dns-records_OPENPGPKEYRecord`
            - `settings` (`dns-records_OPENPGPKEYRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_OPENPGPKEYRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_OPENPGPKEYRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_OPENPGPKEYRecord.content`; string, optional) — A single Base64-encoded OpenPGP Transferable Public Key (RFC 4880 Section 11.1)
            - `type` (`dns-records_OPENPGPKEYRecord.type`; string, optional) — Record type.
              - one of `"OPENPGPKEY"` · example: `"OPENPGPKEY"`
          - `dns-records_PTRRecord`
            - `settings` (`dns-records_PTRRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_PTRRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_PTRRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_PTRRecord.content`; string, optional) — Domain name pointing to the address.
              - example: `"example.com"`
            - `type` (`dns-records_PTRRecord.type`; string, optional) — Record type.
              - one of `"PTR"` · example: `"PTR"`
          - `dns-records_TXTRecord`
            - `settings` (`dns-records_TXTRecord.settings`; object, optional) — Settings for the DNS record.
              - `ipv4_only` (`dns-records_TXTRecord.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
              - `ipv6_only` (`dns-records_TXTRecord.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
                - default: `false` · example: `true`
            - `content` (`dns-records_TXTRecord.content`; string, optional) — Text content for the record. The content must consist of quoted "character strings" (RFC 1035), each with a length of up to 255 bytes. Strings exceeding this allowed maximum length are automatically split. Learn more at <https://www.cloudflare.com/learning/dns/dns-records/dns-txt-record/>.
              - example: `"\"v=spf1 include:example.com -all\""`
            - `type` (`dns-records_TXTRecord.type`; string, optional) — Record type.
              - one of `"TXT"` · example: `"TXT"`
      - `dns-records_dns-record-with-data`
        - every option has:
          - `comment` (`<option>.comment`; string, optional) — Comments or notes about the DNS record. This field has no effect on DNS responses.
            - example: `"Domain verification record"`
          - `name` (`<option>.name`; string, optional) — Complete DNS record name, including the zone name, in Punycode.
            - maxLength: `255` · minLength: `1` · example: `"example.com"`
          - `proxied` (`<option>.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
            - default: `false` · example: `true`
          - `settings` (`<option>.settings`; object, optional) — Settings for the DNS record.
            - `ipv4_only` (`<option>.settings.ipv4_only`; boolean, optional) — When enabled, only A records will be generated, and AAAA records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
            - `ipv6_only` (`<option>.settings.ipv6_only`; boolean, optional) — When enabled, only AAAA records will be generated, and A records will not be created. This setting is intended for exceptional cases. Note that this option only applies to proxied records and it has no effect on whether Cloudflare communicates with the origin using IPv4 or IPv6.
              - default: `false` · example: `true`
          - `tags` (`<option>.tags`; array of string, optional) — Custom tags for the DNS record. This field has no effect on DNS responses.
            - default: `[]`
          - `ttl` (`<option>.ttl`; dns-records\_ttl, optional) — Time To Live (TTL) of the DNS record in seconds. Setting to 1 means 'automatic'. Value must be between 60 and 86400, with the minimum reduced to 30 for Enterprise zones.
            - default: `1` · example: `3600`
            - any of the following:
              - `number`
              - `number`: one of `1`
        - one of the following, each adding:
          - `dns-records_CAARecord`
            - `content` (`dns-records_CAARecord.content`; string, optional) — Formatted CAA content. See 'data' to set CAA properties.
            - `data` (`dns-records_CAARecord.data`; object, optional) — Components of a CAA record.
              - `flags` (`dns-records_CAARecord.data.flags`; number, optional) — Flags for the CAA record.
                - maximum: `255` · minimum: `0` · example: `1`
              - `tag` (`dns-records_CAARecord.data.tag`; string, optional) — Name of the property controlled by this record (e.g.: issue, issuewild, iodef).
                - example: `"issue"`
              - `value` (`dns-records_CAARecord.data.value`; string, optional) — Value of the record. This field's semantics depend on the chosen tag.
            - `type` (`dns-records_CAARecord.type`; string, optional) — Record type.
              - one of `"CAA"` · example: `"CAA"`
          - `dns-records_CERTRecord`
            - `content` (`dns-records_CERTRecord.content`; string, optional) — Formatted CERT content. See 'data' to set CERT properties.
            - `data` (`dns-records_CERTRecord.data`; object, optional) — Components of a CERT record.
              - `algorithm` (`dns-records_CERTRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `8`
              - `certificate` (`dns-records_CERTRecord.data.certificate`; string, optional) — Certificate.
              - `key_tag` (`dns-records_CERTRecord.data.key_tag`; number, optional) — Key Tag.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `type` (`dns-records_CERTRecord.data.type`; number, optional) — Type.
                - maximum: `65535` · minimum: `0` · example: `9`
            - `type` (`dns-records_CERTRecord.type`; string, optional) — Record type.
              - one of `"CERT"` · example: `"CERT"`
          - `dns-records_DNSKEYRecord`
            - `content` (`dns-records_DNSKEYRecord.content`; string, optional) — Formatted DNSKEY content. See 'data' to set DNSKEY properties.
            - `data` (`dns-records_DNSKEYRecord.data`; object, optional) — Components of a DNSKEY record.
              - `algorithm` (`dns-records_DNSKEYRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `5`
              - `flags` (`dns-records_DNSKEYRecord.data.flags`; number, optional) — Flags.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `protocol` (`dns-records_DNSKEYRecord.data.protocol`; number, optional) — Protocol.
                - maximum: `255` · minimum: `0` · example: `3`
              - `public_key` (`dns-records_DNSKEYRecord.data.public_key`; string, optional) — Public Key.
            - `type` (`dns-records_DNSKEYRecord.type`; string, optional) — Record type.
              - one of `"DNSKEY"` · example: `"DNSKEY"`
          - `dns-records_DSRecord`
            - `content` (`dns-records_DSRecord.content`; string, optional) — Formatted DS content. See 'data' to set DS properties.
            - `data` (`dns-records_DSRecord.data`; object, optional) — Components of a DS record.
              - `algorithm` (`dns-records_DSRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `3`
              - `digest` (`dns-records_DSRecord.data.digest`; string, optional) — Digest.
              - `digest_type` (`dns-records_DSRecord.data.digest_type`; number, optional) — Digest Type.
                - maximum: `255` · minimum: `0` · example: `1`
              - `key_tag` (`dns-records_DSRecord.data.key_tag`; number, optional) — Key Tag.
                - maximum: `65535` · minimum: `0` · example: `1`
            - `type` (`dns-records_DSRecord.type`; string, optional) — Record type.
              - one of `"DS"` · example: `"DS"`
          - `dns-records_HTTPSRecord`
            - `content` (`dns-records_HTTPSRecord.content`; string, optional) — Formatted HTTPS content. See 'data' to set HTTPS properties.
            - `data` (`dns-records_HTTPSRecord.data`; object, optional) — Components of a HTTPS record.
              - `priority` (`dns-records_HTTPSRecord.data.priority`; number, optional) — Priority.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `target` (`dns-records_HTTPSRecord.data.target`; string, optional) — Target.
                - example: `"."`
              - `value` (`dns-records_HTTPSRecord.data.value`; string, optional) — Value.
                - example: `"alpn=\"h3,h2\" ipv4hint=\"127.0.0.1\" ipv6hint=\"::1\""`
            - `type` (`dns-records_HTTPSRecord.type`; string, optional) — Record type.
              - one of `"HTTPS"` · example: `"HTTPS"`
          - `dns-records_LOCRecord`
            - `content` (`dns-records_LOCRecord.content`; string, optional) — Formatted LOC content. See 'data' to set LOC properties.
              - example: `"IN LOC 37 46 46 N 122 23 35 W 0m 100m 0m 0m"`
            - `data` (`dns-records_LOCRecord.data`; object, optional) — Components of a LOC record.
              - `altitude` (`dns-records_LOCRecord.data.altitude`; number, optional) — Altitude of location in meters.
                - maximum: `42849672.95` · minimum: `-100000` · example: `0`
              - `lat_degrees` (`dns-records_LOCRecord.data.lat_degrees`; number, optional) — Degrees of latitude.
                - maximum: `90` · minimum: `0` · example: `37`
              - `lat_direction` (`dns-records_LOCRecord.data.lat_direction`; string, optional) — Latitude direction.
                - one of `"N"`, `"S"` · example: `"N"`
              - `lat_minutes` (`dns-records_LOCRecord.data.lat_minutes`; number, optional) — Minutes of latitude.
                - maximum: `59` · minimum: `0` · example: `46`
              - `lat_seconds` (`dns-records_LOCRecord.data.lat_seconds`; number, optional) — Seconds of latitude.
                - maximum: `59.999` · minimum: `0` · example: `46`
              - `long_degrees` (`dns-records_LOCRecord.data.long_degrees`; number, optional) — Degrees of longitude.
                - maximum: `180` · minimum: `0` · example: `122`
              - `long_direction` (`dns-records_LOCRecord.data.long_direction`; string, optional) — Longitude direction.
                - one of `"E"`, `"W"` · example: `"W"`
              - `long_minutes` (`dns-records_LOCRecord.data.long_minutes`; number, optional) — Minutes of longitude.
                - maximum: `59` · minimum: `0` · example: `23`
              - `long_seconds` (`dns-records_LOCRecord.data.long_seconds`; number, optional) — Seconds of longitude.
                - maximum: `59.999` · minimum: `0` · example: `35`
              - `precision_horz` (`dns-records_LOCRecord.data.precision_horz`; number, optional) — Horizontal precision of location.
                - maximum: `90000000` · minimum: `0` · example: `0`
              - `precision_vert` (`dns-records_LOCRecord.data.precision_vert`; number, optional) — Vertical precision of location.
                - maximum: `90000000` · minimum: `0` · example: `0`
              - `size` (`dns-records_LOCRecord.data.size`; number, optional) — Size of location in meters.
                - maximum: `90000000` · minimum: `0` · example: `100`
            - `type` (`dns-records_LOCRecord.type`; string, optional) — Record type.
              - one of `"LOC"` · example: `"LOC"`
          - `dns-records_NAPTRRecord`
            - `content` (`dns-records_NAPTRRecord.content`; string, optional) — Formatted NAPTR content. See 'data' to set NAPTR properties.
            - `data` (`dns-records_NAPTRRecord.data`; object, optional) — Components of a NAPTR record.
              - `flags` (`dns-records_NAPTRRecord.data.flags`; string, optional) — Flags.
              - `order` (`dns-records_NAPTRRecord.data.order`; number, optional) — Order.
                - maximum: `65535` · minimum: `0` · example: `100`
              - `preference` (`dns-records_NAPTRRecord.data.preference`; number, optional) — Preference.
                - maximum: `65535` · minimum: `0` · example: `10`
              - `regex` (`dns-records_NAPTRRecord.data.regex`; string, optional) — Regex.
              - `replacement` (`dns-records_NAPTRRecord.data.replacement`; string, optional) — Replacement.
              - `service` (`dns-records_NAPTRRecord.data.service`; string, optional) — Service.
            - `type` (`dns-records_NAPTRRecord.type`; string, optional) — Record type.
              - one of `"NAPTR"` · example: `"NAPTR"`
          - `dns-records_SMIMEARecord`
            - `content` (`dns-records_SMIMEARecord.content`; string, optional) — Formatted SMIMEA content. See 'data' to set SMIMEA properties.
            - `data` (`dns-records_SMIMEARecord.data`; object, optional) — Components of a SMIMEA record.
              - `certificate` (`dns-records_SMIMEARecord.data.certificate`; string, optional) — Certificate.
              - `matching_type` (`dns-records_SMIMEARecord.data.matching_type`; number, optional) — Matching Type.
                - maximum: `255` · minimum: `0` · example: `0`
              - `selector` (`dns-records_SMIMEARecord.data.selector`; number, optional) — Selector.
                - maximum: `255` · minimum: `0` · example: `0`
              - `usage` (`dns-records_SMIMEARecord.data.usage`; number, optional) — Usage.
                - maximum: `255` · minimum: `0` · example: `3`
            - `type` (`dns-records_SMIMEARecord.type`; string, optional) — Record type.
              - one of `"SMIMEA"` · example: `"SMIMEA"`
          - `dns-records_SRVRecord`
            - `content` (`dns-records_SRVRecord.content`; string, optional) — Priority, weight, port, and SRV target. See 'data' for setting the individual component values.
              - example: `"10 IN SRV 5 8806 example.com."`
            - `data` (`dns-records_SRVRecord.data`; object, optional) — Components of a SRV record.
              - `port` (`dns-records_SRVRecord.data.port`; number, optional) — The port of the service.
                - maximum: `65535` · minimum: `0` · example: `8806`
              - `priority` (`dns-records_SRVRecord.data.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
                - maximum: `65535` · minimum: `0` · example: `10`
              - `target` (`dns-records_SRVRecord.data.target`; string, optional) — A valid hostname.
                - format: `hostname` · example: `"example.com"`
              - `weight` (`dns-records_SRVRecord.data.weight`; number, optional) — The record weight.
                - maximum: `65535` · minimum: `0` · example: `5`
            - `type` (`dns-records_SRVRecord.type`; string, optional) — Record type.
              - one of `"SRV"` · example: `"SRV"`
          - `dns-records_SSHFPRecord`
            - `content` (`dns-records_SSHFPRecord.content`; string, optional) — Formatted SSHFP content. See 'data' to set SSHFP properties.
            - `data` (`dns-records_SSHFPRecord.data`; object, optional) — Components of a SSHFP record.
              - `algorithm` (`dns-records_SSHFPRecord.data.algorithm`; number, optional) — Algorithm.
                - maximum: `255` · minimum: `0` · example: `2`
              - `fingerprint` (`dns-records_SSHFPRecord.data.fingerprint`; string, optional) — Fingerprint.
              - `type` (`dns-records_SSHFPRecord.data.type`; number, optional) — Type.
                - maximum: `255` · minimum: `0` · example: `1`
            - `type` (`dns-records_SSHFPRecord.type`; string, optional) — Record type.
              - one of `"SSHFP"` · example: `"SSHFP"`
          - `dns-records_SVCBRecord`
            - `content` (`dns-records_SVCBRecord.content`; string, optional) — Formatted SVCB content. See 'data' to set SVCB properties.
            - `data` (`dns-records_SVCBRecord.data`; object, optional) — Components of a SVCB record.
              - `priority` (`dns-records_SVCBRecord.data.priority`; number, optional) — Priority.
                - maximum: `65535` · minimum: `0` · example: `1`
              - `target` (`dns-records_SVCBRecord.data.target`; string, optional) — Target.
                - example: `"."`
              - `value` (`dns-records_SVCBRecord.data.value`; string, optional) — Value.
                - example: `"alpn=\"h3,h2\" ipv4hint=\"127.0.0.1\" ipv6hint=\"::1\""`
            - `type` (`dns-records_SVCBRecord.type`; string, optional) — Record type.
              - one of `"SVCB"` · example: `"SVCB"`
          - `dns-records_TLSARecord`
            - `content` (`dns-records_TLSARecord.content`; string, optional) — Formatted TLSA content. See 'data' to set TLSA properties.
            - `data` (`dns-records_TLSARecord.data`; object, optional) — Components of a TLSA record.
              - `certificate` (`dns-records_TLSARecord.data.certificate`; string, optional) — Certificate.
              - `matching_type` (`dns-records_TLSARecord.data.matching_type`; number, optional) — Matching Type.
                - maximum: `255` · minimum: `0` · example: `1`
              - `selector` (`dns-records_TLSARecord.data.selector`; number, optional) — Selector.
                - maximum: `255` · minimum: `0` · example: `0`
              - `usage` (`dns-records_TLSARecord.data.usage`; number, optional) — Usage.
                - maximum: `255` · minimum: `0` · example: `0`
            - `type` (`dns-records_TLSARecord.type`; string, optional) — Record type.
              - one of `"TLSA"` · example: `"TLSA"`
          - `dns-records_URIRecord`
            - `content` (`dns-records_URIRecord.content`; string, optional) — Formatted URI content. See 'data' to set URI properties.
            - `data` (`dns-records_URIRecord.data`; object, optional) — Components of a URI record.
              - `target` (`dns-records_URIRecord.data.target`; string, optional) — The record content.
                - example: `"http://example.com/example.html"`
              - `weight` (`dns-records_URIRecord.data.weight`; number, optional) — The record weight.
                - maximum: `65535` · minimum: `0` · example: `20`
            - `priority` (`dns-records_URIRecord.priority`; number, optional) — Required for MX and URI records; ignored for other record types (but may still be returned by the API). Records with lower priorities are preferred. This field is to be deprecated in favor of the priority field within the data map.
              - maximum: `65535` · minimum: `0` · example: `10`
            - `type` (`dns-records_URIRecord.type`; string, optional) — Record type.
              - one of `"URI"` · example: `"URI"`

### 4XX

Batch DNS Records response failure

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

- `errors` (`dns-records-for-a-zone-batch-dns-records.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-records-for-a-zone-batch-dns-records.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dns-records-for-a-zone-batch-dns-records.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dns-records-for-a-zone-batch-dns-records.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns/records/methods/bulk-apply/index.md
