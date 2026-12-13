---
title: "Get Object Lifecycle Rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Object Lifecycle Rules

Path: API Reference › R2 › Buckets › Lifecycle

`GET /accounts/{account_id}/r2/buckets/{bucket_name}/lifecycle`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/lifecycle`

Get object lifecycle rules for a bucket.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `bucket_name` (`r2-get-bucket-lifecycle-configuration.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `account_id` (`r2-get-bucket-lifecycle-configuration.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-get-bucket-lifecycle-configuration.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 buckets lifecycle get <bucket-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/lifecycle \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const lifecycle = await client.r2.buckets.lifecycle.get('example-bucket', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(lifecycle.rules);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
lifecycle = client.r2.buckets.lifecycle.get(
    bucket_name="example-bucket",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(lifecycle.rules)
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
  lifecycle, err := client.R2.Buckets.Lifecycle.Get(
    context.TODO(),
    "example-bucket",
    r2.BucketLifecycleGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", lifecycle.Rules)
}

```

### Terraform

```terraform
resource "cloudflare_r2_bucket_lifecycle" "example_r2_bucket_lifecycle" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  bucket_name = "example-bucket"
  rules = [{
    id = "Expire all objects older than 24 hours"
    conditions = {
      prefix = "prefix"
    }
    enabled = true
    abort_multipart_uploads_transition = {
      condition = {
        max_age = 0
        type = "Age"
      }
    }
    delete_objects_transition = {
      condition = {
        max_age = 0
        type = "Age"
      }
    }
    storage_class_transitions = [{
      condition = {
        max_age = 0
        type = "Age"
      }
      storage_class = "InfrequentAccess"
    }]
  }]
}

data "cloudflare_r2_bucket_lifecycle" "example_r2_bucket_lifecycle" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  bucket_name = "example-bucket"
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
  "result": {
    "rules": [
      {
        "abortMultipartUploadsTransition": {
          "condition": {
            "maxAge": 0,
            "type": "Age"
          }
        },
        "conditions": {
          "prefix": "string"
        },
        "deleteObjectsTransition": {
          "condition": {
            "maxAge": 0,
            "type": "Age"
          }
        },
        "enabled": true,
        "id": "Expire all objects older than 24 hours",
        "storageClassTransitions": [
          {
            "condition": {
              "maxAge": 0,
              "type": "Age"
            },
            "storageClass": "InfrequentAccess"
          }
        ]
      }
    ]
  },
  "success": true
}
```

- `errors` (`r2-get-bucket-lifecycle-configuration.response.200.errors`; array of object, required)
  - `code` (`r2-get-bucket-lifecycle-configuration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-bucket-lifecycle-configuration.response.200.errors.message`; string, required)
- `messages` (`r2-get-bucket-lifecycle-configuration.response.200.messages`; array of string, required)
- `result` (`r2-get-bucket-lifecycle-configuration.response.200.result`; object, required)
  - `rules` (`r2-get-bucket-lifecycle-configuration.response.200.result.rules`; array of unknown, optional)
    - `conditions` (`r2-get-bucket-lifecycle-configuration.response.200.result.rules.conditions`; object, required) — Conditions that apply to all transitions of this rule.
      - `prefix` (`r2-get-bucket-lifecycle-configuration.response.200.result.rules.conditions.prefix`; string, required) — Transitions will only apply to objects/uploads in the bucket that start with the given prefix, an empty prefix can be provided to scope rule to all objects/uploads.
    - `enabled` (`r2-get-bucket-lifecycle-configuration.response.200.result.rules.enabled`; boolean, required) — Whether or not this rule is in effect.
    - `id` (`r2-get-bucket-lifecycle-configuration.response.200.result.rules.id`; string, required) — Unique identifier for this rule.
      - example: `"Expire all objects older than 24 hours"`
    - `abortMultipartUploadsTransition` (`r2-get-bucket-lifecycle-configuration.response.200.result.rules.abortMultipartUploadsTransition`; object, optional) — Transition to abort ongoing multipart uploads.
      - `condition` (`r2-get-bucket-lifecycle-configuration.response.200.result.rules.abortMultipartUploadsTransition.condition`; object, optional) — Condition for lifecycle transitions to apply after an object reaches an age in seconds.
        - `maxAge` (`r2-get-bucket-lifecycle-configuration.response.200.result.rules.abortMultipartUploadsTransition.condition.maxAge`; integer, required)
        - `type` (`r2-get-bucket-lifecycle-configuration.response.200.result.rules.abortMultipartUploadsTransition.condition.type`; string, required)
          - one of `"Age"`
    - `deleteObjectsTransition` (`r2-get-bucket-lifecycle-configuration.response.200.result.rules.deleteObjectsTransition`; object, optional) — Transition to delete objects.
      - `condition` (`r2-get-bucket-lifecycle-configuration.response.200.result.rules.deleteObjectsTransition.condition`; one of, optional)
        - one of the following:
          - `r2_lifecycle-age-condition`
            - `maxAge` (`r2_lifecycle-age-condition.maxAge`; integer, required)
            - `type` (`r2_lifecycle-age-condition.type`; string, required)
              - one of `"Age"`
          - `r2_lifecycle-date-condition`
            - `date` (`r2_lifecycle-date-condition.date`; string, required)
              - format: `date-time`
            - `type` (`r2_lifecycle-date-condition.type`; string, required)
              - one of `"Date"`
    - `storageClassTransitions` (`r2-get-bucket-lifecycle-configuration.response.200.result.rules.storageClassTransitions`; array of unknown, optional) — Transitions to change the storage class of objects.
      - `condition` (`r2-get-bucket-lifecycle-configuration.response.200.result.rules.storageClassTransitions.condition`; one of, required)
        - one of the following:
          - `r2_lifecycle-age-condition`
            - `maxAge` (`r2_lifecycle-age-condition.maxAge`; integer, required)
            - `type` (`r2_lifecycle-age-condition.type`; string, required)
              - one of `"Age"`
          - `r2_lifecycle-date-condition`
            - `date` (`r2_lifecycle-date-condition.date`; string, required)
              - format: `date-time`
            - `type` (`r2_lifecycle-date-condition.type`; string, required)
              - one of `"Date"`
      - `storageClass` (`r2-get-bucket-lifecycle-configuration.response.200.result.rules.storageClassTransitions.storageClass`; string, required)
        - one of `"InfrequentAccess"`
- `success` (`r2-get-bucket-lifecycle-configuration.response.200.success`; boolean, required) — Whether the API call was successful.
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

- `errors` (`r2-get-bucket-lifecycle-configuration.response.4XX.errors`; array of object, required)
  - `code` (`r2-get-bucket-lifecycle-configuration.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-bucket-lifecycle-configuration.response.4XX.errors.message`; string, required)
- `messages` (`r2-get-bucket-lifecycle-configuration.response.4XX.messages`; array of string, required)
- `result` (`r2-get-bucket-lifecycle-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-get-bucket-lifecycle-configuration.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/lifecycle/methods/get/index.md
