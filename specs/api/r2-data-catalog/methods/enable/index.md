---
title: "Enable R2 bucket as a catalog"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Enable R2 bucket as a catalog

> **Deprecated.**

Path: API Reference › R2 Data Catalog

`POST /accounts/{account_id}/r2-catalog/{bucket_name}/enable`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2-catalog/{bucket_name}/enable`

Enable an R2 bucket as an Apache Iceberg catalog. This operation creates
the necessary catalog infrastructure and activates the bucket for storing
Iceberg metadata and data files.

Accepted token permissions (at least one required): `Workers R2 Data Catalog Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`enable-catalog.path.account_id`; string, required) — Identifies the account.
  - pattern: `^[a-fA-F0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
- `bucket_name` (`enable-catalog.path.bucket_name`; string, required) — Specifies the R2 bucket name to enable as catalog.
  - maxLength: `63` · minLength: `3` · pattern: `^[a-z0-9]([a-z0-9\-]*[a-z0-9])?$` · example: `"my-data-bucket"`

## Request body

- `credential` (`enable-catalog.credential`; object, optional) — Contains request to store catalog credentials.
  - `token` (`enable-catalog.credential.token`; string, required) — Provides the Cloudflare API token for accessing R2.
    - example: `"your-cloudflare-api-token-here"`
- `jurisdiction` (`enable-catalog.jurisdiction`; string, optional) — Specifies the data-locality jurisdiction of the catalog. The first enable sets it, and it cannot change. Must match the jurisdiction of the R2 bucket.
  - one of `"default"`, `"fedramp"` · example: `"default"`

## Example request

```json
{
  "credential": {
    "token": "your-cloudflare-api-token-here"
  }
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2-catalog/$BUCKET_NAME/enable \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"credential":{"token":"your-cloudflare-api-token-here"}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.r2DataCatalog.enable('my-data-bucket', {
  account_id: '0123456789abcdef0123456789abcdef',
  credential: { token: 'your-cloudflare-api-token-here' },
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.r2_data_catalog.enable(
    bucket_name="my-data-bucket",
    account_id="0123456789abcdef0123456789abcdef",
    credential={
        "token": "your-cloudflare-api-token-here"
    },
)
print(response.id)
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
  response, err := client.R2DataCatalog.Enable(
    context.TODO(),
    "my-data-bucket",
    r2_data_catalog.R2DataCatalogEnableParams{
      AccountID: cloudflare.F("0123456789abcdef0123456789abcdef"),
      Credential: cloudflare.F(r2_data_catalog.R2DataCatalogEnableParamsCredential{
        Token: cloudflare.F("your-cloudflare-api-token-here"),
      }),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

### Terraform

```terraform
resource "cloudflare_r2_data_catalog" "example_r2_data_catalog" {
  account_id = "0123456789abcdef0123456789abcdef"
  bucket_name = "my-data-bucket"
  credential = {
    token = "your-cloudflare-api-token-here"
  }
}

# Import an existing cloudflare_r2_data_catalog:
# terraform import cloudflare_r2_data_catalog.example '<account_id>/<bucket_name>'
```

## Responses

### 200

Catalog enabled successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "catalog_uri": "https://catalog.cloudflarestorage.com/account123/my-bucket",
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "account123_my-bucket"
  },
  "success": true
}
```

- `errors` (`enable-catalog.response.200.errors`; array of object, required) — Contains errors if the API call was unsuccessful.
  - `code` (`enable-catalog.response.200.errors.code`; integer, required) — Specifies the error code.
  - `message` (`enable-catalog.response.200.errors.message`; string, required) — Describes the error.
- `messages` (`enable-catalog.response.200.messages`; array of object, required) — Contains informational messages.
  - `code` (`enable-catalog.response.200.messages.code`; integer, required) — Specifies the message code.
  - `message` (`enable-catalog.response.200.messages.message`; string, required) — Contains the message text.
- `success` (`enable-catalog.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`
- `result` (`enable-catalog.response.200.result`; object, optional) — Contains response from activating an R2 bucket as a catalog.
  - `id` (`enable-catalog.response.200.result.id`; string, required) — Use this to uniquely identify the activated catalog.
    - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
  - `name` (`enable-catalog.response.200.result.name`; string, required) — Specifies the name of the activated catalog.
    - example: `"account123_my-bucket"`
  - `catalog_uri` (`enable-catalog.response.200.result.catalog_uri`; string, optional) — Specifies the Iceberg REST catalog URI that clients use to connect to the catalog.
    - format: `uri` · example: `"https://catalog.cloudflarestorage.com/account123/my-bucket"`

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

- `errors` (`enable-catalog.response.400.errors`; array of object, optional)
  - `code` (`enable-catalog.response.400.errors.code`; integer, optional)
  - `message` (`enable-catalog.response.400.errors.message`; string, optional)
- `messages` (`enable-catalog.response.400.messages`; array of object, optional)
- `success` (`enable-catalog.response.400.success`; boolean, optional)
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

- `errors` (`enable-catalog.response.401.errors`; array of object, optional)
  - `code` (`enable-catalog.response.401.errors.code`; integer, optional)
  - `message` (`enable-catalog.response.401.errors.message`; string, optional)
- `messages` (`enable-catalog.response.401.messages`; array of object, optional)
- `success` (`enable-catalog.response.401.success`; boolean, optional)
  - one of `false`

### 403

Forbidden, for example because the account is not enabled for the requested jurisdiction.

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

- `errors` (`enable-catalog.response.403.errors`; array of object, optional)
  - `code` (`enable-catalog.response.403.errors.code`; integer, optional)
  - `message` (`enable-catalog.response.403.errors.message`; string, optional)
- `messages` (`enable-catalog.response.403.messages`; array of object, optional)
- `success` (`enable-catalog.response.403.success`; boolean, optional)
  - one of `false`

### 404

R2 bucket not found.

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

- `errors` (`enable-catalog.response.404.errors`; array of object, optional)
  - `code` (`enable-catalog.response.404.errors.code`; integer, optional)
  - `message` (`enable-catalog.response.404.errors.message`; string, optional)
- `messages` (`enable-catalog.response.404.messages`; array of object, optional)
- `success` (`enable-catalog.response.404.success`; boolean, optional)
  - one of `false`

### 409

Conflict, for example because a catalog for this bucket already exists in a different jurisdiction.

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

- `errors` (`enable-catalog.response.409.errors`; array of object, optional)
  - `code` (`enable-catalog.response.409.errors.code`; integer, optional)
  - `message` (`enable-catalog.response.409.errors.message`; string, optional)
- `messages` (`enable-catalog.response.409.messages`; array of object, optional)
- `success` (`enable-catalog.response.409.success`; boolean, optional)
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

- `errors` (`enable-catalog.response.500.errors`; array of object, optional)
  - `code` (`enable-catalog.response.500.errors.code`; integer, optional)
  - `message` (`enable-catalog.response.500.errors.message`; string, optional)
- `messages` (`enable-catalog.response.500.messages`; array of object, optional)
- `success` (`enable-catalog.response.500.success`; boolean, optional)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2-data-catalog/methods/enable/index.md
