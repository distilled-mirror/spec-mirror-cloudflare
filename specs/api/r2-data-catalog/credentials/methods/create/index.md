---
title: "Store catalog credentials"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Store catalog credentials

> **Deprecated.**

Path: API Reference › R2 Data Catalog › Credentials

`POST /accounts/{account_id}/r2-catalog/{bucket_name}/credential`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2-catalog/{bucket_name}/credential`

Store authentication credentials for a catalog. These credentials are used
to authenticate with R2 storage when performing catalog operations.

Accepted token permissions (at least one required): `Workers R2 Data Catalog Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`store-credentials.path.account_id`; string, required) — Identifies the account.
  - pattern: `^[a-fA-F0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
- `bucket_name` (`store-credentials.path.bucket_name`; string, required) — Specifies the R2 bucket name.
  - maxLength: `63` · minLength: `3` · pattern: `^[a-z0-9]([a-z0-9\-]*[a-z0-9])?$` · example: `"my-data-bucket"`

## Request body

_Required._

- `token` (`store-credentials.token`; string, required) — Provides the Cloudflare API token for accessing R2.
  - example: `"your-cloudflare-api-token-here"`

## Example request

```json
{
  "token": "your-cloudflare-api-token-here"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2-catalog/$BUCKET_NAME/credential \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"token":"your-cloudflare-api-token-here"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const credential = await client.r2DataCatalog.credentials.create('my-data-bucket', {
  account_id: '0123456789abcdef0123456789abcdef',
  token: 'your-cloudflare-api-token-here',
});

console.log(credential);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
credential = client.r2_data_catalog.credentials.create(
    bucket_name="my-data-bucket",
    account_id="0123456789abcdef0123456789abcdef",
    token="your-cloudflare-api-token-here",
)
print(credential)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/r2_data_catalog"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  credential, err := client.R2DataCatalog.Credentials.New(
    context.TODO(),
    "my-data-bucket",
    r2_data_catalog.CredentialNewParams{
      AccountID: cloudflare.F("0123456789abcdef0123456789abcdef"),
      Token: cloudflare.F("your-cloudflare-api-token-here"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", credential)
}

```

## Responses

### 200

Credentials stored successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": null,
  "success": true
}
```

- `errors` (`store-credentials.response.200.errors`; array of object, required) — Contains errors if the API call was unsuccessful.
  - `code` (`store-credentials.response.200.errors.code`; integer, required) — Specifies the error code.
  - `message` (`store-credentials.response.200.errors.message`; string, required) — Describes the error.
- `messages` (`store-credentials.response.200.messages`; array of object, required) — Contains informational messages.
  - `code` (`store-credentials.response.200.messages.code`; integer, required) — Specifies the message code.
  - `message` (`store-credentials.response.200.messages.message`; string, required) — Contains the message text.
- `success` (`store-credentials.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`
- `result` (`store-credentials.response.200.result`; object, optional, nullable)

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`store-credentials.response.400.errors`; array of object, optional)
  - `code` (`store-credentials.response.400.errors.code`; integer, optional)
  - `message` (`store-credentials.response.400.errors.message`; string, optional)
- `messages` (`store-credentials.response.400.messages`; array of object, optional)
- `success` (`store-credentials.response.400.success`; boolean, optional)
  - one of `false`

### 401

Authentication failed.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`store-credentials.response.401.errors`; array of object, optional)
  - `code` (`store-credentials.response.401.errors.code`; integer, optional)
  - `message` (`store-credentials.response.401.errors.message`; string, optional)
- `messages` (`store-credentials.response.401.messages`; array of object, optional)
- `success` (`store-credentials.response.401.success`; boolean, optional)
  - one of `false`

### 403

Forbidden.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`store-credentials.response.403.errors`; array of object, optional)
  - `code` (`store-credentials.response.403.errors.code`; integer, optional)
  - `message` (`store-credentials.response.403.errors.message`; string, optional)
- `messages` (`store-credentials.response.403.messages`; array of object, optional)
- `success` (`store-credentials.response.403.success`; boolean, optional)
  - one of `false`

### 404

Catalog not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`store-credentials.response.404.errors`; array of object, optional)
  - `code` (`store-credentials.response.404.errors.code`; integer, optional)
  - `message` (`store-credentials.response.404.errors.message`; string, optional)
- `messages` (`store-credentials.response.404.messages`; array of object, optional)
- `success` (`store-credentials.response.404.success`; boolean, optional)
  - one of `false`

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`store-credentials.response.500.errors`; array of object, optional)
  - `code` (`store-credentials.response.500.errors.code`; integer, optional)
  - `message` (`store-credentials.response.500.errors.message`; string, optional)
- `messages` (`store-credentials.response.500.messages`; array of object, optional)
- `success` (`store-credentials.response.500.success`; boolean, optional)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2-data-catalog/credentials/methods/create/index.md
