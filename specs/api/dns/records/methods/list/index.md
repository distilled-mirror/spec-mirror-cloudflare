---
title: "List DNS Records"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List DNS Records

Path: API Reference › DNS › Records

`GET /zones/{zone_id}/dns_records`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records`

List, search, sort, and filter a zone's DNS records. Requests with `cursor` or `prev_cursor` use cursor pagination. Otherwise, the endpoint uses offset pagination. To start cursor pagination, set `cursor` to an empty value, then pass `result_info.cursor` from the previous response to request the next page. Repeat the same filters and sort settings on each continuation request. Cursor-paginated responses do not include `page`, `total_count`, or `total_pages`. Cursor tokens are opaque and can vary in length. Pass them back unchanged and do not assume a fixed length.

Accepted token permissions (at least one required): `DNS Read`, `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`dns-records-for-a-zone-list-dns-records.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `name` (`dns-records-for-a-zone-list-dns-records.query.name`; string, optional) — Exact value of the DNS record name. This is a convenience alias for `name.exact`.
  - example: `"www.example.com"`
- `name.exact` (`dns-records-for-a-zone-list-dns-records.query.name.exact`; string, optional) — Exact value of the DNS record name. Name filters are case-insensitive.
  - example: `"www.example.com"`
- `name.contains` (`dns-records-for-a-zone-list-dns-records.query.name.contains`; string, optional) — Substring of the DNS record name. Name filters are case-insensitive.
  - example: `"w.example."`
- `name.startswith` (`dns-records-for-a-zone-list-dns-records.query.name.startswith`; string, optional) — Prefix of the DNS record name. Name filters are case-insensitive.
  - example: `"www.example"`
- `name.endswith` (`dns-records-for-a-zone-list-dns-records.query.name.endswith`; string, optional) — Suffix of the DNS record name. Name filters are case-insensitive.
  - example: `".example.com"`
- `type` (`dns-records-for-a-zone-list-dns-records.query.type`; string, optional) — Record type.
  - one of `"A"`, `"AAAA"`, `"CAA"`, `"CERT"`, `"CNAME"`, `"DNSKEY"`, `"DS"`, `"HTTPS"`, `"LOC"`, `"MX"`, `"NAPTR"`, `"NS"`, `"OPENPGPKEY"`, `"PTR"`, `"SMIMEA"`, `"SRV"`, `"SSHFP"`, `"SVCB"`, `"TLSA"`, `"TXT"`, `"URI"` · example: `"A"`
- `content` (`dns-records-for-a-zone-list-dns-records.query.content`; string, optional) — Exact value of the DNS record content. This is a convenience alias for `content.exact`.
  - example: `"127.0.0.1"`
- `content.exact` (`dns-records-for-a-zone-list-dns-records.query.content.exact`; string, optional) — Exact value of the DNS record content. Content filters are case-insensitive.
  - example: `"127.0.0.1"`
- `content.contains` (`dns-records-for-a-zone-list-dns-records.query.content.contains`; string, optional) — Substring of the DNS record content. Content filters are case-insensitive.
  - example: `"7.0.0."`
- `content.startswith` (`dns-records-for-a-zone-list-dns-records.query.content.startswith`; string, optional) — Prefix of the DNS record content. Content filters are case-insensitive.
  - example: `"127.0."`
- `content.endswith` (`dns-records-for-a-zone-list-dns-records.query.content.endswith`; string, optional) — Suffix of the DNS record content. Content filters are case-insensitive.
  - example: `".0.1"`
- `proxied` (`dns-records-for-a-zone-list-dns-records.query.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
  - default: `false` · example: `true`
- `match` (`dns-records-for-a-zone-list-dns-records.query.match`; string, optional) — Whether to match all search requirements or at least one (any). If set to `all`, acts like a logical AND between filters. If set to `any`, acts like a logical OR instead. Note that the interaction between tag filters is controlled by the `tag-match` parameter instead.
  - one of `"any"`, `"all"` · default: `"all"` · example: `"any"`
- `comment` (`dns-records-for-a-zone-list-dns-records.query.comment`; string, optional) — Exact value of the DNS record comment. This is a convenience alias for `comment.exact`.
  - example: `"Hello, world"`
