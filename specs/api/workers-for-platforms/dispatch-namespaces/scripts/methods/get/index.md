---
title: "Get Workers for Platforms Script details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Workers for Platforms Script details

Path: API Reference › Workers For Platforms › Dispatch Namespaces › Scripts

`GET /accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}`

Fetch information about a script uploaded to a Workers for Platforms dispatch namespace.

Accepted token permissions (at least one required): `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Workers Metadata Read-Only`, `Workers Namespace Admin`, `Workers Namespace Editor`, `Workers Namespace Content Read-Only`, `Workers Namespace Metadata Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`namespace-worker-script-worker-details.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dispatch_namespace` (`namespace-worker-script-worker-details.path.dispatch_namespace`; string, required) — Name of the Workers for Platforms dispatch namespace.
  - pattern: `^.+$` · example: `"my-dispatch-namespace"`
- `script_name` (`namespace-worker-script-worker-details.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Code samples

### cf CLI

```cf
cf workers-for-platforms dispatch-namespaces scripts get <script-name> \
    --dispatch-namespace <dispatch-namespace>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/dispatch/namespaces/$DISPATCH_NAMESPACE/scripts/$SCRIPT_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const script = await client.workersForPlatforms.dispatch.namespaces.scripts.get(
  'this-is_my_script-01',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', dispatch_namespace: 'my-dispatch-namespace' },
);

console.log(script.created_on);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
script = client.workers_for_platforms.dispatch.namespaces.scripts.get(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    dispatch_namespace="my-dispatch-namespace",
)
print(script.created_on)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workers_for_platforms"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  script, err := client.WorkersForPlatforms.Dispatch.Namespaces.Scripts.Get(
    context.TODO(),
    "my-dispatch-namespace",
    "this-is_my_script-01",
    workers_for_platforms.DispatchNamespaceScriptGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", script.CreatedOn)
}

```

## Responses

### 200

