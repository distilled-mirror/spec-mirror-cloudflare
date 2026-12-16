---
title: "List tag values"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List tag values

Path: API Reference › Tags › Values

`GET /accounts/{account_id}/tags/values/{tag_key}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/tags/values/{tag_key}`

Lists all distinct values for a given tag key, optionally filtered by resource type.

Accepted token permissions (at least one required): `Tag Write`, `Tag Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`tags-list-values.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · minLength: `32`
- `tag_key` (`tags-list-values.path.tag_key`; string, required) — The tag key to retrieve values for.
  - example: `"environment"`

## Query parameters

- `type` (`tags-list-values.query.type`; string, optional) — Filter by resource type.
  - one of `"access_application"`, `"access_application_policy"`, `"access_group"`, `"access_service_token"`, `"account"`, `"account_ruleset"`, `"ai_gateway"`, `"ai_search_instance"`, `"ai_search_namespace"`, `"alerting_policy"`, `"alerting_webhook"`, `"api_gateway_operation"`, `"app_library_application"`, `"cloudflared_tunnel"`, `"custom_certificate"`, `"custom_hostname"`, `"cws_deployment"`, `"cws_policy"`, `"cws_policy_set"`, `"cws_workload"`, `"d1_database"`, `"device"`, `"dns_record"`, `"durable_object_namespace"`, `"gateway_list"`, `"gateway_rule"`, `"healthcheck"`, `"image"`, `"infrastructure_target"`, `"kv_namespace"`, `"load_balancer"`, `"load_balancer_monitor"`, `"load_balancer_pool"`, `"managed_client_certificate"`, `"namespace_worker"`, `"pages_project"`, `"queue"`, `"r2_bucket"`, `"resource_share"`, `"stream_live_input"`, `"stream_video"`, `"vectorize_index"`, `"worker"`, `"worker_route"`, `"worker_version"`, `"zone"`, `"zone_ruleset"` · example: `"zone"`
- `cursor` (`tags-list-values.query.cursor`; string, optional) — Cursor for pagination.
  - example: `"eyJhY2NvdW50X2lkIjoxMjM0NTY3ODkwfQ"`

## Code samples

### cf CLI

```cf
cf tags values list \
    --tag-key <tag-key>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/tags/values/$TAG_KEY \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const valueListResponse of client.resourceTagging.values.list('environment', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(valueListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
page = client.resource_tagging.values.list(
    tag_key="environment",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/resource_tagging"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  page, err := client.ResourceTagging.Values.List(
    context.TODO(),
    "environment",
    resource_tagging.ValueListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List tag values response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    "production",
    "staging"
  ],
  "result_info": {
    "count": 20,
    "cursor": "eyJhY2NvdW50X2lkIjoxMjM0NTY3ODkwfQ"
  }
}
```

- `errors` (`tags-list-values.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`tags-list-values.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`tags-list-values.response.200.errors.message`; string, required)
  - `documentation_url` (`tags-list-values.response.200.errors.documentation_url`; string, optional)
  - `source` (`tags-list-values.response.200.errors.source`; object, optional)
    - `pointer` (`tags-list-values.response.200.errors.source.pointer`; string, optional)
- `messages` (`tags-list-values.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`tags-list-values.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`tags-list-values.response.200.messages.message`; string, required)
  - `documentation_url` (`tags-list-values.response.200.messages.documentation_url`; string, optional)
  - `source` (`tags-list-values.response.200.messages.source`; object, optional)
    - `pointer` (`tags-list-values.response.200.messages.source.pointer`; string, optional)
- `success` (`tags-list-values.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`tags-list-values.response.200.result`; array of string, optional)
  - example: `["production","staging"]`
- `result_info` (`tags-list-values.response.200.result_info`; object, optional)
  - `count` (`tags-list-values.response.200.result_info.count`; integer, optional) — Indicates the number of results returned in the current page.
    - example: `20`
  - `cursor` (`tags-list-values.response.200.result_info.cursor`; string, optional, nullable) — Provides a cursor for the next page of results. Include this value in the next request to continue pagination.
    - example: `"eyJhY2NvdW50X2lkIjoxMjM0NTY3ODkwfQ"`

### 4XX

List tag values response failure.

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

- `errors` (`tags-list-values.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tags-list-values.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tags-list-values.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tags-list-values.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

List tag values response failure.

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

- `errors` (`tags-list-values.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tags-list-values.response.5XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tags-list-values.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tags-list-values.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/tagging/values/methods/list/index.md
