---
title: "Create Temporary Access Credentials"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Temporary Access Credentials

Path: API Reference › R2 › Temporary Credentials

`POST /accounts/{account_id}/r2/temp-access-credentials`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/temp-access-credentials`

Creates temporary access credentials on a bucket that can be optionally scoped to prefixes or objects. The credentials grant either a permission level or an explicit list of S3 actions. Set `cf-r2-jurisdiction` to the bucket's jurisdiction; without the header the default jurisdiction is used. Credentials created for a non-default jurisdiction only work on that jurisdiction's S3 endpoint.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-create-temp-access-credentials.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-create-temp-access-credentials.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Request body

_Required._

- `bucket` (`r2-create-temp-access-credentials.bucket`; string, required) — Name of the R2 bucket.
- `parentAccessKeyId` (`r2-create-temp-access-credentials.parentAccessKeyId`; string, required) — Access key ID of the parent R2 API token. The temporary credentials cannot exceed this token's permissions.
- `ttlSeconds` (`r2-create-temp-access-credentials.ttlSeconds`; number, required) — Lifetime of the temporary credentials in seconds, up to 604800 seconds (7 days).
  - maximum: `604800` · minimum: `0` · default: `900`
- `actions` (`r2-create-temp-access-credentials.actions`; array of string, optional) — S3 actions allowed on the credentials; requests for any other action are denied. For example, `["GetObject", "HeadObject"]` allows reading objects without listing them. Exactly one of `permission` or `actions` must be provided. The parent token must have Object Read & Write permission if any action writes, and Object Read otherwise.
  - one of `"HeadBucket"`, `"HeadObject"`, `"GetObject"`, `"GetBucketLocation"`, `"ListObjectsV1"`, `"ListObjectsV2"`, `"ListMultipartUploads"`, `"ListParts"`, `"PutObject"`, `"DeleteObject"`, `"DeleteObjects"`, `"DeleteObjectsByPrefix"`, `"CopyObject"`, `"CreateMultipartUpload"`, `"UploadPart"`, `"UploadPartCopy"`, `"AbortMultipartUpload"`, `"CompleteMultipartUpload"`
- `objects` (`r2-create-temp-access-credentials.objects`; array of string, optional) — Optional object paths to scope the credentials to.
- `permission` (`r2-create-temp-access-credentials.permission`; string, optional) — Permissions allowed on the credentials. Exactly one of `permission` or `actions` must be provided.
  - one of `"admin-read-write"`, `"admin-read-only"`, `"object-read-write"`, `"object-read-only"`
- `prefixes` (`r2-create-temp-access-credentials.prefixes`; array of string, optional) — Optional prefix paths to scope the credentials to.

## Example requests

### Read and write objects under a prefix

```json
{
  "bucket": "example-bucket",
  "parentAccessKeyId": "example-access-key-id",
  "permission": "object-read-write",
  "prefixes": [
    "example-prefix/"
  ],
  "ttlSeconds": 3600
}
```

### Read objects without listing them

```json
{
  "actions": [
    "GetObject",
    "HeadObject"
  ],
  "bucket": "example-bucket",
  "parentAccessKeyId": "example-access-key-id",
  "ttlSeconds": 3600
}
```

## Code samples

### cf CLI

```cf
cf r2 temporary-credentials create \
    --bucket <bucket> \
    --parent-access-key-id <parent-access-key-id> \
    --ttl-seconds <ttl-seconds>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/temp-access-credentials \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"bucket":"example-bucket","parentAccessKeyId":"example-access-key-id","permission":"object-read-write","prefixes":["example-prefix/"],"ttlSeconds":3600}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const temporaryCredential = await client.r2.temporaryCredentials.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  bucket: 'example-bucket',
  parentAccessKeyId: 'example-access-key-id',
  ttlSeconds: 3600,
  permission: 'object-read-write',
  prefixes: ['example-prefix/'],
});

console.log(temporaryCredential.accessKeyId);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
temporary_credential = client.r2.temporary_credentials.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    bucket="example-bucket",
    parent_access_key_id="example-access-key-id",
    ttl_seconds=3600,
    permission="object-read-write",
    prefixes=["example-prefix/"],
)
print(temporary_credential.access_key_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/r2"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  temporaryCredential, err := client.R2.TemporaryCredentials.New(context.TODO(), r2.TemporaryCredentialNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    TemporaryCredential: r2.TemporaryCredentialParam{
      Bucket: cloudflare.F("example-bucket"),
      ParentAccessKeyID: cloudflare.F("example-access-key-id"),
      TTLSeconds: cloudflare.F(3600.000000),
    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", temporaryCredential.AccessKeyID)
}

```

## Responses

### 200

Create temporary access credentials response.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {
    "accessKeyId": "example-access-key-id",
    "secretAccessKey": "example-secret-key",
    "sessionToken": "example-session-token"
  },
  "success": true
}
```

- `errors` (`r2-create-temp-access-credentials.response.200.errors`; array of object, required)
  - `code` (`r2-create-temp-access-credentials.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-create-temp-access-credentials.response.200.errors.message`; string, required)
- `messages` (`r2-create-temp-access-credentials.response.200.messages`; array of string, required)
- `result` (`r2-create-temp-access-credentials.response.200.result`; object, required)
  - example: `{"accessKeyId":"example-access-key-id","secretAccessKey":"example-secret-key","sessionToken":"example-session-token"}`
  - `accessKeyId` (`r2-create-temp-access-credentials.response.200.result.accessKeyId`; string, optional) — ID for new access key.
  - `secretAccessKey` (`r2-create-temp-access-credentials.response.200.result.secretAccessKey`; string, optional) — Secret access key.
  - `sessionToken` (`r2-create-temp-access-credentials.response.200.result.sessionToken`; string, optional) — Security token.
- `success` (`r2-create-temp-access-credentials.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Create temporary access credentials response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`r2-create-temp-access-credentials.response.4XX.errors`; array of object, required)
  - `code` (`r2-create-temp-access-credentials.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-create-temp-access-credentials.response.4XX.errors.message`; string, required)
- `messages` (`r2-create-temp-access-credentials.response.4XX.messages`; array of string, required)
- `result` (`r2-create-temp-access-credentials.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-create-temp-access-credentials.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/temporary-credentials/methods/create/index.md
