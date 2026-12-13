---
title: "List short-lived certificate CAs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List short-lived certificate CAs

Path: API Reference › Zero Trust › Access › Applications › Short Lived Certificates

`GET /{account_or_zone}/{account_or_zone_id}/access/apps/ca`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/apps/ca`

Lists short-lived certificate CAs and their public keys.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.query.page`; integer, optional) — Page number of results.
  - default: `1`
- `per_page` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `1000` · minimum: `1` · default: `100`

## Code samples

### cf CLI

```cf
cf zero-trust access applications short-lived-certificates list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/apps/ca \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const ca of client.zeroTrust.access.applications.cas.list({
  account_id: 'account_id',
})) {
  console.log(ca.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.applications.cas.list(
    account_id="account_id",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Access.Applications.CAs.List(context.TODO(), zero_trust.AccessApplicationCAListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_access_short_lived_certificates" "example_zero_trust_access_short_lived_certificates" {
  account_id = "account_id"
  zone_id = "zone_id"
}
```

## Responses

### 200

List short-lived certificate CAs response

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
      "aud": "737646a56ab1df6ec9bddc7e5ca84eaf3b0768850f3ffb5d74f1534911fe3893",
      "id": "7eddae4619b50ab1361ba8ae9bd72269a432fea041529ed9",
      "public_key": "ecdsa-sha2-nistp256 xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx/xxxxxxxxxxxxxxxxxxxxx/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx= open-ssh-ca@cloudflareaccess.org"
    }
  ]
}
```

- `errors` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.errors.message`; string, required)
  - `documentation_url` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.errors.source`; object, optional)
    - `pointer` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.messages.message`; string, required)
  - `documentation_url` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.messages.source`; object, optional)
    - `pointer` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.messages.source.pointer`; string, optional)
- `success` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.result_info`; object, optional)
  - `count` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.result`; array of object, optional)
  - `aud` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.result.aud`; string, optional) — The Application Audience (AUD) tag. Identifies the application associated with the CA.
    - maxLength: `64` · example: `"737646a56ab1df6ec9bddc7e5ca84eaf3b0768850f3ffb5d74f1534911fe3893"`
  - `id` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.result.id`; string, optional) — The ID of the CA.
    - maxLength: `48` · example: `"7eddae4619b50ab1361ba8ae9bd72269a432fea041529ed9"`
  - `public_key` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.200.result.public_key`; string, optional) — The public key to add to your SSH server configuration.
    - example: `"ecdsa-sha2-nistp256 xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx/xxxxxxxxxxxxxxxxxxxxx/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx= open-ssh-ca@cloudflareaccess.org"`

### 4XX

List short-lived certificate CAs response failure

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

- `errors` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-short-lived-certificate-c-as-list-short-lived-certificate-c-as.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/applications/short-lived-certificates/methods/list/index.md