- `comment.present` (`dns-records-for-a-zone-list-dns-records.query.comment.present`; string, optional) — If this parameter is present, only records *with* a comment are returned.
- `comment.absent` (`dns-records-for-a-zone-list-dns-records.query.comment.absent`; string, optional) — If this parameter is present, only records *without* a comment are returned.
- `comment.exact` (`dns-records-for-a-zone-list-dns-records.query.comment.exact`; string, optional) — Exact value of the DNS record comment. Comment filters are case-insensitive.
  - example: `"Hello, world"`
- `comment.contains` (`dns-records-for-a-zone-list-dns-records.query.comment.contains`; string, optional) — Substring of the DNS record comment. Comment filters are case-insensitive.
  - example: `"ello, worl"`
- `comment.startswith` (`dns-records-for-a-zone-list-dns-records.query.comment.startswith`; string, optional) — Prefix of the DNS record comment. Comment filters are case-insensitive.
  - example: `"Hello, w"`
- `comment.endswith` (`dns-records-for-a-zone-list-dns-records.query.comment.endswith`; string, optional) — Suffix of the DNS record comment. Comment filters are case-insensitive.
  - example: `"o, world"`
- `tag` (`dns-records-for-a-zone-list-dns-records.query.tag`; string, optional) — Condition on the DNS record tag. Parameter values can be of the form `<tag-name>:<tag-value>` to search for an exact `name:value` pair, or just `<tag-name>` to search for records with a specific tag name regardless of its value. This is a convenience shorthand for the more powerful `tag.<predicate>` parameters. Examples: - `tag=important` is equivalent to `tag.present=important` - `tag=team:DNS` is equivalent to `tag.exact=team:DNS`
  - example: `"team:DNS"`
- `tag.present` (`dns-records-for-a-zone-list-dns-records.query.tag.present`; string, optional) — Name of a tag which must be present on the DNS record. Tag filters are case-insensitive.
  - example: `"important"`
- `tag.absent` (`dns-records-for-a-zone-list-dns-records.query.tag.absent`; string, optional) — Name of a tag which must *not* be present on the DNS record. Tag filters are case-insensitive.
  - example: `"important"`
- `tag.exact` (`dns-records-for-a-zone-list-dns-records.query.tag.exact`; string, optional) — A tag and value, of the form `<tag-name>:<tag-value>`. The API will only return DNS records that have a tag named `<tag-name>` whose value is `<tag-value>`. Tag filters are case-insensitive.
  - example: `"greeting:Hello, world"`
- `tag.contains` (`dns-records-for-a-zone-list-dns-records.query.tag.contains`; string, optional) — A tag and value, of the form `<tag-name>:<tag-value>`. The API will only return DNS records that have a tag named `<tag-name>` whose value contains `<tag-value>`. Tag filters are case-insensitive.
  - example: `"greeting:ello, worl"`
- `tag.startswith` (`dns-records-for-a-zone-list-dns-records.query.tag.startswith`; string, optional) — A tag and value, of the form `<tag-name>:<tag-value>`. The API will only return DNS records that have a tag named `<tag-name>` whose value starts with `<tag-value>`. Tag filters are case-insensitive.
  - example: `"greeting:Hello, w"`
- `tag.endswith` (`dns-records-for-a-zone-list-dns-records.query.tag.endswith`; string, optional) — A tag and value, of the form `<tag-name>:<tag-value>`. The API will only return DNS records that have a tag named `<tag-name>` whose value ends with `<tag-value>`. Tag filters are case-insensitive.
  - example: `"greeting:o, world"`
- `search` (`dns-records-for-a-zone-list-dns-records.query.search`; string, optional) — Allows searching in multiple properties of a DNS record simultaneously. This parameter is intended for human users, not automation. Its exact behavior is intentionally left unspecified and is subject to change in the future. This parameter works independently of the `match` setting. For automated searches, please use the other available parameters.
  - example: `"www.cloudflare.com"`
- `tag_match` (`dns-records-for-a-zone-list-dns-records.query.tag_match`; string, optional) — Whether to match all tag search requirements or at least one (any). If set to `all`, acts like a logical AND between tag filters. If set to `any`, acts like a logical OR instead. Note that the regular `match` parameter is still used to combine the resulting condition with other filters that aren't related to tags. The legacy `tag-match` parameter is an alias for this parameter.
  - one of `"any"`, `"all"` · default: `"all"` · example: `"any"`
