---
title: "Re-prioritize SSL Certificates"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Re-prioritize SSL Certificates

Path: API Reference › SSL › Custom Certificates › Prioritize

`PUT /zones/{zone_id}/custom_certificates/prioritize`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/custom_certificates/prioritize`

If a zone has multiple SSL certificates, you can set the order in which they should be used during a request. The higher priority will break ties across overlapping 'legacy_custom' certificates.

Accepted token permissions (at least one required): `Access: Mutual TLS Certificates Write`, `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `certificates` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.certificates`; array of object, required) — Array of ordered certificates.
  - example: `[{"id":"5a7805061c76ada191ed06f989cc3dac","priority":2},{"id":"9a7806061c88ada191ed06f989cc3dac","priority":1}]`
  - `priority` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.certificates.priority`; number, optional) — The order/priority in which the certificate will be used in a request. The higher priority will break ties across overlapping 'legacy_custom' certificates, but 'legacy_custom' certificates will always supercede 'sni_custom' certificates.
    - example: `1`

## Example request

```json
{
  "certificates": [
    {
      "id": "5a7805061c76ada191ed06f989cc3dac",
      "priority": 2
    },
    {
      "id": "9a7806061c88ada191ed06f989cc3dac",
      "priority": 1
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf ssl custom-certificates prioritize update \
    --certificates <certificates>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/custom_certificates/prioritize \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"certificates":[{"id":"5a7805061c76ada191ed06f989cc3dac","priority":2},{"id":"9a7806061c88ada191ed06f989cc3dac","priority":1}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const customCertificate of client.customCertificates.prioritize.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  certificates: [{}, {}],
})) {
  console.log(customCertificate.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.custom_certificates.prioritize.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    certificates=[{}, {}],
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
  "github.com/cloudflare/cloudflare-go/custom_certificates"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.CustomCertificates.Prioritize.Update(context.TODO(), custom_certificates.PrioritizeUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Certificates: cloudflare.F([]custom_certificates.PrioritizeUpdateParamsCertificate{custom_certificates.PrioritizeUpdateParamsCertificate{

    }, custom_certificates.PrioritizeUpdateParamsCertificate{

    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Re-prioritize SSL Certificates response.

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
    "total_pages": 100
  },
  "result": [
    {
      "bundle_method": "ubiquitous",
      "custom_csr_id": "7b163417-1d2b-4c84-a38a-2fb7a0cd7752",
      "expires_on": "2016-01-01T05:20:00Z",
      "geo_restrictions": {
        "label": "us"
      },
      "hosts": [
        "example.com"
      ],
      "id": "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60",
      "issuer": "GlobalSign",
      "keyless_server": {
        "created_on": "2014-01-01T05:20:00Z",
        "enabled": false,
        "host": "example.com",
        "id": "4d2844d2ce78891c34d0b6c0535a291e",
        "modified_on": "2014-01-01T05:20:00Z",
        "name": "example.com Keyless SSL",
        "permissions": [
          "#ssl:read",
          "#ssl:edit"
        ],
        "port": 24008,
        "status": "active",
        "tunnel": {
          "private_ip": "10.0.0.1",
          "vnet_id": "7365377a-85a4-4390-9480-531ef7dc7a3c"
        }
      },
      "modified_on": "2014-01-01T05:20:00Z",
      "policy_restrictions": "(country: US) or (region: EU)",
      "priority": 1,
      "signature": "SHA256WithRSA",
      "status": "active",
      "uploaded_on": "2014-01-01T05:20:00Z",
      "zone_id": "023e105f4ecef8ad9ca31a8372d0c353"
    }
  ]
}
```

