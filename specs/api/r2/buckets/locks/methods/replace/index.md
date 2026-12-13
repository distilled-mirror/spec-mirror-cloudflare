---
title: "Set Bucket Lock Rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set Bucket Lock Rules

Path: API Reference › R2 › Buckets › Locks

`PUT /accounts/{account_id}/r2/buckets/{bucket_name}/lock`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/lock`

Replaces the lock rules for an R2 bucket. Enabled rules prevent matching objects from being overwritten or deleted for a duration, until a date, or indefinitely. Rules apply to existing and newly uploaded objects.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `bucket_name` (`r2-put-bucket-lock-configuration.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `account_id` (`r2-put-bucket-lock-configuration.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-put-bucket-lock-configuration.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Request body

_Required._

- `rules` (`r2-put-bucket-lock-configuration.rules`; array of object, optional)
  - `condition` (`r2-put-bucket-lock-configuration.rules.condition`; one of, required)
    - one of the following:
      - `r2_lock-rule-age-condition`
        - `maxAgeSeconds` (`r2_lock-rule-age-condition.maxAgeSeconds`; integer, required)
          - example: `100`
        - `type` (`r2_lock-rule-age-condition.type`; string, required)
          - one of `"Age"`
      - `r2_lock-rule-date-condition`
        - `date` (`r2_lock-rule-date-condition.date`; string, required)
          - format: `date-time`
        - `type` (`r2_lock-rule-date-condition.type`; string, required)
          - one of `"Date"`
      - `r2_lock-rule-indefinite-condition`
        - `type` (`r2_lock-rule-indefinite-condition.type`; string, required)
          - one of `"Indefinite"`
  - `enabled` (`r2-put-bucket-lock-configuration.rules.enabled`; boolean, required) — Whether or not this rule is in effect.
  - `id` (`r2-put-bucket-lock-configuration.rules.id`; string, required) — Unique identifier for this rule.
    - example: `"Lock all objects for 24 hours"`
  - `prefix` (`r2-put-bucket-lock-configuration.rules.prefix`; string, optional) — Rule will only apply to objects/uploads in the bucket that start with the given prefix, an empty prefix can be provided to scope rule to all objects/uploads.

## Example request

```json
{
  "rules": [
    {
      "condition": {
        "maxAgeSeconds": 100,
        "type": "Age"
      },
      "enabled": true,
      "id": "Lock all objects for 24 hours",
      "prefix": "string"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf r2 buckets locks replace <bucket-name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/lock \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const lock = await client.r2.buckets.locks.update('example-bucket', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(lock);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
lock = client.r2.buckets.locks.update(
    bucket_name="example-bucket",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(lock)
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
  lock, err := client.R2.Buckets.Locks.Update(
    context.TODO(),
    "example-bucket",
    r2.BucketLockUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", lock)
}

```

### Terraform

```terraform
resource "cloudflare_r2_bucket_lock" "example_r2_bucket_lock" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  bucket_name = "example-bucket"
  rules = [{
    id = "Lock all objects for 24 hours"
    condition = {
      max_age_seconds = 100
      type = "Age"
    }
    enabled = true
    prefix = "prefix"
  }]
}
```

## Responses

### 200

Success Response.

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
  "result": {},
  "success": true
}
```

- `errors` (`r2-put-bucket-lock-configuration.response.200.errors`; array of object, required)
  - `code` (`r2-put-bucket-lock-configuration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-put-bucket-lock-configuration.response.200.errors.message`; string, required)
- `messages` (`r2-put-bucket-lock-configuration.response.200.messages`; array of string, required)
- `result` (`r2-put-bucket-lock-configuration.response.200.result`; object, required)
- `success` (`r2-put-bucket-lock-configuration.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Error Response.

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

- `errors` (`r2-put-bucket-lock-configuration.response.4XX.errors`; array of object, required)
  - `code` (`r2-put-bucket-lock-configuration.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-put-bucket-lock-configuration.response.4XX.errors.message`; string, required)
- `messages` (`r2-put-bucket-lock-configuration.response.4XX.messages`; array of string, required)
- `result` (`r2-put-bucket-lock-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-put-bucket-lock-configuration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/locks/methods/replace/index.md
