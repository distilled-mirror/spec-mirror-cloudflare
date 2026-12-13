---
title: "List mTLS certificate associations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List mTLS certificate associations

Path: API Reference › SSL › Mtls Certificates › Associations

`GET /accounts/{account_id}/mtls_certificates/{mtls_certificate_id}/associations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/mtls_certificates/{mtls_certificate_id}/associations`

Lists all active associations between the certificate and Cloudflare services.

Accepted token permissions (at least one required): `Account: SSL and Certificates Read`, `Account: SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `mtls_certificate_id` (`m-tls-certificate-management-list-m-tls-certificate-associations.path.mtls_certificate_id`; string, required) — Certificate identifier tag.
  - maxLength: `36` · example: `"2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"`
- `account_id` (`m-tls-certificate-management-list-m-tls-certificate-associations.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf ssl mtls-certificates associations list \
    --mtls-certificate-id <mtls-certificate-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/mtls_certificates/$MTLS_CERTIFICATE_ID/associations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const certificateAsssociation of client.mtlsCertificates.associations.get(
  '2458ce5a-0c35-4c7f-82c7-8e9487d3ff60',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(certificateAsssociation.service);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.mtls_certificates.associations.get(
    mtls_certificate_id="2458ce5a-0c35-4c7f-82c7-8e9487d3ff60",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.service)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/mtls_certificates"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.MTLSCertificates.Associations.Get(
    context.TODO(),
    "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60",
    mtls_certificates.AssociationGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_mtls_certificate_associations" "example_mtls_certificate_associations" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  mtls_certificate_id = "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"
}
```

## Responses

### 200

List mTLS certificate associations response.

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
      "service": "gateway",
      "status": "pending_deployment"
    }
  ]
}
```

- `errors` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.errors.message`; string, required)
  - `documentation_url` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.errors.documentation_url`; string, optional)
  - `source` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.errors.source`; object, optional)
    - `pointer` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.errors.source.pointer`; string, optional)
- `messages` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.messages.message`; string, required)
  - `documentation_url` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.messages.documentation_url`; string, optional)
  - `source` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.messages.source`; object, optional)
    - `pointer` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.messages.source.pointer`; string, optional)
- `success` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.result_info`; object, optional)
  - `count` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.result`; array of object, optional)
  - `service` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.result.service`; string, optional) — The service using the certificate.
    - example: `"gateway"`
  - `status` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.200.result.status`; string, optional) — Certificate deployment status for the given service.
    - example: `"pending_deployment"`

### 4XX

List mTLS certificate associations response failure.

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

- `errors` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.4XX.result_info`; object, optional)
  - `count` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`m-tls-certificate-management-list-m-tls-certificate-associations.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/mtls-certificates/associations/methods/list/index.md
