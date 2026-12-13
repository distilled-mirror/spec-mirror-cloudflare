---
title: "Export DNS Records"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Export DNS Records

Path: API Reference › DNS › Records

`GET /zones/{zone_id}/dns_records/export`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records/export`

Export your [BIND config](https://en.wikipedia.org/wiki/Zone_file "Zone file") through this endpoint. Use the same record filters as the List DNS Records endpoint to export only matching stored records.

By default, the SOA record (stored or generated) and assigned apex NS records, where applicable, are included regardless of filters. Secondary zones must have a stored SOA record to export in this mode. Set `include_generated_records=false` to export only matching stored records, without adding the SOA/nameserver section or requiring secondary zones to have an SOA record. Matching stored SOA and NS records are still exported. This may produce a partial zone rather than a complete zone. Workers-managed records are never exported.

The export returns at most 5,000,000 matching stored records, in addition to any automatically included SOA and assigned apex NS records. It is not paginated and does not support `page`, `per_page`, `order`, `direction`, `cursor`, or `prev_cursor`.

`include_shadow_metadata=true` is required when using `shadowed_by_name`; it does not add shadow metadata to the BIND output.

See [the documentation](https://developers.cloudflare.com/dns/manage-dns-records/how-to/import-and-export/ "Import and export records") for more information.

Accepted token permissions (at least one required): `DNS Read`, `DNS Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`dns-records-for-a-zone-export-dns-records.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `include_generated_records` (`dns-records-for-a-zone-export-dns-records.query.include_generated_records`; boolean, optional) — Whether to add the SOA and assigned apex NS records independently of the record filters. Set to `false` to export only matching stored records. Matching stored SOA and NS records are still exported.
  - default: `true` · example: `false`
- `name` (`dns-records-for-a-zone-export-dns-records.query.name`; string, optional) — Exact value of the DNS record name. This is a convenience alias for `name.exact`.
  - example: `"www.example.com"`
- `name.exact` (`dns-records-for-a-zone-export-dns-records.query.name.exact`; string, optional) — Exact value of the DNS record name. Name filters are case-insensitive.
  - example: `"www.example.com"`
- `name.contains` (`dns-records-for-a-zone-export-dns-records.query.name.contains`; string, optional) — Substring of the DNS record name. Name filters are case-insensitive.
  - example: `"w.example."`
- `name.startswith` (`dns-records-for-a-zone-export-dns-records.query.name.startswith`; string, optional) — Prefix of the DNS record name. Name filters are case-insensitive.
  - example: `"www.example"`
- `name.endswith` (`dns-records-for-a-zone-export-dns-records.query.name.endswith`; string, optional) — Suffix of the DNS record name. Name filters are case-insensitive.
  - example: `".example.com"`
- `type` (`dns-records-for-a-zone-export-dns-records.query.type`; string, optional) — Record type.
  - one of `"A"`, `"AAAA"`, `"CAA"`, `"CERT"`, `"CNAME"`, `"DNSKEY"`, `"DS"`, `"HTTPS"`, `"LOC"`, `"MX"`, `"NAPTR"`, `"NS"`, `"OPENPGPKEY"`, `"PTR"`, `"SMIMEA"`, `"SRV"`, `"SSHFP"`, `"SVCB"`, `"TLSA"`, `"TXT"`, `"URI"` · example: `"A"`
- `content` (`dns-records-for-a-zone-export-dns-records.query.content`; string, optional) — Exact value of the DNS record content. This is a convenience alias for `content.exact`.
  - example: `"127.0.0.1"`
- `content.exact` (`dns-records-for-a-zone-export-dns-records.query.content.exact`; string, optional) — Exact value of the DNS record content. Content filters are case-insensitive.
  - example: `"127.0.0.1"`
- `content.contains` (`dns-records-for-a-zone-export-dns-records.query.content.contains`; string, optional) — Substring of the DNS record content. Content filters are case-insensitive.
  - example: `"7.0.0."`
- `content.startswith` (`dns-records-for-a-zone-export-dns-records.query.content.startswith`; string, optional) — Prefix of the DNS record content. Content filters are case-insensitive.
  - example: `"127.0."`
- `content.endswith` (`dns-records-for-a-zone-export-dns-records.query.content.endswith`; string, optional) — Suffix of the DNS record content. Content filters are case-insensitive.
  - example: `".0.1"`
- `proxied` (`dns-records-for-a-zone-export-dns-records.query.proxied`; boolean, optional) — Whether the record is receiving the performance and security benefits of Cloudflare.
  - default: `false` · example: `true`
- `match` (`dns-records-for-a-zone-export-dns-records.query.match`; string, optional) — Whether to match all search requirements or at least one (any). If set to `all`, acts like a logical AND between filters. If set to `any`, acts like a logical OR instead. Note that the interaction between tag filters is controlled by the `tag-match` parameter instead.
  - one of `"any"`, `"all"` · default: `"all"` · example: `"any"`
- `comment` (`dns-records-for-a-zone-export-dns-records.query.comment`; string, optional) — Exact value of the DNS record comment. This is a convenience alias for `comment.exact`.
  - example: `"Hello, world"`
- `comment.present` (`dns-records-for-a-zone-export-dns-records.query.comment.present`; string, optional) — If this parameter is present, only records *with* a comment are returned.
- `comment.absent` (`dns-records-for-a-zone-export-dns-records.query.comment.absent`; string, optional) — If this parameter is present, only records *without* a comment are returned.
- `comment.exact` (`dns-records-for-a-zone-export-dns-records.query.comment.exact`; string, optional) — Exact value of the DNS record comment. Comment filters are case-insensitive.
  - example: `"Hello, world"`
- `comment.contains` (`dns-records-for-a-zone-export-dns-records.query.comment.contains`; string, optional) — Substring of the DNS record comment. Comment filters are case-insensitive.
  - example: `"ello, worl"`
- `comment.startswith` (`dns-records-for-a-zone-export-dns-records.query.comment.startswith`; string, optional) — Prefix of the DNS record comment. Comment filters are case-insensitive.
  - example: `"Hello, w"`
- `comment.endswith` (`dns-records-for-a-zone-export-dns-records.query.comment.endswith`; string, optional) — Suffix of the DNS record comment. Comment filters are case-insensitive.
  - example: `"o, world"`
- `tag` (`dns-records-for-a-zone-export-dns-records.query.tag`; string, optional) — Condition on the DNS record tag. Parameter values can be of the form `<tag-name>:<tag-value>` to search for an exact `name:value` pair, or just `<tag-name>` to search for records with a specific tag name regardless of its value. This is a convenience shorthand for the more powerful `tag.<predicate>` parameters. Examples: - `tag=important` is equivalent to `tag.present=important` - `tag=team:DNS` is equivalent to `tag.exact=team:DNS`
  - example: `"team:DNS"`
- `tag.present` (`dns-records-for-a-zone-export-dns-records.query.tag.present`; string, optional) — Name of a tag which must be present on the DNS record. Tag filters are case-insensitive.
  - example: `"important"`
- `tag.absent` (`dns-records-for-a-zone-export-dns-records.query.tag.absent`; string, optional) — Name of a tag which must *not* be present on the DNS record. Tag filters are case-insensitive.
  - example: `"important"`
- `tag.exact` (`dns-records-for-a-zone-export-dns-records.query.tag.exact`; string, optional) — A tag and value, of the form `<tag-name>:<tag-value>`. The API will only return DNS records that have a tag named `<tag-name>` whose value is `<tag-value>`. Tag filters are case-insensitive.
  - example: `"greeting:Hello, world"`
- `tag.contains` (`dns-records-for-a-zone-export-dns-records.query.tag.contains`; string, optional) — A tag and value, of the form `<tag-name>:<tag-value>`. The API will only return DNS records that have a tag named `<tag-name>` whose value contains `<tag-value>`. Tag filters are case-insensitive.
  - example: `"greeting:ello, worl"`
- `tag.startswith` (`dns-records-for-a-zone-export-dns-records.query.tag.startswith`; string, optional) — A tag and value, of the form `<tag-name>:<tag-value>`. The API will only return DNS records that have a tag named `<tag-name>` whose value starts with `<tag-value>`. Tag filters are case-insensitive.
  - example: `"greeting:Hello, w"`
- `tag.endswith` (`dns-records-for-a-zone-export-dns-records.query.tag.endswith`; string, optional) — A tag and value, of the form `<tag-name>:<tag-value>`. The API will only return DNS records that have a tag named `<tag-name>` whose value ends with `<tag-value>`. Tag filters are case-insensitive.
  - example: `"greeting:o, world"`
- `search` (`dns-records-for-a-zone-export-dns-records.query.search`; string, optional) — Allows searching in multiple properties of a DNS record simultaneously. This parameter is intended for human users, not automation. Its exact behavior is intentionally left unspecified and is subject to change in the future. This parameter works independently of the `match` setting. For automated searches, please use the other available parameters.
  - example: `"www.cloudflare.com"`
- `tag_match` (`dns-records-for-a-zone-export-dns-records.query.tag_match`; string, optional) — Whether to match all tag search requirements or at least one (any). If set to `all`, acts like a logical AND between tag filters. If set to `any`, acts like a logical OR instead. Note that the regular `match` parameter is still used to combine the resulting condition with other filters that aren't related to tags. The legacy `tag-match` parameter is an alias for this parameter.
  - one of `"any"`, `"all"` · default: `"all"` · example: `"any"`
- `include_shadow_metadata` (`dns-records-for-a-zone-export-dns-records.query.include_shadow_metadata`; boolean, optional) — Set to `true` to enable the `shadowed_by_name` filter. This does not add shadow metadata to the BIND output.
  - default: `false` · example: `true`
- `shadowed_by_name` (`dns-records-for-a-zone-export-dns-records.query.shadowed_by_name`; string, optional) — Filters the response to records at or below the specified NS delegation name. NS, DS, and NSEC records at the delegation name are excluded because they are not shadowed by that delegation. Those record types are included only when they exist below the delegation. The value must be a non-apex subdomain of the zone. Requires `include_shadow_metadata=true`. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
  - example: `"sub.example.com"`
- `shadowing_name` (`dns-records-for-a-zone-export-dns-records.query.shadowing_name`; string, optional) — Returns NS records that shadow the given name, searching at the name itself and each of its ancestor names within the zone, excluding the zone apex. The value must be a subdomain of the zone; the zone apex is not accepted. See [Shadowed records](https://developers.cloudflare.com/dns/manage-dns-records/reference/shadowed-records).
  - example: `"www.sub.example.com"`

## Code samples

### cf CLI

```cf
cf dns records export
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records/export \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.dns.records.export({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.dns.records.export(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response)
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
  response, err := client.DNS.Records.Export(context.TODO(), dns.RecordExportParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Export DNS Records response

#### Example

```text
www.example.com. 300 IN  A 127.0.0.1

```

#### Body (text/plain)

Type: `string`

- example: `"www.example.com. 300 IN  A 127.0.0.1\n"`

### 4XX

Export DNS Records response failure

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

- `errors` (`dns-records-for-a-zone-export-dns-records.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dns-records-for-a-zone-export-dns-records.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dns-records-for-a-zone-export-dns-records.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dns-records-for-a-zone-export-dns-records.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/dns/records/methods/export/index.md
