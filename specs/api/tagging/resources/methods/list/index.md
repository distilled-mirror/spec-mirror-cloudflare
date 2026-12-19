---
title: "List tagged resources"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List tagged resources

Path: API Reference › Tags › Resources

`GET /accounts/{account_id}/tags/resources`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/tags/resources`

Lists all tagged resources for an account.

Accepted token permissions (at least one required): `Tag Write`, `Tag Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`tags-list.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · minLength: `32`

## Query parameters

- `include_navigation` (`tags-list.query.include_navigation`; boolean, optional) — Resolve current namespace Worker navigation by immutable child tag. Optional read-only navigation is omitted for deleted or unresolved children. Lookups are limited to this page, at most five concurrently, with a shared two-second budget. Tag identity, ETag, filters and pagination are unchanged; name filtering still uses the stored resource name. Defaults to false.
  - default: `false`
- `type` (`tags-list.query.type`; array of string, optional) — Filter by resource type. Can be repeated to filter by multiple types (OR logic). Example: ?type=zone&type=worker
- `name` (`tags-list.query.name`; string, optional) — Filter by resource name. Performs a case-insensitive substring match. Example: ?name=my-zone
  - maxLength: `256`
- `id` (`tags-list.query.id`; array of string, optional) — Filter by resource ID. Can be repeated up to 50 times to filter by multiple IDs. Example: ?id=abc&id=def
- `case_insensitive` (`tags-list.query.case_insensitive`; boolean, optional) — Match `tag` keys and values case-insensitively. Stored casing is unchanged. Example: ?tag=environment=production&case_insensitive=true
  - default: `false`
- `tag` (`tags-list.query.tag`; array of string, optional) — Filter resources by tag criteria. This parameter can be repeated multiple times, with AND logic between parameters. Supported syntax: - **Key-only**: `tag=<key>` - Resource must have the tag key (e.g., `tag=production`) - **Key-value**: `tag=<key>=<value>` - Resource must have the tag with specific value (e.g., `tag=env=prod`) - **Multiple values (OR)**: `tag=<key>=<v1>,<v2>` - Resource must have tag with any of the values (e.g., `tag=env=prod,staging`) - **Negate key-only**: `tag=!<key>` - Resource must not have the tag key (e.g., `tag=!archived`) - **Negate key-value**: `tag=<key>!=<value>` - Resource must not have the tag with specific value (e.g., `tag=region!=us-west-1`) Multiple tag parameters are combined with AND logic.
  - example: `["production","env=prod","env=prod,staging","!archived","region!=us-west-1"]`
- `cursor` (`tags-list.query.cursor`; string, optional) — Cursor for pagination.
  - example: `"eyJhY2NvdW50X2lkIjoxMjM0NTY3ODkwfQ"`

## Code samples

### cf CLI

```cf
cf tags resources list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/tags/resources \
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
for await (const resourceTaggingListResponse of client.resourceTagging.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(resourceTaggingListResponse);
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
page = client.resource_tagging.list(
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
  page, err := client.ResourceTagging.List(context.TODO(), resource_tagging.ResourceTaggingListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List tagged resources response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "type": "access_application",
      "etag": "v1:RBNvo1WzZ4oRRq0W9-hkng",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "name": "my-worker-script",
      "tags": {
        "environment": "production",
        "team": "engineering"
      },
      "tags_updated_at": "2024-01-15T10:30:00Z"
    }
  ],
  "result_info": {
    "count": 20,
    "cursor": "eyJhY2NvdW50X2lkIjoxMjM0NTY3ODkwfQ"
  }
}
```

- `errors` (`tags-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`tags-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`tags-list.response.200.errors.message`; string, required)
  - `documentation_url` (`tags-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`tags-list.response.200.errors.source`; object, optional)
    - `pointer` (`tags-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`tags-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`tags-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`tags-list.response.200.messages.message`; string, required)
  - `documentation_url` (`tags-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`tags-list.response.200.messages.source`; object, optional)
    - `pointer` (`tags-list.response.200.messages.source.pointer`; string, optional)
