---
title: "Fetch limits associated with DLP for account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch limits associated with DLP for account

Path: API Reference › Zero Trust › DLP › Limits

`GET /accounts/{account_id}/dlp/limits`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/limits`

Retrieves current DLP usage limits and quotas for the account, including
maximum allowed counts and current usage for custom entries, dataset cells,
and document fingerprints.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-limits-get.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf zero-trust dlp limits list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/limits \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const limits = await client.zeroTrust.dlp.limits.list({ account_id: 'account_id' });

console.log(limits.max_custom_regex_entries);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
limits = client.zero_trust.dlp.limits.list(
    account_id="account_id",
)
print(limits.max_custom_regex_entries)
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
  limits, err := client.ZeroTrust.DLP.Limits.List(context.TODO(), zero_trust.DLPLimitListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", limits.MaxCustomRegexEntries)
}

```

## Responses

### 200

Limits retrieved successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "max_custom_regex_entries": 0,
    "max_dataset_cells": 0,
    "max_document_fingerprints": 0,
    "used_custom_regex_entries": 0,
    "used_dataset_cells": 0,
    "used_document_fingerprints": 0
  }
}
```

- `errors` (`dlp-limits-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-limits-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-limits-get.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-limits-get.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-limits-get.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-limits-get.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-limits-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-limits-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-limits-get.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-limits-get.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-limits-get.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-limits-get.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-limits-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-limits-get.response.200.result`; object, optional)
  - `max_custom_regex_entries` (`dlp-limits-get.response.200.result.max_custom_regex_entries`; integer, required) — Maximum number of custom regex entries allowed for the account.
    - format: `int64` · minimum: `0`
  - `max_dataset_cells` (`dlp-limits-get.response.200.result.max_dataset_cells`; integer, required) — Maximum number of dataset cells allowed for the account, across all EDM and CWL datasets.
    - format: `int64` · minimum: `0`
  - `max_document_fingerprints` (`dlp-limits-get.response.200.result.max_document_fingerprints`; integer, required) — Maximum number of document fingerprints allowed for the account.
    - format: `int64` · minimum: `0`
  - `used_custom_regex_entries` (`dlp-limits-get.response.200.result.used_custom_regex_entries`; integer, required) — Number of custom regex entries currently configured for the account.
    - format: `int64` · minimum: `0`
  - `used_dataset_cells` (`dlp-limits-get.response.200.result.used_dataset_cells`; integer, required) — Number of dataset cells currently configured for the account, across all EDM and CWL datasets. Document fingerprints do not count towards this limit.
    - format: `int64` · minimum: `0`
  - `used_document_fingerprints` (`dlp-limits-get.response.200.result.used_document_fingerprints`; integer, required) — Number of document fingerprints currently configured for the account.
    - format: `int64` · minimum: `0`

### 4XX

Limits get failed.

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

- `errors` (`dlp-limits-get.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-limits-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-limits-get.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-limits-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/limits/methods/list/index.md
