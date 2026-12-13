---
title: "List Custom Hostnames"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Custom Hostnames

Path: API Reference › Custom Hostnames

`GET /zones/{zone_id}/custom_hostnames`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/custom_hostnames`

List, search, sort, and filter all of your custom hostnames.

Accepted token permissions (at least one required): `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`custom-hostname-for-a-zone-list-custom-hostnames.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `hostname` (`custom-hostname-for-a-zone-list-custom-hostnames.query.hostname`; string, optional) — Fully qualified domain name to match against. This parameter cannot be used with the 'id', 'hostname.exact', 'hostname.contain', or 'hostname.startsWith' parameters.
  - maxLength: `255` · example: `"app.example.com"`
- `hostname.exact` (`custom-hostname-for-a-zone-list-custom-hostnames.query.hostname.exact`; string, optional) — Fully qualified domain name to match against. This parameter cannot be used with the 'id', 'hostname', 'hostname.contain', or 'hostname.startsWith' parameters.
  - maxLength: `255` · example: `"app.example.com"`
- `hostname.startsWith` (`custom-hostname-for-a-zone-list-custom-hostnames.query.hostname.startsWith`; string, optional) — Filters hostnames by a prefix match on the hostname value. This parameter cannot be used with the 'id', 'hostname', 'hostname.exact', or 'hostname.contain' parameters.
  - maxLength: `255` · example: `"app"`
- `hostname.contain` (`custom-hostname-for-a-zone-list-custom-hostnames.query.hostname.contain`; string, optional) — Filters hostnames by a substring match on the hostname value. This parameter cannot be used with the 'id', 'hostname', 'hostname.exact', or 'hostname.startsWith' parameters.
  - maxLength: `255` · example: `"example.com"`
- `id` (`custom-hostname-for-a-zone-list-custom-hostnames.query.id`; string, optional) — Hostname ID to match against. This ID was generated and returned during the initial custom_hostname creation. This parameter cannot be used with the 'hostname', 'hostname.exact', 'hostname.contain', or 'hostname.startsWith' parameters.
  - maxLength: `36` · minLength: `36` · example: `"0d89c70d-ad9f-4843-b99f-6cc0252067e9"`
- `page` (`custom-hostname-for-a-zone-list-custom-hostnames.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`custom-hostname-for-a-zone-list-custom-hostnames.query.per_page`; number, optional) — Number of hostnames per page.
  - maximum: `1000` · minimum: `5` · default: `20`
- `order` (`custom-hostname-for-a-zone-list-custom-hostnames.query.order`; string, optional) — Field to order hostnames by.
  - one of `"ssl"`, `"ssl_status"` · default: `"ssl"` · example: `"ssl"`
- `direction` (`custom-hostname-for-a-zone-list-custom-hostnames.query.direction`; string, optional) — Direction to order hostnames.
  - one of `"asc"`, `"desc"` · example: `"desc"`
- `ssl_status` (`custom-hostname-for-a-zone-list-custom-hostnames.query.ssl_status`; string, optional) — Filter by SSL certificate status.
  - one of `"initializing"`, `"pending_validation"`, `"deleted"`, `"pending_issuance"`, `"pending_deployment"`, `"pending_deletion"`, `"pending_expiration"`, `"expired"`, `"active"`, `"initializing_timed_out"`, `"validation_timed_out"`, `"issuance_timed_out"`, `"deployment_timed_out"`, `"deletion_timed_out"`, `"pending_cleanup"`, `"staging_deployment"`, `"staging_active"`, `"deactivating"`, `"inactive"`, `"backup_issued"`, `"holding_deployment"` · example: `"active"`
- `hostname_status` (`custom-hostname-for-a-zone-list-custom-hostnames.query.hostname_status`; string, optional) — Filter by the hostname's activation status.
  - one of `"active"`, `"pending"`, `"active_redeploying"`, `"moved"`, `"pending_deletion"`, `"deleted"`, `"pending_blocked"`, `"pending_migration"`, `"pending_provisioned"`, `"test_pending"`, `"test_active"`, `"test_active_apex"`, `"test_blocked"`, `"test_failed"`, `"provisioned"`, `"blocked"` · example: `"provisioned"`
- `certificate_authority` (`custom-hostname-for-a-zone-list-custom-hostnames.query.certificate_authority`; string, optional) — Filter by the certificate authority that issued the SSL certificate.
  - one of `"google"`, `"lets_encrypt"`, `"ssl_com"` · example: `"google"`