- `errors` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.errors.source`; object, optional)
    - `pointer` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.messages.source`; object, optional)
    - `pointer` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result_info`; object, optional)
  - `count` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result`; array of object, optional)
  - `id` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.id`; string, required) — Custom certificate identifier tag.
    - maxLength: `36` · example: `"2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"`
  - `zone_id` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.zone_id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `bundle_method` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.bundle_method`; string, optional) — A ubiquitous bundle has the highest probability of being verified everywhere, even by clients using outdated or unusual trust stores. An optimal bundle uses the shortest chain and newest intermediates. And the force bundle verifies the chain, but does not otherwise modify it.
    - one of `"ubiquitous"`, `"optimal"`, `"force"` · default: `"ubiquitous"` · example: `"ubiquitous"`
  - `custom_csr_id` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.custom_csr_id`; string, optional) — The identifier for the Custom CSR that was used.
    - example: `"7b163417-1d2b-4c84-a38a-2fb7a0cd7752"`
  - `expires_on` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.expires_on`; string, optional) — When the certificate from the authority expires.
    - format: `date-time` · example: `"2016-01-01T05:20:00Z"`
  - `geo_restrictions` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.geo_restrictions`; object, optional) — Specify the region where your private key can be held locally for optimal TLS performance. HTTPS connections to any excluded data center will still be fully encrypted, but will incur some latency while Keyless SSL is used to complete the handshake with the nearest allowed data center. Options allow distribution to only to U.S. data centers, only to E.U. data centers, or only to highest security data centers. Default distribution is to all Cloudflare datacenters, for optimal performance.
    - `label` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.geo_restrictions.label`; string, optional)
      - one of `"us"`, `"eu"`, `"highest_security"` · example: `"us"`
  - `hosts` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.hosts`; array of string, optional)
    - maxLength: `253`
  - `issuer` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.issuer`; string, optional) — The certificate authority that issued the certificate.
    - example: `"GlobalSign"`
  - `keyless_server` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.keyless_server`; object, optional)
    - `created_on` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.keyless_server.created_on`; string, required) — When the Keyless SSL was created.
      - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
    - `enabled` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.keyless_server.enabled`; boolean, required) — Whether or not the Keyless SSL is on or off.
      - example: `false`
    - `host` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.keyless_server.host`; string, required) — The keyless SSL name.
      - format: `hostname` · maxLength: `253` · example: `"example.com"`
    - `id` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.keyless_server.id`; string, required) — Keyless certificate identifier tag.
      - maxLength: `32` · example: `"4d2844d2ce78891c34d0b6c0535a291e"`
    - `modified_on` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.keyless_server.modified_on`; string, required) — When the Keyless SSL was last modified.
      - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
    - `name` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.keyless_server.name`; string, required) — The keyless SSL name.
      - maxLength: `180` · example: `"example.com Keyless SSL"`
    - `permissions` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.keyless_server.permissions`; array of string, required) — Available permissions for the Keyless SSL for the current user requesting the item.
      - example: `["#ssl:read","#ssl:edit"]`
    - `port` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.keyless_server.port`; number, required) — The keyless SSL port used to communicate between Cloudflare and the client's Keyless SSL server.
      - maxLength: `65535` · default: `24008` · example: `24008`
    - `status` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.keyless_server.status`; string, required) — Status of the Keyless SSL.
      - one of `"active"`, `"deleted"` · example: `"active"`
    - `tunnel` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.keyless_server.tunnel`; object, optional) — Configuration for using Keyless SSL through a Cloudflare Tunnel.
      - `private_ip` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.keyless_server.tunnel.private_ip`; string, required) — Private IP of the Key Server Host.
        - example: `"10.0.0.1"`
      - `vnet_id` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.keyless_server.tunnel.vnet_id`; string, required) — Cloudflare Tunnel Virtual Network ID.
        - example: `"7365377a-85a4-4390-9480-531ef7dc7a3c"`
  - `modified_on` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.modified_on`; string, optional) — When the certificate was last modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
  - `policy_restrictions` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.policy_restrictions`; string, optional) — The policy restrictions returned by the API. This field is returned in responses when a policy has been set. The API accepts the "policy" field in requests but returns this field as "policy_restrictions" in responses. Specifies the region(s) where your private key can be held locally for optimal TLS performance. Format is a boolean expression, for example: "(country: US) or (region: EU)"
    - example: `"(country: US) or (region: EU)"`
  - `priority` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.priority`; number, optional) — The order/priority in which the certificate will be used in a request. The higher priority will break ties across overlapping 'legacy_custom' certificates, but 'legacy_custom' certificates will always supercede 'sni_custom' certificates.
    - example: `1`
  - `signature` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.signature`; string, optional) — The type of hash used for the certificate.
    - example: `"SHA256WithRSA"`
  - `status` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.status`; string, optional) — Status of the zone's custom SSL.
    - one of `"active"`, `"expired"`, `"deleted"`, `"pending"`, `"initializing"` · example: `"active"`
  - `uploaded_on` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.200.result.uploaded_on`; string, optional) — When the certificate was uploaded to Cloudflare.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`

### 4XX

Re-prioritize SSL Certificates response failure.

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": null
}
```

- `errors` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.4XX.result_info`; object, optional)
  - `count` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`custom-ssl-for-a-zone-re-prioritize-ssl-certificates.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/custom-certificates/prioritize/methods/update/index.md
