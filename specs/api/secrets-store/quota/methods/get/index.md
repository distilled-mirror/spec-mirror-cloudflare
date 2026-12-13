---
title: "View secret usage"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# View secret usage

Path: API Reference › Secrets Store › Quota

`GET /accounts/{account_id}/secrets_store/quota`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/secrets_store/quota`

Lists the number of secrets used in the account.

Accepted token permissions (at least one required): `Secrets Store Write`, `Secrets Store Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`secrets-store-quota.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · example: `"985e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf secrets-store quota get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secrets_store/quota \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const quota = await client.secretsStore.quota.get({
  account_id: '985e105f4ecef8ad9ca31a8372d0c353',
});

console.log(quota.secrets);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
quota = client.secrets_store.quota.get(
    account_id="985e105f4ecef8ad9ca31a8372d0c353",
)
print(quota.secrets)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/secrets_store"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  quota, err := client.SecretsStore.Quota.Get(context.TODO(), secrets_store.QuotaGetParams{
    AccountID: cloudflare.F("985e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", quota.Secrets)
}

```

## Responses

### 200

Usage and quota.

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
  "result": {
    "secrets": {
      "quota": 10,
      "usage": 10
    }
  }
}
```

- `errors` (`secrets-store-quota.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secrets-store-quota.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secrets-store-quota.response.200.errors.message`; string, required)
  - `documentation_url` (`secrets-store-quota.response.200.errors.documentation_url`; string, optional)
  - `source` (`secrets-store-quota.response.200.errors.source`; object, optional)
    - `pointer` (`secrets-store-quota.response.200.errors.source.pointer`; string, optional)
- `messages` (`secrets-store-quota.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secrets-store-quota.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secrets-store-quota.response.200.messages.message`; string, required)
  - `documentation_url` (`secrets-store-quota.response.200.messages.documentation_url`; string, optional)
  - `source` (`secrets-store-quota.response.200.messages.source`; object, optional)
    - `pointer` (`secrets-store-quota.response.200.messages.source.pointer`; string, optional)
- `success` (`secrets-store-quota.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`secrets-store-quota.response.200.result_info`; object, optional)
  - `count` (`secrets-store-quota.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`secrets-store-quota.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`secrets-store-quota.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`secrets-store-quota.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`secrets-store-quota.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`secrets-store-quota.response.200.result`; object, optional)
  - `secrets` (`secrets-store-quota.response.200.result.secrets`; object, required)
    - `quota` (`secrets-store-quota.response.200.result.secrets.quota`; number, required) — The number of secrets the account is entitled to use.
      - example: `10`
    - `usage` (`secrets-store-quota.response.200.result.secrets.usage`; number, required) — The number of secrets the account is currently using.
      - example: `10`

### 4XX

View quota response failure.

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

- `errors` (`secrets-store-quota.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secrets-store-quota.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`secrets-store-quota.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`secrets-store-quota.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/secrets-store/quota/methods/get/index.md
