---
title: "Create multiple prefixes."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create multiple prefixes.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › Prefixes › Bulk

`POST /accounts/{account_id}/magic/advanced_tcp_protection/configs/prefixes/bulk`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/prefixes/bulk`

Create multiple prefixes for an account.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`bulkCreatePrefixes.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

The list of new prefixes to create.

- `comment` (`bulkCreatePrefixes.comment`; string, required) — A comment describing the prefix.
- `excluded` (`bulkCreatePrefixes.excluded`; boolean, required) — Whether to exclude the prefix from protection.
- `prefix` (`bulkCreatePrefixes.prefix`; string, required) — The prefix to add in CIDR format.
  - example: `"192.0.2.0/24"`

## Example request

```json
[
  {
    "comment": "string",
    "excluded": true,
    "prefix": "192.0.2.0/24"
  }
]
```

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs prefixes bulk create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/prefixes/bulk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"comment":"<comment>","excluded":true,"prefix":"192.0.2.0/24"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const prefixBulkCreateResponse of client.DDoSProtection.advancedTCPProtection.prefixes.bulkCreate(
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    body: [
      {
        comment: 'comment',
        excluded: true,
        prefix: '192.0.2.0/24',
      },
    ],
  },
)) {
  console.log(prefixBulkCreateResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.ddos_protection.advanced_tcp_protection.prefixes.bulk_create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    body=[{
        "comment": "comment",
        "excluded": True,
        "prefix": "192.0.2.0/24",
    }],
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
  "github.com/cloudflare/cloudflare-go/ddos_protection"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.DDoSProtection.AdvancedTCPProtection.Prefixes.BulkNew(context.TODO(), ddos_protection.AdvancedTCPProtectionPrefixBulkNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Body: []ddos_protection.AdvancedTCPProtectionPrefixBulkNewParamsBody{ddos_protection.AdvancedTCPProtectionPrefixBulkNewParamsBody{
      Comment: cloudflare.F("comment"),
      Excluded: cloudflare.F(true),
      Prefix: cloudflare.F("192.0.2.0/24"),
    }},
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Create multiple prefixes response.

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
      "comment": "string",
      "created_on": "2019-08-24T14:15:22Z",
      "excluded": true,
      "id": "string",
      "modified_on": "2019-08-24T14:15:22Z",
      "prefix": "192.0.2.0/24"
    }
  ]
}
```

- `errors` (`bulkCreatePrefixes.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`bulkCreatePrefixes.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`bulkCreatePrefixes.response.200.errors.message`; string, required)
  - `documentation_url` (`bulkCreatePrefixes.response.200.errors.documentation_url`; string, optional)
  - `source` (`bulkCreatePrefixes.response.200.errors.source`; object, optional)
    - `pointer` (`bulkCreatePrefixes.response.200.errors.source.pointer`; string, optional)
- `messages` (`bulkCreatePrefixes.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`bulkCreatePrefixes.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`bulkCreatePrefixes.response.200.messages.message`; string, required)
  - `documentation_url` (`bulkCreatePrefixes.response.200.messages.documentation_url`; string, optional)
  - `source` (`bulkCreatePrefixes.response.200.messages.source`; object, optional)
    - `pointer` (`bulkCreatePrefixes.response.200.messages.source.pointer`; string, optional)
- `success` (`bulkCreatePrefixes.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`bulkCreatePrefixes.response.200.result_info`; object, optional)
  - `count` (`bulkCreatePrefixes.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`bulkCreatePrefixes.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`bulkCreatePrefixes.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`bulkCreatePrefixes.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`bulkCreatePrefixes.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`bulkCreatePrefixes.response.200.result`; array of object, optional)
  - `comment` (`bulkCreatePrefixes.response.200.result.comment`; string, required) — A comment describing the prefix.
  - `created_on` (`bulkCreatePrefixes.response.200.result.created_on`; string, required) — The creation timestamp of the prefix.
    - format: `date-time`
  - `excluded` (`bulkCreatePrefixes.response.200.result.excluded`; boolean, required) — Whether to exclude the prefix from protection.
  - `id` (`bulkCreatePrefixes.response.200.result.id`; string, required) — The unique ID of the prefix.
  - `modified_on` (`bulkCreatePrefixes.response.200.result.modified_on`; string, required) — The last modification timestamp of the prefix.
    - format: `date-time`
  - `prefix` (`bulkCreatePrefixes.response.200.result.prefix`; string, required) — The prefix in CIDR format.
    - example: `"192.0.2.0/24"`

### 4XX

Create multiple prefixes failure.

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

- `errors` (`bulkCreatePrefixes.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`bulkCreatePrefixes.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`bulkCreatePrefixes.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`bulkCreatePrefixes.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/prefixes/bulk/methods/create/index.md