- `wildcard` (`custom-hostname-for-a-zone-list-custom-hostnames.query.wildcard`; boolean, optional) — Filter by whether the custom hostname is a wildcard hostname.
  - example: `false`
- `custom_origin_server` (`custom-hostname-for-a-zone-list-custom-hostnames.query.custom_origin_server`; string, optional) — Filter by custom origin server name.
  - example: `"origin2.example.com"`
- `ssl` (`custom-hostname-for-a-zone-list-custom-hostnames.query.ssl`; integer, optional) — Whether to filter hostnames based on if they have SSL enabled.
  - one of `0`, `1` · default: `0`

## Code samples

### cf CLI

```cf
cf custom-hostnames list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/custom_hostnames \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const customHostnameListResponse of client.customHostnames.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(customHostnameListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.custom_hostnames.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/custom_hostnames"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.CustomHostnames.List(context.TODO(), custom_hostnames.CustomHostnameListParams{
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
data "cloudflare_custom_hostname" "example_custom_hostname" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  custom_hostname_id = "0d89c70d-ad9f-4843-b99f-6cc0252067e9"
}

data "cloudflare_custom_hostnames" "example_custom_hostnames" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  id = "0d89c70d-ad9f-4843-b99f-6cc0252067e9"
  certificate_authority = "google"
  custom_origin_server = "origin2.example.com"
  direction = "desc"
  hostname = {
    contain = "example.com"
    exact = "app.example.com"
    starts_with = "app"
  }
  hostname_status = "provisioned"
  ssl_status = "active"
  wildcard = false
}
```

## Responses

### 200