- `cursor` (`dns-records-for-a-zone-list-dns-records.query.cursor`; string, optional) — Opaque token for cursor pagination, obtained from `result_info.cursor` of the previous response. An empty value starts cursor pagination. Mutually exclusive with `page` and `prev_cursor`.
  - maxLength: `6144`
- `prev_cursor` (`dns-records-for-a-zone-list-dns-records.query.prev_cursor`; string, optional) — Opaque token for requesting the previous page in cursor pagination, obtained from `result_info.prev_cursor` of the previous response. Mutually exclusive with `page` and `cursor`.
  - maxLength: `6144` · minLength: `1`
- `page` (`dns-records-for-a-zone-list-dns-records.query.page`; number, optional) — Page number for offset pagination.
  - minimum: `1`
- `per_page` (`dns-records-for-a-zone-list-dns-records.query.per_page`; number, optional) — Number of DNS records per page.
  - maximum: `5000000` · minimum: `1` · default: `100` · example: `5`
- `order` (`dns-records-for-a-zone-list-dns-records.query.order`; string, optional) — Field to order DNS records by.
  - one of `"type"`, `"name"`, `"content"`, `"ttl"`, `"proxied"`, `"created_on"`, `"modified_on"` · default: `"type"`
- `direction` (`dns-records-for-a-zone-list-dns-records.query.direction`; string, optional) — Direction to order DNS records in.
  - one of `"asc"`, `"desc"` · default: `"asc"`
- `include_shadow_metadata` (`dns-records-for-a-zone-list-dns-records.query.include_shadow_metadata`; boolean, optional) — Whether to include shadow metadata in the `meta` field of each record in the response. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
  - default: `false` · example: `true`
- `shadowed_by_name` (`dns-records-for-a-zone-list-dns-records.query.shadowed_by_name`; string, optional) — Filters the response to records at or below the specified NS delegation name. NS, DS, and NSEC records at the delegation name are excluded because they are not shadowed by that delegation. Those record types are included only when they exist below the delegation. The value must be a non-apex subdomain of the zone. Requires `include_shadow_metadata=true`. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
  - example: `"sub.example.com"`
- `shadowing_name` (`dns-records-for-a-zone-list-dns-records.query.shadowing_name`; string, optional) — Returns NS records that shadow the given name, searching at the name itself and each of its ancestor names within the zone, excluding the zone apex. The value must be a subdomain of the zone; the zone apex is not accepted. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
  - example: `"www.sub.example.com"`

## Code samples

### cf CLI

```cf
cf dns records list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const recordResponse of client.dns.records.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(recordResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.dns.records.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page)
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
  page, err := client.DNS.Records.List(context.TODO(), dns.RecordListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_dns_record" "example_dns_record" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  dns_record_id = "023e105f4ecef8ad9ca31a8372d0c353"
  include_shadow_metadata = true
}

data "cloudflare_dns_records" "example_dns_records" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  comment = {
    absent = "absent"
    contains = "ello, worl"
    endswith = "o, world"
    exact = "Hello, world"
    present = "present"
    startswith = "Hello, w"
  }
  content = {
    contains = "7.0.0."
    endswith = ".0.1"
    exact = "127.0.0.1"
    startswith = "127.0."
  }
  name = {
    contains = "w.example."
    endswith = ".example.com"
    exact = "www.example.com"
    startswith = "www.example"
  }
  search = "www.cloudflare.com"
  shadowed_by_name = "sub.example.com"
  shadowing_name = "www.sub.example.com"
  tag = {
    absent = "important"
    contains = "greeting:ello, worl"
    endswith = "greeting:o, world"
    exact = "greeting:Hello, world"
    present = "important"
    startswith = "greeting:Hello, w"
  }
  type = "A"
}
```

## Responses

### 200