Worker Details Response (Workers for Platforms).

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_on": "2017-01-01T00:00:00Z",
    "dispatch_namespace": "my-dispatch-namespace",
    "modified_on": "2017-01-01T00:00:00Z",
    "script": {
      "cache_options": {
        "cross_version_cache": true,
        "enabled": true
      },
      "compatibility_date": "2021-01-01T00:00:00Z",
      "compatibility_flags": [
        "nodejs_compat"
      ],
      "created_on": "2017-01-01T00:00:00Z",
      "etag": "ea95132c15732412d22c1476fa83f27a",
      "exports": {
        "Admin": {
          "cache": {
            "enabled": true
          },
          "type": "worker"
        },
        "Counter": {
          "storage": "sqlite",
          "type": "durable-object"
        },
        "OldCounter": {
          "renamed_to": "Counter",
          "state": "renamed",
          "type": "durable-object"
        },
        "default": {
          "cache": {
            "enabled": false
          },
          "type": "worker"
        }
      },
      "handlers": [
        "fetch",
        "scheduled"
      ],
      "has_assets": false,
      "has_modules": false,
      "id": "my-workers-script",
      "last_deployed_from": "wrangler",
      "logpush": false,
      "migration_tag": "v1",
      "modified_on": "2017-01-01T00:00:00Z",
      "named_handlers": [
        {
          "handlers": [
            "class"
          ],
          "name": "MyDurableObject"
        }
      ],
      "observability": {
        "enabled": true,
        "head_sampling_rate": 0.1,
        "issues": {
          "enabled": true
        },
        "logs": {
          "destinations": [
            "cloudflare"
          ],
          "enabled": true,
          "head_sampling_rate": 0.1,
          "invocation_logs": true,
          "persist": true
        },
        "redact_query_string": false,
        "traces": {
          "destinations": [
            "cloudflare"
          ],
          "enabled": true,
          "head_sampling_rate": 0.1,
          "persist": true,
          "propagation_policy": "authenticated"
        }
      },
      "placement": {
        "mode": "smart",
        "last_analyzed_at": "2025-01-01T00:00:00Z",
        "status": "SUCCESS"
      },
      "placement_mode": "string",
      "placement_status": "string",
      "tag": "e8f70fdbc8b1fb0b8ddb1af166186758",
      "tags": [
        "my-team",
        "my-public-api"
      ],
      "tail_consumers": [
        {
          "environment": "production",
          "namespace": "my-namespace",
          "service": "my-log-consumer"
        }
      ],
      "usage_model": "standard"
    }
  }
}
```

- `errors` (`namespace-worker-script-worker-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-script-worker-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-script-worker-details.response.200.errors.message`; string, required)
  - `documentation_url` (`namespace-worker-script-worker-details.response.200.errors.documentation_url`; string, optional)
  - `source` (`namespace-worker-script-worker-details.response.200.errors.source`; object, optional)
    - `pointer` (`namespace-worker-script-worker-details.response.200.errors.source.pointer`; string, optional)
- `messages` (`namespace-worker-script-worker-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-script-worker-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-script-worker-details.response.200.messages.message`; string, required)
  - `documentation_url` (`namespace-worker-script-worker-details.response.200.messages.documentation_url`; string, optional)
  - `source` (`namespace-worker-script-worker-details.response.200.messages.source`; object, optional)
    - `pointer` (`namespace-worker-script-worker-details.response.200.messages.source.pointer`; string, optional)
- `success` (`namespace-worker-script-worker-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`namespace-worker-script-worker-details.response.200.result`; object, required) — Details about a worker uploaded to a Workers for Platforms namespace.
  - `created_on` (`namespace-worker-script-worker-details.response.200.result.created_on`; string, optional) — When the script was created.
    - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
  - `dispatch_namespace` (`namespace-worker-script-worker-details.response.200.result.dispatch_namespace`; string, optional) — Name of the Workers for Platforms dispatch namespace.
    - pattern: `^.+$` · example: `"my-dispatch-namespace"`
  - `modified_on` (`namespace-worker-script-worker-details.response.200.result.modified_on`; string, optional) — When the script was last modified.
    - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
  - `script` (`namespace-worker-script-worker-details.response.200.result.script`; object, optional)
    - `cache_options` (`namespace-worker-script-worker-details.response.200.result.script.cache_options`; object, optional) — Global CacheW configuration for the Worker. When caching is on, the platform provisions a `cloudflare.app` zone for the Worker. A `type: worker` entry in the `exports` map can override this value for a single entrypoint.
      - `enabled` (`namespace-worker-script-worker-details.response.200.result.script.cache_options.enabled`; boolean, required) — Whether caching is enabled for this Worker.
        - default: `false` · example: `true`
      - `cross_version_cache` (`namespace-worker-script-worker-details.response.200.result.script.cache_options.cross_version_cache`; boolean, optional) — Whether cached responses are shared across Worker version uploads. This is independent of `enabled`. It can stay true while caching is off, so the preference survives turning caching off and back on.
        - default: `false` · example: `true`
    - `compatibility_date` (`namespace-worker-script-worker-details.response.200.result.script.compatibility_date`; string, optional) — Date indicating targeted support in the Workers runtime. Backwards incompatible fixes to the runtime following this date will not affect this Worker.
      - example: `"2021-01-01T00:00:00Z"`
    - `compatibility_flags` (`namespace-worker-script-worker-details.response.200.result.script.compatibility_flags`; array of string, optional) — Flags that enable or disable certain features in the Workers runtime. Used to enable upcoming features or opt in or out of specific changes not included in a `compatibility_date`.
      - default: `[]` · example: `["nodejs_compat"]`
    - `created_on` (`namespace-worker-script-worker-details.response.200.result.script.created_on`; string, optional) — When the script was created.
      - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
    - `etag` (`namespace-worker-script-worker-details.response.200.result.script.etag`; string, optional) — Hashed script content, can be used in a If-None-Match header when updating.
      - example: `"ea95132c15732412d22c1476fa83f27a"`
    - `exports` (`namespace-worker-script-worker-details.response.200.result.script.exports`; map of one of, optional) — Declarative exports for the Worker's most recent version, including Durable Object classes (with their `storage` backend) and named Worker entrypoints. Tombstoned lifecycle entries are omitted, so only live exports (`created` and `expecting-transfer`) are returned.
      - example: `{"Admin":{"cache":{"enabled":true},"type":"worker"},"Counter":{"storage":"sqlite","type":"durable-object"},"OldCounter":{"renamed_to":"Counter","state":"renamed","type":"durable-object"},"default":{"cache":{"enabled":false},"type":"worker"}}`
    - `handlers` (`namespace-worker-script-worker-details.response.200.result.script.handlers`; array of string, optional) — The names of handlers exported as part of the default export.
      - example: `["fetch","scheduled"]`
    - `has_assets` (`namespace-worker-script-worker-details.response.200.result.script.has_assets`; boolean, optional) — Whether a Worker contains assets.
      - example: `false`
    - `has_modules` (`namespace-worker-script-worker-details.response.200.result.script.has_modules`; boolean, optional) — Whether a Worker contains modules.
      - example: `false`
    - `id` (`namespace-worker-script-worker-details.response.200.result.script.id`; string, optional) — The name used to identify the script.
      - example: `"my-workers-script"`
    - `last_deployed_from` (`namespace-worker-script-worker-details.response.200.result.script.last_deployed_from`; string, optional) — The client most recently used to deploy this Worker.
      - example: `"wrangler"`
    - `logpush` (`namespace-worker-script-worker-details.response.200.result.script.logpush`; boolean, optional) — Whether Logpush is turned on for the Worker.
      - default: `false` · example: `false`
    - `migration_tag` (`namespace-worker-script-worker-details.response.200.result.script.migration_tag`; string, optional) — The tag of the Durable Object migration that was most recently applied for this Worker.
      - example: `"v1"`
    - `modified_on` (`namespace-worker-script-worker-details.response.200.result.script.modified_on`; string, optional) — When the script was last modified.
      - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
    - `named_handlers` (`namespace-worker-script-worker-details.response.200.result.script.named_handlers`; array of object, optional) — Named exports, such as Durable Object class implementations and named entrypoints.
      - `handlers` (`namespace-worker-script-worker-details.response.200.result.script.named_handlers.handlers`; array of string, optional) — The names of handlers exported as part of the named export.
        - example: `["class"]`
      - `name` (`namespace-worker-script-worker-details.response.200.result.script.named_handlers.name`; string, optional) — The name of the export.
        - example: `"MyDurableObject"`
    - `observability` (`namespace-worker-script-worker-details.response.200.result.script.observability`; object, optional) — Observability settings for the Worker.
      - `enabled` (`namespace-worker-script-worker-details.response.200.result.script.observability.enabled`; boolean, required) — Whether observability is enabled for the Worker.
        - example: `true`
      - `head_sampling_rate` (`namespace-worker-script-worker-details.response.200.result.script.observability.head_sampling_rate`; number, optional, nullable) — The sampling rate for incoming requests. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
        - example: `0.1`
      - `issues` (`namespace-worker-script-worker-details.response.200.result.script.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Worker.
        - `enabled` (`namespace-worker-script-worker-details.response.200.result.script.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Worker.
          - example: `true`
      - `logs` (`namespace-worker-script-worker-details.response.200.result.script.observability.logs`; object, optional, nullable) — Log settings for the Worker.
        - `enabled` (`namespace-worker-script-worker-details.response.200.result.script.observability.logs.enabled`; boolean, required) — Whether logs are enabled for the Worker.
          - example: `true`
        - `invocation_logs` (`namespace-worker-script-worker-details.response.200.result.script.observability.logs.invocation_logs`; boolean, required) — Whether [invocation logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#invocation-logs) are enabled for the Worker.
          - example: `true`
        - `destinations` (`namespace-worker-script-worker-details.response.200.result.script.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
          - example: `["cloudflare"]`
        - `head_sampling_rate` (`namespace-worker-script-worker-details.response.200.result.script.observability.logs.head_sampling_rate`; number, optional, nullable) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
          - example: `0.1`
        - `persist` (`namespace-worker-script-worker-details.response.200.result.script.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Worker.
          - default: `true` · example: `true`
      - `redact_query_string` (`namespace-worker-script-worker-details.response.200.result.script.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
        - default: `false` · example: `false`
      - `traces` (`namespace-worker-script-worker-details.response.200.result.script.observability.traces`; object, optional, nullable) — Trace settings for the Worker.
        - `destinations` (`namespace-worker-script-worker-details.response.200.result.script.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
          - example: `["cloudflare"]`
        - `enabled` (`namespace-worker-script-worker-details.response.200.result.script.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Worker.
          - example: `true`
        - `head_sampling_rate` (`namespace-worker-script-worker-details.response.200.result.script.observability.traces.head_sampling_rate`; number, optional, nullable) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
          - example: `0.1`
        - `persist` (`namespace-worker-script-worker-details.response.200.result.script.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Worker.
          - default: `true` · example: `true`
        - `propagation_policy` (`namespace-worker-script-worker-details.response.200.result.script.observability.traces.propagation_policy`; string, optional, nullable) — Controls how inbound trace context (traceparent/tracestate) headers on incoming requests are handled. "authenticated" honors inbound trace context only when accompanied by a valid trace auth token. "accept" unconditionally accepts inbound trace context. Requires the trace propagation feature to be enabled. Returns null when the trace propagation feature is not enabled for the account.
          - one of `"authenticated"`, `"accept"`, `null`
    - `placement` (`namespace-worker-script-worker-details.response.200.result.script.placement`; workers\_placement\_info, optional) — Configuration for [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement). Specify mode='smart' for Smart Placement, or one of region/hostname/host.
      - `last_analyzed_at` (`namespace-worker-script-worker-details.response.200.result.script.placement.last_analyzed_at`; string, optional) — The last time the script was analyzed for [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
        - format: `date-time` · example: `"2025-01-01T00:00:00Z"`
      - `status` (`namespace-worker-script-worker-details.response.200.result.script.placement.status`; string, optional) — Status of [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
        - one of `"SUCCESS"`, `"UNSUPPORTED_APPLICATION"`, `"INSUFFICIENT_INVOCATIONS"`
      - and one of the following:
        - `object`
          - `mode` (`namespace-worker-script-worker-details.response.200.result.script.placement.1.mode`; string, required) — Enables [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
            - one of `"smart"`
        - `object`
          - `region` (`namespace-worker-script-worker-details.response.200.result.script.placement.2.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
            - example: `"aws:us-east-1"`
        - `object`
          - `hostname` (`namespace-worker-script-worker-details.response.200.result.script.placement.3.hostname`; string, required) — HTTP hostname for targeted placement.
            - example: `"api.example.com"`
        - `object`
          - `host` (`namespace-worker-script-worker-details.response.200.result.script.placement.4.host`; string, required) — TCP host and port for targeted placement.
            - example: `"db.example.com:5432"`
        - `object`
          - `mode` (`namespace-worker-script-worker-details.response.200.result.script.placement.5.mode`; string, required) — Targeted placement mode.
            - one of `"targeted"`
          - `region` (`namespace-worker-script-worker-details.response.200.result.script.placement.5.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
            - example: `"aws:us-east-1"`
        - `object`
          - `hostname` (`namespace-worker-script-worker-details.response.200.result.script.placement.6.hostname`; string, required) — HTTP hostname for targeted placement.
            - example: `"api.example.com"`
          - `mode` (`namespace-worker-script-worker-details.response.200.result.script.placement.6.mode`; string, required) — Targeted placement mode.
            - one of `"targeted"`
        - `object`
          - `host` (`namespace-worker-script-worker-details.response.200.result.script.placement.7.host`; string, required) — TCP host and port for targeted placement.
            - example: `"db.example.com:5432"`
          - `mode` (`namespace-worker-script-worker-details.response.200.result.script.placement.7.mode`; string, required) — Targeted placement mode.
            - one of `"targeted"`
        - `object`
          - `mode` (`namespace-worker-script-worker-details.response.200.result.script.placement.8.mode`; string, required) — Targeted placement mode.
            - one of `"targeted"`
          - `target` (`namespace-worker-script-worker-details.response.200.result.script.placement.8.target`; array of workers\_placement\_target, required) — Array of placement targets (currently limited to single target).
            - one of the following:
              - `object`
                - `region` (`namespace-worker-script-worker-details.response.200.result.script.placement.8.target.1.region`; string, required) — Cloud region in format 'provider:region'.
                  - example: `"aws:us-east-1"`
              - `object`
                - `hostname` (`namespace-worker-script-worker-details.response.200.result.script.placement.8.target.2.hostname`; string, required) — HTTP hostname for targeted placement.
                  - example: `"api.example.com"`
              - `object`
                - `host` (`namespace-worker-script-worker-details.response.200.result.script.placement.8.target.3.host`; string, required) — TCP host:port for targeted placement.
                  - example: `"db.example.com:5432"`
    - `placement_mode` (`namespace-worker-script-worker-details.response.200.result.script.placement_mode`; string, optional, deprecated) — Configuration for [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement). Specify mode='smart' for Smart Placement, or one of region/hostname/host.
      - one of `"smart"`, `"targeted"`
    - `placement_status` (`namespace-worker-script-worker-details.response.200.result.script.placement_status`; string, optional, deprecated) — Status of [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
      - one of `"SUCCESS"`, `"UNSUPPORTED_APPLICATION"`, `"INSUFFICIENT_INVOCATIONS"`
    - `tag` (`namespace-worker-script-worker-details.response.200.result.script.tag`; string, optional) — The immutable ID of the script.
      - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
    - `tags` (`namespace-worker-script-worker-details.response.200.result.script.tags`; array of string, optional, nullable) — Tags associated with the Worker.
      - maxLength: `1024` · pattern: `^[^,&]*$` · example: `["my-team","my-public-api"]`
    - `tail_consumers` (`namespace-worker-script-worker-details.response.200.result.script.tail_consumers`; array of object, optional, nullable) — List of Workers that will consume logs from the attached Worker.
      - `service` (`namespace-worker-script-worker-details.response.200.result.script.tail_consumers.service`; string, required) — Name of Worker that is to be the consumer.
        - example: `"my-log-consumer"`
      - `environment` (`namespace-worker-script-worker-details.response.200.result.script.tail_consumers.environment`; string, optional) — Optional environment if the Worker utilizes one.
        - example: `"production"`
      - `namespace` (`namespace-worker-script-worker-details.response.200.result.script.tail_consumers.namespace`; string, optional) — Optional dispatch namespace the script belongs to.
        - example: `"my-namespace"`
    - `usage_model` (`namespace-worker-script-worker-details.response.200.result.script.usage_model`; string, optional) — Usage model for the Worker invocations.
      - one of `"standard"`, `"bundled"`, `"unbound"` · default: `"standard"` · example: `"standard"`

### 4XX

Worker Details Failure (Workers for Platforms).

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

- `errors` (`namespace-worker-script-worker-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`namespace-worker-script-worker-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`namespace-worker-script-worker-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`namespace-worker-script-worker-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-for-platforms/dispatch-namespaces/scripts/methods/get/index.md
