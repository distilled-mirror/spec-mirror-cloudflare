---
title: "Retrieves a file from Binary Storage"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieves a file from Binary Storage

Path: API Reference › Cloudforce One › Binary Storage

`GET /accounts/{account_id}/cloudforce-one/binary/{hash}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/binary/{hash}`

Retrieves a binary file from the Cloudforce One binary storage for analysis.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_BinDBGetBinary.path.account_id`; string, required) — Account ID.
- `hash` (`get_BinDBGetBinary.path.hash`; string, required) — hash of the binary

## Code samples

### cf CLI

```cf
cf cloudforce-one binary-storage get <hash>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/binary/$HASH \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.cloudforceOne.binaryStorage.get('hash', { account_id: 'account_id' });
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.cloudforce_one.binary_storage.get(
    hash="hash",
    account_id="account_id",
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.CloudforceOne.BinaryStorage.Get(
    context.TODO(),
    "hash",
    cloudforce_one.BinaryStorageGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
}

```

## Responses

### 200

Returns file information

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`get_BinDBGetBinary.response.400.errors`; array of object, required)
  - `message` (`get_BinDBGetBinary.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_BinDBGetBinary.response.400.result`; object, required)
- `success` (`get_BinDBGetBinary.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/binary-storage/methods/get/index.md