List DNS Records response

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
    "total_count": 2000,
    "total_pages": 100,
    "cursor": "string",
    "prev_cursor": "string"
  },
  "result": [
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
```

- `errors` (`dns-records-for-a-zone-list-dns-records.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dns-records-for-a-zone-list-dns-records.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-records-for-a-zone-list-dns-records.response.200.errors.message`; string, required)
  - `documentation_url` (`dns-records-for-a-zone-list-dns-records.response.200.errors.documentation_url`; string, optional)
  - `source` (`dns-records-for-a-zone-list-dns-records.response.200.errors.source`; object, optional)
    - `pointer` (`dns-records-for-a-zone-list-dns-records.response.200.errors.source.pointer`; string, optional)
- `messages` (`dns-records-for-a-zone-list-dns-records.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dns-records-for-a-zone-list-dns-records.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dns-records-for-a-zone-list-dns-records.response.200.messages.message`; string, required)
  - `documentation_url` (`dns-records-for-a-zone-list-dns-records.response.200.messages.documentation_url`; string, optional)
  - `source` (`dns-records-for-a-zone-list-dns-records.response.200.messages.source`; object, optional)
    - `pointer` (`dns-records-for-a-zone-list-dns-records.response.200.messages.source.pointer`; string, optional)
- `success` (`dns-records-for-a-zone-list-dns-records.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`dns-records-for-a-zone-list-dns-records.response.200.result_info`; object, optional)
  - `cursor` (`dns-records-for-a-zone-list-dns-records.response.200.result_info.cursor`; string, optional) — Opaque token for the next page. Omitted on the last page.
  - `prev_cursor` (`dns-records-for-a-zone-list-dns-records.response.200.result_info.prev_cursor`; string, optional) — Opaque token for the previous page. Omitted on the first page.
- `result` (`dns-records-for-a-zone-list-dns-records.response.200.result`; array of dns-records\_dns-record-response, optional)
  - `created_on` (`dns-records-for-a-zone-list-dns-records.response.200.result.created_on`; string, required) — When the record was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`dns-records-for-a-zone-list-dns-records.response.200.result.id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `meta` (`dns-records-for-a-zone-list-dns-records.response.200.result.meta`; object, required) — Extra Cloudflare-specific metadata about the record.
    - `dead_glue` (`dns-records-for-a-zone-list-dns-records.response.200.result.meta.dead_glue`; boolean, optional) — Whether this glue record is not served because a shallower NS delegation takes precedence over the deeper delegation that needs it. Present only when true; reachable glue carries only `is_glue`. See [Unreachable glue records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records#unreachable-glue-records).
      - example: `true`
    - `is_glue` (`dns-records-for-a-zone-list-dns-records.response.200.result.meta.is_glue`; boolean, optional) — Whether this A or AAAA record is glue for a subdomain NS delegation. See [Glue records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records#glue-records).
      - example: `true`
    - `shadowed_by` (`dns-records-for-a-zone-list-dns-records.response.200.result.meta.shadowed_by`; array of string, optional) — IDs of the NS records that shadow this record. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
    - `shadowed_records_count` (`dns-records-for-a-zone-list-dns-records.response.200.result.meta.shadowed_records_count`; integer, optional) — Number of records shadowed by this NS delegation. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
      - maximum: `10000` · minimum: `0` · example: `42`
  - `modified_on` (`dns-records-for-a-zone-list-dns-records.response.200.result.modified_on`; string, required) — When the record was last modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `proxiable` (`dns-records-for-a-zone-list-dns-records.response.200.result.proxiable`; boolean, required) — Whether the record can be proxied by Cloudflare or not.
    - example: `true`
  - `comment_modified_on` (`dns-records-for-a-zone-list-dns-records.response.200.result.comment_modified_on`; string, optional) — When the record comment was last modified. Omitted if there is no comment.
    - format: `date-time` · example: `"2024-01-01T05:20:00.12345Z"`
  - `tags_modified_on` (`dns-records-for-a-zone-list-dns-records.response.200.result.tags_modified_on`; string, optional) — When the record tags were last modified. Omitted if there are no tags.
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

List DNS Records response failure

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

- `errors` (`dns-records-for-a-zone-list-dns-records.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-records-for-a-zone-list-dns-records.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dns-records-for-a-zone-list-dns-records.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dns-records-for-a-zone-list-dns-records.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns/records/methods/list/index.md