- `success` (`tags-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`tags-list.response.200.result`; array of resource-tagging\_tagged\_resource\_object, optional)
  - every option has:
    - `etag` (`<option>.etag`; string, required) — ETag identifier for optimistic concurrency control. Formatted as "v1:<hash>" where the hash is the base64url-encoded SHA-256 (truncated to 128 bits) of the tags map canonicalized using RFC 8785 (JSON Canonicalization Scheme). Clients should treat ETags as opaque strings and pass them back via the If-Match header on write operations.
      - example: `"v1:RBNvo1WzZ4oRRq0W9-hkng"`
    - `id` (`<option>.id`; string, required) — Identifies the unique resource.
      - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `name` (`<option>.name`; string, required) — Human-readable name of the resource.
      - example: `"my-worker-script"`
    - `tags` (`<option>.tags`; map of string, required) — Contains key-value pairs of tags. Keys normally use Unicode letters, digits, underscores, periods or hyphens and may contain at most 256 characters. Public Worker writes may preserve exact committed legacy pairs or remove them, but new or changed pairs require nonempty keys following the normal rules, so empty and cf: keys cannot be added or changed. For worker and namespace_worker, admin writes and prepare accept legacy keys; these keys (including cf: prefixes and empty keys) may contain UTF-8 up to 1024 bytes, excluding exclamation mark, comma, ampersand, equals and NUL. These Workers also exclude the exact keys cf:service and cf:environment from the configured tag count, including empty values because EWC loses the trailing equals during projection; other keys count normally. The cf: prefix conveys no authority. Values may contain at most 1024 characters and may be empty for key-only tags.
      - example: `{"environment":"production","team":"engineering"}`
    - `tags_updated_at` (`<option>.tags_updated_at`; string, optional) — Monotonic version of the resource's tags: the timestamp assigned when the tags were last written. Returned by read endpoints, by 2PC prepare (the version that will be assigned on commit, unless a concurrent write lands first, in which case a newer version is assigned), and by 2PC commit (the authoritative committed version). Omitted for untagged resources and delete commits: a deleted resource has no current version, and deletions are ordered by event order rather than by version.
      - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - one of the following, each adding:
    - `resource-tagging_tagged_resource_object_access_application` (`access_application`)
      - `type` (`resource-tagging_tagged_resource_object_access_application.type`; string, required)
        - one of `"access_application"`
    - `resource-tagging_tagged_resource_object_access_application_policy` (`access_application_policy`)
      - `type` (`resource-tagging_tagged_resource_object_access_application_policy.type`; string, required)
        - one of `"access_application_policy"`
      - `access_application_id` (`resource-tagging_tagged_resource_object_access_application_policy.access_application_id`; string, required) — Access application ID is required only for access_application_policy resources
        - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
      - `zone_id` (`resource-tagging_tagged_resource_object_access_application_policy.zone_id`; string, required) — Zone ID is required only for zone-level resources
        - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource-tagging_tagged_resource_object_access_group` (`access_group`)
      - `type` (`resource-tagging_tagged_resource_object_access_group.type`; string, required)
        - one of `"access_group"`
    - `resource-tagging_tagged_resource_object_access_service_token` (`access_service_token`)
      - `type` (`resource-tagging_tagged_resource_object_access_service_token.type`; string, required)
        - one of `"access_service_token"`
    - `resource-tagging_tagged_resource_object_account` (`account`)
      - `type` (`resource-tagging_tagged_resource_object_account.type`; string, required)
        - one of `"account"`
    - `resource-tagging_tagged_resource_object_account_ruleset` (`account_ruleset`)
      - `type` (`resource-tagging_tagged_resource_object_account_ruleset.type`; string, required)
        - one of `"account_ruleset"`
    - `resource-tagging_tagged_resource_object_ai_gateway` (`ai_gateway`)
      - `type` (`resource-tagging_tagged_resource_object_ai_gateway.type`; string, required)
        - one of `"ai_gateway"`
    - `resource-tagging_tagged_resource_object_ai_search_instance` (`ai_search_instance`)
      - `type` (`resource-tagging_tagged_resource_object_ai_search_instance.type`; string, required)
        - one of `"ai_search_instance"`
    - `resource-tagging_tagged_resource_object_ai_search_namespace` (`ai_search_namespace`)
      - `type` (`resource-tagging_tagged_resource_object_ai_search_namespace.type`; string, required)
        - one of `"ai_search_namespace"`
    - `resource-tagging_tagged_resource_object_alerting_policy` (`alerting_policy`)
      - `type` (`resource-tagging_tagged_resource_object_alerting_policy.type`; string, required)
        - one of `"alerting_policy"`
    - `resource-tagging_tagged_resource_object_alerting_webhook` (`alerting_webhook`)
      - `type` (`resource-tagging_tagged_resource_object_alerting_webhook.type`; string, required)
        - one of `"alerting_webhook"`
    - `resource-tagging_tagged_resource_object_api_gateway_operation` (`api_gateway_operation`)
      - `type` (`resource-tagging_tagged_resource_object_api_gateway_operation.type`; string, required)
        - one of `"api_gateway_operation"`
      - `zone_id` (`resource-tagging_tagged_resource_object_api_gateway_operation.zone_id`; string, required) — Zone ID is required only for zone-level resources
        - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource-tagging_tagged_resource_object_app_library_application` (`app_library_application`)
      - `type` (`resource-tagging_tagged_resource_object_app_library_application.type`; string, required)
        - one of `"app_library_application"`
    - `resource-tagging_tagged_resource_object_cloudflared_tunnel` (`cloudflared_tunnel`)
      - `type` (`resource-tagging_tagged_resource_object_cloudflared_tunnel.type`; string, required)
        - one of `"cloudflared_tunnel"`
    - `resource-tagging_tagged_resource_object_custom_certificate` (`custom_certificate`)
      - `type` (`resource-tagging_tagged_resource_object_custom_certificate.type`; string, required)
        - one of `"custom_certificate"`
      - `zone_id` (`resource-tagging_tagged_resource_object_custom_certificate.zone_id`; string, required) — Zone ID is required only for zone-level resources
        - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource-tagging_tagged_resource_object_custom_hostname` (`custom_hostname`)
      - `type` (`resource-tagging_tagged_resource_object_custom_hostname.type`; string, required)
        - one of `"custom_hostname"`
      - `zone_id` (`resource-tagging_tagged_resource_object_custom_hostname.zone_id`; string, required) — Zone ID is required only for zone-level resources
        - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource-tagging_tagged_resource_object_cws_deployment` (`cws_deployment`)
      - `type` (`resource-tagging_tagged_resource_object_cws_deployment.type`; string, required)
        - one of `"cws_deployment"`
    - `resource-tagging_tagged_resource_object_cws_policy` (`cws_policy`)
      - `type` (`resource-tagging_tagged_resource_object_cws_policy.type`; string, required)
        - one of `"cws_policy"`
    - `resource-tagging_tagged_resource_object_cws_policy_set` (`cws_policy_set`)
      - `type` (`resource-tagging_tagged_resource_object_cws_policy_set.type`; string, required)
        - one of `"cws_policy_set"`
    - `resource-tagging_tagged_resource_object_cws_workload` (`cws_workload`)
      - `type` (`resource-tagging_tagged_resource_object_cws_workload.type`; string, required)
        - one of `"cws_workload"`
    - `resource-tagging_tagged_resource_object_d1_database` (`d1_database`)
      - `type` (`resource-tagging_tagged_resource_object_d1_database.type`; string, required)
        - one of `"d1_database"`
    - `resource-tagging_tagged_resource_object_device` (`device`)
      - `type` (`resource-tagging_tagged_resource_object_device.type`; string, required)
        - one of `"device"`
    - `resource-tagging_tagged_resource_object_dns_record` (`dns_record`)
      - `type` (`resource-tagging_tagged_resource_object_dns_record.type`; string, required)
        - one of `"dns_record"`
      - `zone_id` (`resource-tagging_tagged_resource_object_dns_record.zone_id`; string, required) — Zone ID is required only for zone-level resources
        - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource-tagging_tagged_resource_object_durable_object_namespace` (`durable_object_namespace`)
      - `type` (`resource-tagging_tagged_resource_object_durable_object_namespace.type`; string, required)
        - one of `"durable_object_namespace"`
    - `resource-tagging_tagged_resource_object_gateway_list` (`gateway_list`)
      - `type` (`resource-tagging_tagged_resource_object_gateway_list.type`; string, required)
        - one of `"gateway_list"`
    - `resource-tagging_tagged_resource_object_gateway_rule` (`gateway_rule`)
      - `type` (`resource-tagging_tagged_resource_object_gateway_rule.type`; string, required)
        - one of `"gateway_rule"`
    - `resource-tagging_tagged_resource_object_healthcheck` (`healthcheck`)
      - `type` (`resource-tagging_tagged_resource_object_healthcheck.type`; string, required)
        - one of `"healthcheck"`
      - `zone_id` (`resource-tagging_tagged_resource_object_healthcheck.zone_id`; string, required) — Zone ID is required only for zone-level resources
        - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource-tagging_tagged_resource_object_image` (`image`)
      - `type` (`resource-tagging_tagged_resource_object_image.type`; string, required)
        - one of `"image"`
    - `resource-tagging_tagged_resource_object_infrastructure_target` (`infrastructure_target`)
      - `type` (`resource-tagging_tagged_resource_object_infrastructure_target.type`; string, required)
        - one of `"infrastructure_target"`
    - `resource-tagging_tagged_resource_object_kv_namespace` (`kv_namespace`)
      - `type` (`resource-tagging_tagged_resource_object_kv_namespace.type`; string, required)
        - one of `"kv_namespace"`
    - `resource-tagging_tagged_resource_object_load_balancer` (`load_balancer`)
      - `type` (`resource-tagging_tagged_resource_object_load_balancer.type`; string, required)
        - one of `"load_balancer"`
      - `zone_id` (`resource-tagging_tagged_resource_object_load_balancer.zone_id`; string, required) — Zone ID is required only for zone-level resources
        - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource-tagging_tagged_resource_object_load_balancer_monitor` (`load_balancer_monitor`)
      - `type` (`resource-tagging_tagged_resource_object_load_balancer_monitor.type`; string, required)
        - one of `"load_balancer_monitor"`
    - `resource-tagging_tagged_resource_object_load_balancer_pool` (`load_balancer_pool`)
      - `type` (`resource-tagging_tagged_resource_object_load_balancer_pool.type`; string, required)
        - one of `"load_balancer_pool"`
    - `resource-tagging_tagged_resource_object_managed_client_certificate` (`managed_client_certificate`)
      - `type` (`resource-tagging_tagged_resource_object_managed_client_certificate.type`; string, required)
        - one of `"managed_client_certificate"`
      - `zone_id` (`resource-tagging_tagged_resource_object_managed_client_certificate.zone_id`; string, required) — Zone ID is required only for zone-level resources
        - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource-tagging_tagged_resource_object_namespace_worker` (`namespace_worker`)
      - `type` (`resource-tagging_tagged_resource_object_namespace_worker.type`; string, required)
        - one of `"namespace_worker"`
      - `navigation` (`resource-tagging_tagged_resource_object_namespace_worker.navigation`; object, optional) — Read-only routing metadata resolved from EWC using the account and immutable namespace Worker ID. Returned only by tagged-resource lists requested with include_navigation=true. Omitted when lookup is unavailable or the child has been deleted. Never supplied on tag writes or stored as extra_data.
        - `namespace_id` (`resource-tagging_tagged_resource_object_namespace_worker.navigation.namespace_id`; string, required)
          - minLength: `1`
        - `namespace_name` (`resource-tagging_tagged_resource_object_namespace_worker.navigation.namespace_name`; string, required)
          - minLength: `1`
        - `script_name` (`resource-tagging_tagged_resource_object_namespace_worker.navigation.script_name`; string, required)
          - minLength: `1`
    - `resource-tagging_tagged_resource_object_pages_project` (`pages_project`)
      - `type` (`resource-tagging_tagged_resource_object_pages_project.type`; string, required)
        - one of `"pages_project"`
    - `resource-tagging_tagged_resource_object_queue` (`queue`)
      - `type` (`resource-tagging_tagged_resource_object_queue.type`; string, required)
        - one of `"queue"`
    - `resource-tagging_tagged_resource_object_r2_bucket` (`r2_bucket`)
      - `type` (`resource-tagging_tagged_resource_object_r2_bucket.type`; string, required)
        - one of `"r2_bucket"`
    - `resource-tagging_tagged_resource_object_resource_share` (`resource_share`)
      - `type` (`resource-tagging_tagged_resource_object_resource_share.type`; string, required)
        - one of `"resource_share"`
    - `resource-tagging_tagged_resource_object_stream_live_input` (`stream_live_input`)
      - `type` (`resource-tagging_tagged_resource_object_stream_live_input.type`; string, required)
        - one of `"stream_live_input"`
    - `resource-tagging_tagged_resource_object_stream_video` (`stream_video`)
      - `type` (`resource-tagging_tagged_resource_object_stream_video.type`; string, required)
        - one of `"stream_video"`
    - `resource-tagging_tagged_resource_object_vectorize_index` (`vectorize_index`)
      - `type` (`resource-tagging_tagged_resource_object_vectorize_index.type`; string, required)
        - one of `"vectorize_index"`
    - `resource-tagging_tagged_resource_object_worker` (`worker`)
      - `type` (`resource-tagging_tagged_resource_object_worker.type`; string, required)
        - one of `"worker"`
    - `resource-tagging_tagged_resource_object_worker_route` (`worker_route`)
      - `type` (`resource-tagging_tagged_resource_object_worker_route.type`; string, required)
        - one of `"worker_route"`
      - `zone_id` (`resource-tagging_tagged_resource_object_worker_route.zone_id`; string, required) — Zone ID is required only for zone-level resources
        - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource-tagging_tagged_resource_object_worker_version` (`worker_version`)
      - `type` (`resource-tagging_tagged_resource_object_worker_version.type`; string, required)
        - one of `"worker_version"`
      - `worker_id` (`resource-tagging_tagged_resource_object_worker_version.worker_id`; string, required) — Worker ID is required only for worker_version resources
        - example: `"3f72a691-44b3-4c11-8642-c18a88ddaa5e"`
    - `resource-tagging_tagged_resource_object_zone` (`zone`)
      - `type` (`resource-tagging_tagged_resource_object_zone.type`; string, required)
        - one of `"zone"`
      - `zone_id` (`resource-tagging_tagged_resource_object_zone.zone_id`; string, required) — Zone ID is required only for zone-level resources
        - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource-tagging_tagged_resource_object_zone_ruleset` (`zone_ruleset`)
      - `type` (`resource-tagging_tagged_resource_object_zone_ruleset.type`; string, required)
        - one of `"zone_ruleset"`
      - `zone_id` (`resource-tagging_tagged_resource_object_zone_ruleset.zone_id`; string, required) — Zone ID is required only for zone-level resources
        - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - discriminator: `type`
- `result_info` (`tags-list.response.200.result_info`; object, optional)
  - `count` (`tags-list.response.200.result_info.count`; integer, optional) — Indicates the number of results returned in the current page.
    - example: `20`
  - `cursor` (`tags-list.response.200.result_info.cursor`; string, optional, nullable) — Provides a cursor for the next page of results. Include this value in the next request to continue pagination.
    - example: `"eyJhY2NvdW50X2lkIjoxMjM0NTY3ODkwfQ"`

### 4XX

List tagged resources response failure.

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

- `errors` (`tags-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tags-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tags-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tags-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

List tagged resources response failure.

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

- `errors` (`tags-list.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tags-list.response.5XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tags-list.response.5XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tags-list.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/tagging/resources/methods/list/index.md