List Custom Hostnames response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "hostname": "app.example.com",
      "id": "0d89c70d-ad9f-4843-b99f-6cc0252067e9",
      "ssl": {
        "bundle_method": "ubiquitous",
        "certificate_authority": "google",
        "custom_csr_id": "7b163417-1d2b-4c84-a38a-2fb7a0cd7752",
        "dcv_delegation_records": [
          {
            "cname": "_acme-challenge.example.com",
            "cname_target": "dcv.cloudflare.com",
            "emails": [
              "administrator@example.com",
              "webmaster@example.com"
            ],
            "http_body": "ca3-574923932a82475cb8592200f1a2a23d",
            "http_url": "http://app.example.com/.well-known/pki-validation/ca3-da12a1c25e7b48cf80408c6c1763b8a2.txt",
            "status": "pending",
            "txt_name": "_acme-challenge.app.example.com",
            "txt_value": "810b7d5f01154524b961ba0cd578acc2"
          }
        ],
        "expires_on": "2021-02-06T18:11:23.531995Z",
        "hosts": [
          "app.example.com",
          "*.app.example.com"
        ],
        "id": "0d89c70d-ad9f-4843-b99f-6cc0252067e9",
        "issuer": "DigiCertInc",
        "method": "txt",
        "serial_number": "6743787633689793699141714808227354901",
        "settings": {
          "ciphers": [
            "ECDHE-RSA-AES128-GCM-SHA256",
            "AES128-SHA"
          ],
          "early_hints": "on",
          "http2": "on",
          "min_tls_version": "1.2",
          "tls_1_3": "on"
        },
        "signature": "SHA256WithRSA",
        "status": "pending_validation",
        "type": "dv",
        "uploaded_on": "2020-02-06T18:11:23.531995Z",
        "validation_errors": [
          {
            "message": "SERVFAIL looking up CAA for app.example.com"
          }
        ],
        "validation_records": [
          {
            "cname": "_acme-challenge.example.com",
            "cname_target": "dcv.cloudflare.com",
            "emails": [
              "administrator@example.com",
              "webmaster@example.com"
            ],
            "http_body": "ca3-574923932a82475cb8592200f1a2a23d",
            "http_url": "http://app.example.com/.well-known/pki-validation/ca3-da12a1c25e7b48cf80408c6c1763b8a2.txt",
            "status": "pending",
            "txt_name": "_acme-challenge.app.example.com",
            "txt_value": "810b7d5f01154524b961ba0cd578acc2"
          }
        ],
        "wildcard": false
      },
      "created_at": "2020-02-06T18:11:23.531995Z",
      "custom_metadata": {
        "property1": "string",
        "property2": "string"
      },
      "custom_origin_server": "origin2.example.com",
      "custom_origin_sni": "sni.example.com",
      "ownership_verification": {
        "name": "_cf-custom-hostname.app.example.com",
        "type": "txt",
        "value": "5cc07c04-ea62-4a5a-95f0-419334a875a4"
      },
      "ownership_verification_http": {
        "http_body": "5cc07c04-ea62-4a5a-95f0-419334a875a4",
        "http_url": "http://custom.test.com/.well-known/cf-custom-hostname-challenge/0d89c70d-ad9f-4843-b99f-6cc0252067e9"
      },
      "status": "pending",
      "verification_errors": [
        "None of the A or AAAA records are owned by this account and the pre-generated ownership verification token was not found."
      ]
    }
  ],
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  }
}
```

- `errors` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.errors.source`; object, optional)
    - `pointer` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.messages`; array of string, required) — Informational messages returned by the custom hostname API.
  - example: `[]`
- `success` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result`; array of object, optional)
  - `hostname` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.hostname`; string, required) — The custom hostname that will point to your hostname via CNAME.
    - maxLength: `255` · example: `"app.example.com"`
  - `id` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.id`; string, required) — Custom hostname identifier tag.
    - maxLength: `36` · minLength: `36` · example: `"0d89c70d-ad9f-4843-b99f-6cc0252067e9"`
  - `created_at` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.created_at`; string, optional) — This is the time the hostname was created.
    - format: `date-time` · example: `"2020-02-06T18:11:23.531995Z"`
  - `custom_metadata` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.custom_metadata`; map of string, optional) — Unique key/value metadata for this hostname. These are per-hostname (customer) settings.
  - `custom_origin_server` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.custom_origin_server`; string, optional) — a valid hostname that’s been added to your DNS zone as an A, AAAA, or CNAME record.
    - example: `"origin2.example.com"`
  - `custom_origin_sni` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.custom_origin_sni`; string, optional) — A hostname that will be sent to your custom origin server as SNI for TLS handshake. This can be a valid subdomain of the zone or custom origin server name or the string ':request_host_header:' which will cause the host header in the request to be used as SNI. Not configurable with default/fallback origin server.
    - example: `"sni.example.com"`
  - `ownership_verification` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ownership_verification`; tls-certificates-and-hostnames\_ownership\_verification, optional) — This is a record which can be placed to activate a hostname.
    - one of the following:
      - `object`
        - `name` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ownership_verification.1.name`; string, optional) — DNS Name for record.
          - example: `"_cf-custom-hostname.app.example.com"`
        - `type` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ownership_verification.1.type`; string, optional) — DNS Record type.
          - one of `"txt"` · example: `"txt"`
        - `value` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ownership_verification.1.value`; string, optional) — Content for the record.
          - example: `"5cc07c04-ea62-4a5a-95f0-419334a875a4"`
  - `ownership_verification_http` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ownership_verification_http`; tls-certificates-and-hostnames\_ownership\_verification\_http, optional) — This presents the token to be served by the given http url to activate a hostname.
    - one of the following:
      - `object`
        - `http_body` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ownership_verification_http.1.http_body`; string, optional) — Token to be served.
          - example: `"5cc07c04-ea62-4a5a-95f0-419334a875a4"`
        - `http_url` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ownership_verification_http.1.http_url`; string, optional) — The HTTP URL that will be checked during custom hostname verification and where the customer should host the token.
          - example: `"http://custom.test.com/.well-known/cf-custom-hostname-challenge/0d89c70d-ad9f-4843-b99f-6cc0252067e9"`
  - `ssl` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl`; tls-certificates-and-hostnames\_ssl, optional) — SSL properties for the custom hostname.
    - one of the following:
      - `object`
        - `bundle_method` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.bundle_method`; string, optional) — A ubiquitous bundle has the highest probability of being verified everywhere, even by clients using outdated or unusual trust stores. An optimal bundle uses the shortest chain and newest intermediates. And the force bundle verifies the chain, but does not otherwise modify it.
          - one of `"ubiquitous"`, `"optimal"`, `"force"` · default: `"ubiquitous"` · example: `"ubiquitous"`
        - `certificate_authority` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.certificate_authority`; string, optional) — The Certificate Authority that will issue the certificate.
          - one of `"digicert"`, `"google"`, `"lets_encrypt"`, `"ssl_com"` · example: `"google"`
        - `custom_csr_id` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.custom_csr_id`; string, optional) — The identifier for the Custom CSR that was used.
          - example: `"7b163417-1d2b-4c84-a38a-2fb7a0cd7752"`
        - `dcv_delegation_records` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.dcv_delegation_records`; array of object, optional) — DCV Delegation records for domain validation.
          - `cname` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.dcv_delegation_records.cname`; string, optional) — The CNAME record hostname for DCV delegation.
            - example: `"_acme-challenge.example.com"`
          - `cname_target` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.dcv_delegation_records.cname_target`; string, optional) — The CNAME record target value for DCV delegation.
            - example: `"dcv.cloudflare.com"`
          - `emails` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.dcv_delegation_records.emails`; array of string, optional) — The set of email addresses that the certificate authority (CA) will use to complete domain validation.
            - example: `["administrator@example.com","webmaster@example.com"]`
          - `http_body` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.dcv_delegation_records.http_body`; string, optional) — The content that the certificate authority (CA) will expect to find at the http_url during the domain validation.
            - example: `"ca3-574923932a82475cb8592200f1a2a23d"`
          - `http_url` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.dcv_delegation_records.http_url`; string, optional) — The url that will be checked during domain validation.
            - example: `"http://app.example.com/.well-known/pki-validation/ca3-da12a1c25e7b48cf80408c6c1763b8a2.txt"`
          - `status` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.dcv_delegation_records.status`; string, optional) — Status of the validation record.
            - example: `"pending"`
          - `txt_name` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.dcv_delegation_records.txt_name`; string, optional) — The hostname that the certificate authority (CA) will check for a TXT record during domain validation .
            - example: `"_acme-challenge.app.example.com"`
          - `txt_value` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.dcv_delegation_records.txt_value`; string, optional) — The TXT record that the certificate authority (CA) will check during domain validation.
            - example: `"810b7d5f01154524b961ba0cd578acc2"`
        - `expires_on` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.expires_on`; string, optional) — The time the custom certificate expires on.
          - format: `date-time` · example: `"2021-02-06T18:11:23.531995Z"`
        - `hosts` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.hosts`; array of string, optional) — A list of Hostnames on a custom uploaded certificate.
          - example: `["app.example.com","*.app.example.com"]`
        - `id` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.id`; string, optional) — Custom hostname SSL identifier tag.
          - maxLength: `36` · minLength: `36` · example: `"0d89c70d-ad9f-4843-b99f-6cc0252067e9"`
        - `issuer` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.issuer`; string, optional) — The issuer on a custom uploaded certificate.
          - example: `"DigiCertInc"`
        - `method` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.method`; string, optional) — Domain control validation (DCV) method used for this hostname.
          - one of `"http"`, `"txt"`, `"email"` · example: `"txt"`
        - `serial_number` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.serial_number`; string, optional) — The serial number on a custom uploaded certificate.
          - example: `"6743787633689793699141714808227354901"`
        - `settings` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.settings`; object, optional) — SSL specific settings.
          - `ciphers` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.settings.ciphers`; array of string, optional) — An allowlist of ciphers for TLS termination. These ciphers must be in the BoringSSL format.
            - example: `["ECDHE-RSA-AES128-GCM-SHA256","AES128-SHA"]`
          - `early_hints` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.settings.early_hints`; string, optional) — Whether or not Early Hints is enabled.
            - one of `"on"`, `"off"` · example: `"on"`
          - `http2` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.settings.http2`; string, optional) — Whether or not HTTP2 is enabled.
            - one of `"on"`, `"off"` · example: `"on"`
          - `min_tls_version` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.settings.min_tls_version`; string, optional) — The minimum TLS version supported.
            - one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"` · example: `"1.2"`
          - `tls_1_3` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.settings.tls_1_3`; string, optional) — Whether or not TLS 1.3 is enabled.
            - one of `"on"`, `"off"` · example: `"on"`
        - `signature` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.signature`; string, optional) — The signature on a custom uploaded certificate.
          - example: `"SHA256WithRSA"`
        - `status` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.status`; string, optional) — Status of the hostname's SSL certificates.
          - one of `"initializing"`, `"pending_validation"`, `"deleted"`, `"pending_issuance"`, `"pending_deployment"`, `"pending_deletion"`, `"pending_expiration"`, `"expired"`, `"active"`, `"initializing_timed_out"`, `"validation_timed_out"`, `"issuance_timed_out"`, `"deployment_timed_out"`, `"deletion_timed_out"`, `"pending_cleanup"`, `"staging_deployment"`, `"staging_active"`, `"deactivating"`, `"inactive"`, `"backup_issued"`, `"holding_deployment"` · example: `"pending_validation"`
        - `type` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.type`; string, optional) — Level of validation to be used for this hostname. Domain validation (dv) must be used.
          - one of `"dv"` · example: `"dv"`
        - `uploaded_on` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.uploaded_on`; string, optional) — The time the custom certificate was uploaded.
          - format: `date-time` · example: `"2020-02-06T18:11:23.531995Z"`
        - `validation_errors` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.validation_errors`; array of object, optional) — Domain validation errors that have been received by the certificate authority (CA).
          - `message` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.validation_errors.message`; string, optional) — A domain validation error.
            - example: `"SERVFAIL looking up CAA for app.example.com"`
        - `validation_records` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.validation_records`; array of object, optional)
          - `cname` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.validation_records.cname`; string, optional) — The CNAME record hostname for DCV delegation.
            - example: `"_acme-challenge.example.com"`
          - `cname_target` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.validation_records.cname_target`; string, optional) — The CNAME record target value for DCV delegation.
            - example: `"dcv.cloudflare.com"`
          - `emails` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.validation_records.emails`; array of string, optional) — The set of email addresses that the certificate authority (CA) will use to complete domain validation.
            - example: `["administrator@example.com","webmaster@example.com"]`
          - `http_body` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.validation_records.http_body`; string, optional) — The content that the certificate authority (CA) will expect to find at the http_url during the domain validation.
            - example: `"ca3-574923932a82475cb8592200f1a2a23d"`
          - `http_url` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.validation_records.http_url`; string, optional) — The url that will be checked during domain validation.
            - example: `"http://app.example.com/.well-known/pki-validation/ca3-da12a1c25e7b48cf80408c6c1763b8a2.txt"`
          - `status` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.validation_records.status`; string, optional) — Status of the validation record.
            - example: `"pending"`
          - `txt_name` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.validation_records.txt_name`; string, optional) — The hostname that the certificate authority (CA) will check for a TXT record during domain validation .
            - example: `"_acme-challenge.app.example.com"`
          - `txt_value` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.validation_records.txt_value`; string, optional) — The TXT record that the certificate authority (CA) will check during domain validation.
            - example: `"810b7d5f01154524b961ba0cd578acc2"`
        - `wildcard` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.ssl.1.wildcard`; boolean, optional) — Indicates whether the certificate covers a wildcard.
          - example: `false`
  - `status` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.status`; string, optional) — Status of the hostname's activation.
    - one of `"active"`, `"pending"`, `"active_redeploying"`, `"moved"`, `"pending_deletion"`, `"deleted"`, `"pending_blocked"`, `"pending_migration"`, `"pending_provisioned"`, `"test_pending"`, `"test_active"`, `"test_active_apex"`, `"test_blocked"`, `"test_failed"`, `"provisioned"`, `"blocked"` · example: `"pending"`
  - `verification_errors` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result.verification_errors`; array of string, optional) — These are errors that were encountered while trying to activate a hostname.
    - example: `["None of the A or AAAA records are owned by this account and the pre-generated ownership verification token was not found."]`
- `result_info` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result_info`; object, optional)
  - `count` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`custom-hostname-for-a-zone-list-custom-hostnames.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

List Custom Hostnames response failure.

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
  "result": null,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  }
}
```

- `errors` (`custom-hostname-for-a-zone-list-custom-hostnames.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-hostname-for-a-zone-list-custom-hostnames.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`custom-hostname-for-a-zone-list-custom-hostnames.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`custom-hostname-for-a-zone-list-custom-hostnames.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`custom-hostname-for-a-zone-list-custom-hostnames.response.4XX.result_info`; object, optional)
  - `count` (`custom-hostname-for-a-zone-list-custom-hostnames.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`custom-hostname-for-a-zone-list-custom-hostnames.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`custom-hostname-for-a-zone-list-custom-hostnames.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`custom-hostname-for-a-zone-list-custom-hostnames.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`custom-hostname-for-a-zone-list-custom-hostnames.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/custom-hostnames/methods/list/index.md
