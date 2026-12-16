---
title: "Delete tags from an account or zone-level resource"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete tags from an account or zone-level resource

Path: API Reference › Tags › Account Resources

`DELETE /{account_or_zone}/{account_or_zone_id}/tags`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/tags`

Removes all tags from a specific account or zone-level resource.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`tags-delete.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`tags-delete.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · minLength: `32`

## Query parameters

- `resource_id` (`tags-delete.query.resource_id`; string, required) — The ID of the resource to remove tags from.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `resource_type` (`tags-delete.query.resource_type`; string, required) — The type of the resource.
  - one of `"access_application"`, `"access_group"`, `"access_service_token"`, `"account"`, `"account_ruleset"`, `"ai_gateway"`, `"ai_search_instance"`, `"ai_search_namespace"`, `"alerting_policy"`, `"alerting_webhook"`, `"app_library_application"`, `"cloudflared_tunnel"`, `"cws_deployment"`, `"cws_policy"`, `"cws_policy_set"`, `"cws_workload"`, `"d1_database"`, `"device"`, `"durable_object_namespace"`, `"gateway_list"`, `"gateway_rule"`, `"image"`, `"infrastructure_target"`, `"kv_namespace"`, `"load_balancer_monitor"`, `"load_balancer_pool"`, `"namespace_worker"`, `"pages_project"`, `"queue"`, `"r2_bucket"`, `"resource_share"`, `"stream_live_input"`, `"stream_video"`, `"vectorize_index"`, `"worker"`, `"worker_version"` · example: `"worker"`
- `worker_id` (`tags-delete.query.worker_id`; string, optional) — Worker identifier. Required for worker_version resources.
  - example: `"3f72a691-44b3-4c11-8642-c18a88ddaa5e"`

## Header parameters

- `If-Match` (`tags-delete.header.If-Match`; string, optional) — ETag value for optimistic concurrency control. When provided, the server will verify the current resource ETag matches before applying the write. Returns 412 Precondition Failed if the resource has been modified since the ETag was obtained. Omit this header for unconditional writes.
  - example: `"\"v1:RBNvo1WzZ4oRRq0W9-hkng\""`

## Code samples

### cf CLI

```cf
cf tags account-resources delete \
    --resource-id <resource-id> \
    --resource-type <resource-type>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/tags \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "resource_id=$RESOURCE_ID" \
    --url-query "resource_type=$RESOURCE_TYPE"
```

### TypeScript (account)

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

await client.resourceTagging.accountTags.delete({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  resource_id: '023e105f4ecef8ad9ca31a8372d0c353',
  resource_type: 'worker',
});
```

### TypeScript (zone)

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

await client.resourceTagging.zoneTags.delete({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  resource_id: '023e105f4ecef8ad9ca31a8372d0c353',
  resource_type: 'zone',
});
```

### Python (account)

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
client.resource_tagging.account_tags.delete(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    resource_id="023e105f4ecef8ad9ca31a8372d0c353",
    resource_type="worker",
)
```

### Python (zone)

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
client.resource_tagging.zone_tags.delete(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    resource_id="023e105f4ecef8ad9ca31a8372d0c353",
    resource_type="zone",
)
```

### Go (account)

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/resource_tagging"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  err := client.ResourceTagging.AccountTags.Delete(context.TODO(), resource_tagging.AccountTagDeleteParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    ResourceID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    ResourceType: cloudflare.F(resource_tagging.AccountTagDeleteParamsResourceTypeWorker),
  })
  if err != nil {
    panic(err.Error())
  }
}

```

### Go (zone)

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/resource_tagging"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  err := client.ResourceTagging.ZoneTags.Delete(context.TODO(), resource_tagging.ZoneTagDeleteParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    ResourceID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    ResourceType: cloudflare.F(resource_tagging.ZoneTagDeleteParamsResourceTypeZone),
  })
  if err != nil {
    panic(err.Error())
  }
}

```

## Responses

### 204

Tags successfully deleted (no content).

### 412

Precondition failed. The resource has been modified since the provided ETag was obtained.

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

- `errors` (`tags-delete.response.412.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tags-delete.response.412.messages`; array of object, required)
  - example: `[]`
- `result` (`tags-delete.response.412.result`; object, required, nullable)
  - one of `null`
- `success` (`tags-delete.response.412.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Delete tags response failure.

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

- `errors` (`tags-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tags-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tags-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tags-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

Delete tags response failure.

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

- `errors` (`tags-delete.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tags-delete.response.5XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tags-delete.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tags-delete.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/tagging/account-resources/methods/delete/index.md
