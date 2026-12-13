---
title: "List service tokens"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List service tokens

Path: API Reference › Zero Trust › Access › Service Tokens

`GET /{account_or_zone}/{account_or_zone_id}/access/service_tokens`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/service_tokens`

Lists all service tokens.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-service-tokens-list-service-tokens.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`access-service-tokens-list-service-tokens.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `name` (`access-service-tokens-list-service-tokens.query.name`; string, optional) — The name of the service token.
- `search` (`access-service-tokens-list-service-tokens.query.search`; string, optional) — Search for service tokens by other listed query parameters.
- `page` (`access-service-tokens-list-service-tokens.query.page`; integer, optional) — Page number of results.
  - default: `1`
- `per_page` (`access-service-tokens-list-service-tokens.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `1000` · minimum: `1` · default: `1000`

## Code samples

### cf CLI

```cf
cf zero-trust access service-tokens list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/service_tokens \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const serviceToken of client.zeroTrust.access.serviceTokens.list({
  account_id: 'account_id',
})) {
  console.log(serviceToken.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.service_tokens.list(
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
  page, err := client.ZeroTrust.Access.ServiceTokens.List(context.TODO(), zero_trust.AccessServiceTokenListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_access_service_token" "example_zero_trust_access_service_token" {
  service_token_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  account_id = "account_id"
  zone_id = "zone_id"
}

data "cloudflare_zero_trust_access_service_tokens" "example_zero_trust_access_service_tokens" {
  account_id = "account_id"
  zone_id = "zone_id"
  name = "name"
  search = "search"
}
```

## Responses

### 200

List service tokens response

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
      "client_id": "88bf3b6d86161464f6509f7219099e57.access.example.com",
      "created_at": "2014-01-01T05:20:00.12345Z",
      "duration": "60m",
      "enabled": true,
      "expires_at": "2014-01-01T05:20:00.12345Z",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "last_seen_at": "2014-01-01T05:20:00.12345Z",
      "leak_report_url": "https://github.com/example/repo/blob/main/config.yaml",
      "leak_reported_at": "2014-01-01T05:20:00.12345Z",
      "leak_reporter": "github",
      "name": "CI/CD token",
      "tags": {
        "environment": "production"
      },
      "updated_at": "2014-01-01T05:20:00.12345Z"
    }
  ]
}
```

- `errors` (`access-service-tokens-list-service-tokens.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-service-tokens-list-service-tokens.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-service-tokens-list-service-tokens.response.200.errors.message`; string, required)
  - `documentation_url` (`access-service-tokens-list-service-tokens.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-service-tokens-list-service-tokens.response.200.errors.source`; object, optional)
    - `pointer` (`access-service-tokens-list-service-tokens.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-service-tokens-list-service-tokens.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-service-tokens-list-service-tokens.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-service-tokens-list-service-tokens.response.200.messages.message`; string, required)
  - `documentation_url` (`access-service-tokens-list-service-tokens.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-service-tokens-list-service-tokens.response.200.messages.source`; object, optional)
    - `pointer` (`access-service-tokens-list-service-tokens.response.200.messages.source.pointer`; string, optional)
- `success` (`access-service-tokens-list-service-tokens.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`access-service-tokens-list-service-tokens.response.200.result_info`; object, optional)
  - `count` (`access-service-tokens-list-service-tokens.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`access-service-tokens-list-service-tokens.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`access-service-tokens-list-service-tokens.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`access-service-tokens-list-service-tokens.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`access-service-tokens-list-service-tokens.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`access-service-tokens-list-service-tokens.response.200.result`; array of object, optional)
  - `client_id` (`access-service-tokens-list-service-tokens.response.200.result.client_id`; string, optional) — The Client ID for the service token. Access will check for this value in the `CF-Access-Client-ID` request header.
    - example: `"88bf3b6d86161464f6509f7219099e57.access.example.com"`
  - `created_at` (`access-service-tokens-list-service-tokens.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `duration` (`access-service-tokens-list-service-tokens.response.200.result.duration`; string, optional) — The duration for how long the service token will be valid. Must be in the format `300ms` or `2h45m`, or the special value `forever` for non-expiring tokens. Valid time units are: ns, us (or µs), ms, s, m, h. The default is 1 year in hours (8760h).
    - default: `"8760h"` · example: `"60m"`
  - `enabled` (`access-service-tokens-list-service-tokens.response.200.result.enabled`; boolean, optional) — Whether the service token is enabled. A disabled service token cannot be used to authenticate; both its current and previous `client_secret` stop being accepted, but the token itself is preserved and can be re-enabled. A service token reported as leaked is disabled automatically and cannot be re-enabled until its secret is rotated; attempting to do so returns a 409. Defaults to enabled when omitted on create.
  - `expires_at` (`access-service-tokens-list-service-tokens.response.200.result.expires_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`access-service-tokens-list-service-tokens.response.200.result.id`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `last_seen_at` (`access-service-tokens-list-service-tokens.response.200.result.last_seen_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `leak_report_url` (`access-service-tokens-list-service-tokens.response.200.result.leak_report_url`; string, optional) — Where the leaked `client_secret` was found, if provided by the reporter. Omitted if the token has not been reported as leaked.
    - format: `uri` · example: `"https://github.com/example/repo/blob/main/config.yaml"`
  - `leak_reported_at` (`access-service-tokens-list-service-tokens.response.200.result.leak_reported_at`; string, optional) — When a secret scanning partner reported this service token's `client_secret` as leaked. A leaked service token is disabled and must be rotated before it can be re-enabled. Cleared once the secret is rotated. Omitted if the token has not been reported as leaked.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `leak_reporter` (`access-service-tokens-list-service-tokens.response.200.result.leak_reporter`; string, optional) — The secret scanning partner that reported the leak. Omitted if the token has not been reported as leaked.
    - example: `"github"`
  - `name` (`access-service-tokens-list-service-tokens.response.200.result.name`; string, optional) — The name of the service token.
    - example: `"CI/CD token"`
  - `tags` (`access-service-tokens-list-service-tokens.response.200.result.tags`; map of string, optional, nullable) — Tags associated with the service token, as key-value pairs. On update, replaces all existing tags.
    - example: `{"environment":"production"}`
  - `updated_at` (`access-service-tokens-list-service-tokens.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

List service tokens response failure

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

- `errors` (`access-service-tokens-list-service-tokens.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-service-tokens-list-service-tokens.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-service-tokens-list-service-tokens.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-service-tokens-list-service-tokens.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/service-tokens/methods/list/index.md
