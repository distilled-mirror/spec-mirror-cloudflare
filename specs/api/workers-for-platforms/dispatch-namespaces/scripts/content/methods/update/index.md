---
title: "Replace Workers for Platforms Script Content"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace Workers for Platforms Script Content

Path: API Reference › Workers For Platforms › Dispatch Namespaces › Scripts › Content

`PUT /accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/content`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/content`

Replace content for a script uploaded to a Workers for Platforms dispatch namespace.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Editor`, `Workers Namespace Admin`, `Workers Namespace Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`namespace-worker-put-script-content.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dispatch_namespace` (`namespace-worker-put-script-content.path.dispatch_namespace`; string, required) — Name of the Workers for Platforms dispatch namespace.
  - pattern: `^.+$` · example: `"my-dispatch-namespace"`
- `script_name` (`namespace-worker-put-script-content.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Header parameters

- `CF-WORKER-BODY-PART` (`namespace-worker-put-script-content.header.CF-WORKER-BODY-PART`; string, optional) — The multipart name of a script upload part containing script content in service worker format. Alternative to including in a metadata part.
- `CF-WORKER-MAIN-MODULE-PART` (`namespace-worker-put-script-content.header.CF-WORKER-MAIN-MODULE-PART`; string, optional) — The multipart name of a script upload part containing script content in es module format. Alternative to including in a metadata part.

## Request body (multipart/form-data)

_Required._

- `metadata` (`namespace-worker-put-script-content.metadata`; object, required) — JSON-encoded metadata about the uploaded parts and Worker configuration.
  - `body_part` (`namespace-worker-put-script-content.metadata.body_part`; string, optional) — Name of the part in the multipart request that contains the script (e.g. the file adding a listener to the `fetch` event). Indicates a `service worker syntax` Worker.
    - example: `"worker.js"`
  - `main_module` (`namespace-worker-put-script-content.metadata.main_module`; string, optional) — Name of the part in the multipart request that contains the main module (e.g. the file exporting a `fetch` handler). Indicates a `module syntax` Worker.
    - example: `"worker.js"`
- `files` (`namespace-worker-put-script-content.files`; array of string, optional) — An array of modules (often JavaScript files) comprising a Worker script. At least one module must be present and referenced in the metadata as `main_module` or `body_part` by filename.<br/>Possible Content-Type(s) are: `application/javascript+module`, `text/javascript+module`, `application/javascript`, `text/javascript`, `text/x-python`, `text/x-python-requirement`, `application/wasm`, `text/plain`, `application/octet-stream`, `application/source-map`.
  - format: `binary`

## Example request

```text
{
  "files": [
    "<files>",
    "<files>"
  ],
  "metadata": {
    "body_part": "worker.js",
    "main_module": "worker.js"
  }
}
```

## Code samples

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const script = await client.workersForPlatforms.dispatch.namespaces.scripts.content.update(
  'this-is_my_script-01',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    dispatch_namespace: 'my-dispatch-namespace',
    metadata: {},
  },
);

console.log(script.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
script = client.workers_for_platforms.dispatch.namespaces.scripts.content.update(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    dispatch_namespace="my-dispatch-namespace",
    metadata={},
)
print(script.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workers"
  "github.com/cloudflare/cloudflare-go/workers_for_platforms"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  script, err := client.WorkersForPlatforms.Dispatch.Namespaces.Scripts.Content.Update(
    context.TODO(),
    "my-dispatch-namespace",
    "this-is_my_script-01",
    workers_for_platforms.DispatchNamespaceScriptContentUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Metadata: cloudflare.F(workers.WorkerMetadataParam{

      }),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", script.ID)
}

```

## Responses

### 200

Put script content (Workers for Platforms).

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
```

- `errors` (`namespace-worker-put-script-content.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-put-script-content.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-put-script-content.response.200.errors.message`; string, required)
  - `documentation_url` (`namespace-worker-put-script-content.response.200.errors.documentation_url`; string, optional)
  - `source` (`namespace-worker-put-script-content.response.200.errors.source`; object, optional)
    - `pointer` (`namespace-worker-put-script-content.response.200.errors.source.pointer`; string, optional)
- `messages` (`namespace-worker-put-script-content.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-put-script-content.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-put-script-content.response.200.messages.message`; string, required)
  - `documentation_url` (`namespace-worker-put-script-content.response.200.messages.documentation_url`; string, optional)
  - `source` (`namespace-worker-put-script-content.response.200.messages.source`; object, optional)
    - `pointer` (`namespace-worker-put-script-content.response.200.messages.source.pointer`; string, optional)
- `success` (`namespace-worker-put-script-content.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`namespace-worker-put-script-content.response.200.result`; object, required)
  - `cache_options` (`namespace-worker-put-script-content.response.200.result.cache_options`; object, optional) — Global CacheW configuration for the Worker. When caching is on, the platform provisions a `cloudflare.app` zone for the Worker. A `type: worker` entry in the `exports` map can override this value for a single entrypoint.
    - `enabled` (`namespace-worker-put-script-content.response.200.result.cache_options.enabled`; boolean, required) — Whether caching is enabled for this Worker.
      - default: `false` · example: `true`
    - `cross_version_cache` (`namespace-worker-put-script-content.response.200.result.cache_options.cross_version_cache`; boolean, optional) — Whether cached responses are shared across Worker version uploads. This is independent of `enabled`. It can stay true while caching is off, so the preference survives turning caching off and back on.
      - default: `false` · example: `true`
  - `compatibility_date` (`namespace-worker-put-script-content.response.200.result.compatibility_date`; string, optional) — Date indicating targeted support in the Workers runtime. Backwards incompatible fixes to the runtime following this date will not affect this Worker.
    - example: `"2021-01-01T00:00:00Z"`
  - `compatibility_flags` (`namespace-worker-put-script-content.response.200.result.compatibility_flags`; array of string, optional) — Flags that enable or disable certain features in the Workers runtime. Used to enable upcoming features or opt in or out of specific changes not included in a `compatibility_date`.
    - default: `[]` · example: `["nodejs_compat"]`
  - `created_on` (`namespace-worker-put-script-content.response.200.result.created_on`; string, optional) — When the script was created.
    - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
  - `etag` (`namespace-worker-put-script-content.response.200.result.etag`; string, optional) — Hashed script content, can be used in a If-None-Match header when updating.
    - example: `"ea95132c15732412d22c1476fa83f27a"`
  - `exports` (`namespace-worker-put-script-content.response.200.result.exports`; map of one of, optional) — Declarative exports for the Worker's most recent version, including Durable Object classes (with their `storage` backend) and named Worker entrypoints. Tombstoned lifecycle entries are omitted, so only live exports (`created` and `expecting-transfer`) are returned.
    - example: `{"Admin":{"cache":{"enabled":true},"type":"worker"},"Counter":{"storage":"sqlite","type":"durable-object"},"OldCounter":{"renamed_to":"Counter","state":"renamed","type":"durable-object"},"default":{"cache":{"enabled":false},"type":"worker"}}`
  - `handlers` (`namespace-worker-put-script-content.response.200.result.handlers`; array of string, optional) — The names of handlers exported as part of the default export.
    - example: `["fetch","scheduled"]`
  - `has_assets` (`namespace-worker-put-script-content.response.200.result.has_assets`; boolean, optional) — Whether a Worker contains assets.
    - example: `false`
  - `has_modules` (`namespace-worker-put-script-content.response.200.result.has_modules`; boolean, optional) — Whether a Worker contains modules.
    - example: `false`
  - `id` (`namespace-worker-put-script-content.response.200.result.id`; string, optional) — The name used to identify the script.
    - example: `"my-workers-script"`
  - `last_deployed_from` (`namespace-worker-put-script-content.response.200.result.last_deployed_from`; string, optional) — The client most recently used to deploy this Worker.
    - example: `"wrangler"`
  - `logpush` (`namespace-worker-put-script-content.response.200.result.logpush`; boolean, optional) — Whether Logpush is turned on for the Worker.
    - default: `false` · example: `false`
  - `migration_tag` (`namespace-worker-put-script-content.response.200.result.migration_tag`; string, optional) — The tag of the Durable Object migration that was most recently applied for this Worker.
    - example: `"v1"`
  - `modified_on` (`namespace-worker-put-script-content.response.200.result.modified_on`; string, optional) — When the script was last modified.
    - format: `date-time` · example: `"2017-01-01T00:00:00Z"`
  - `named_handlers` (`namespace-worker-put-script-content.response.200.result.named_handlers`; array of object, optional) — Named exports, such as Durable Object class implementations and named entrypoints.
    - `handlers` (`namespace-worker-put-script-content.response.200.result.named_handlers.handlers`; array of string, optional) — The names of handlers exported as part of the named export.
      - example: `["class"]`
    - `name` (`namespace-worker-put-script-content.response.200.result.named_handlers.name`; string, optional) — The name of the export.
      - example: `"MyDurableObject"`
  - `observability` (`namespace-worker-put-script-content.response.200.result.observability`; object, optional) — Observability settings for the Worker.
    - `enabled` (`namespace-worker-put-script-content.response.200.result.observability.enabled`; boolean, required) — Whether observability is enabled for the Worker.
      - example: `true`
    - `head_sampling_rate` (`namespace-worker-put-script-content.response.200.result.observability.head_sampling_rate`; number, optional, nullable) — The sampling rate for incoming requests. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
      - example: `0.1`
    - `issues` (`namespace-worker-put-script-content.response.200.result.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Worker.
      - `enabled` (`namespace-worker-put-script-content.response.200.result.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Worker.
        - example: `true`
    - `logs` (`namespace-worker-put-script-content.response.200.result.observability.logs`; object, optional, nullable) — Log settings for the Worker.
      - `enabled` (`namespace-worker-put-script-content.response.200.result.observability.logs.enabled`; boolean, required) — Whether logs are enabled for the Worker.
        - example: `true`
      - `invocation_logs` (`namespace-worker-put-script-content.response.200.result.observability.logs.invocation_logs`; boolean, required) — Whether [invocation logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#invocation-logs) are enabled for the Worker.
        - example: `true`
      - `destinations` (`namespace-worker-put-script-content.response.200.result.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
        - example: `["cloudflare"]`
      - `head_sampling_rate` (`namespace-worker-put-script-content.response.200.result.observability.logs.head_sampling_rate`; number, optional, nullable) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
        - example: `0.1`
      - `persist` (`namespace-worker-put-script-content.response.200.result.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Worker.
        - default: `true` · example: `true`
    - `redact_query_string` (`namespace-worker-put-script-content.response.200.result.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
      - default: `false` · example: `false`
    - `traces` (`namespace-worker-put-script-content.response.200.result.observability.traces`; object, optional, nullable) — Trace settings for the Worker.
      - `destinations` (`namespace-worker-put-script-content.response.200.result.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
        - example: `["cloudflare"]`
      - `enabled` (`namespace-worker-put-script-content.response.200.result.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Worker.
        - example: `true`
      - `head_sampling_rate` (`namespace-worker-put-script-content.response.200.result.observability.traces.head_sampling_rate`; number, optional, nullable) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
        - example: `0.1`
      - `persist` (`namespace-worker-put-script-content.response.200.result.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Worker.
        - default: `true` · example: `true`
      - `propagation_policy` (`namespace-worker-put-script-content.response.200.result.observability.traces.propagation_policy`; string, optional, nullable) — Controls how inbound trace context (traceparent/tracestate) headers on incoming requests are handled. "authenticated" honors inbound trace context only when accompanied by a valid trace auth token. "accept" unconditionally accepts inbound trace context. Requires the trace propagation feature to be enabled. Returns null when the trace propagation feature is not enabled for the account.
        - one of `"authenticated"`, `"accept"`, `null`
  - `placement` (`namespace-worker-put-script-content.response.200.result.placement`; workers\_placement\_info, optional) — Configuration for [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement). Specify mode='smart' for Smart Placement, or one of region/hostname/host.
    - `last_analyzed_at` (`namespace-worker-put-script-content.response.200.result.placement.last_analyzed_at`; string, optional) — The last time the script was analyzed for [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
      - format: `date-time` · example: `"2025-01-01T00:00:00Z"`
    - `status` (`namespace-worker-put-script-content.response.200.result.placement.status`; string, optional) — Status of [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
      - one of `"SUCCESS"`, `"UNSUPPORTED_APPLICATION"`, `"INSUFFICIENT_INVOCATIONS"`
    - and one of the following:
      - `object`
        - `mode` (`namespace-worker-put-script-content.response.200.result.placement.1.mode`; string, required) — Enables [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
          - one of `"smart"`
      - `object`
        - `region` (`namespace-worker-put-script-content.response.200.result.placement.2.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
          - example: `"aws:us-east-1"`
      - `object`
        - `hostname` (`namespace-worker-put-script-content.response.200.result.placement.3.hostname`; string, required) — HTTP hostname for targeted placement.
          - example: `"api.example.com"`
      - `object`
        - `host` (`namespace-worker-put-script-content.response.200.result.placement.4.host`; string, required) — TCP host and port for targeted placement.
          - example: `"db.example.com:5432"`
      - `object`
        - `mode` (`namespace-worker-put-script-content.response.200.result.placement.5.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
        - `region` (`namespace-worker-put-script-content.response.200.result.placement.5.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
          - example: `"aws:us-east-1"`
      - `object`
        - `hostname` (`namespace-worker-put-script-content.response.200.result.placement.6.hostname`; string, required) — HTTP hostname for targeted placement.
          - example: `"api.example.com"`
        - `mode` (`namespace-worker-put-script-content.response.200.result.placement.6.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
      - `object`
        - `host` (`namespace-worker-put-script-content.response.200.result.placement.7.host`; string, required) — TCP host and port for targeted placement.
          - example: `"db.example.com:5432"`
        - `mode` (`namespace-worker-put-script-content.response.200.result.placement.7.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
      - `object`
        - `mode` (`namespace-worker-put-script-content.response.200.result.placement.8.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
        - `target` (`namespace-worker-put-script-content.response.200.result.placement.8.target`; array of workers\_placement\_target, required) — Array of placement targets (currently limited to single target).
          - one of the following:
            - `object`
              - `region` (`namespace-worker-put-script-content.response.200.result.placement.8.target.1.region`; string, required) — Cloud region in format 'provider:region'.
                - example: `"aws:us-east-1"`
            - `object`
              - `hostname` (`namespace-worker-put-script-content.response.200.result.placement.8.target.2.hostname`; string, required) — HTTP hostname for targeted placement.
                - example: `"api.example.com"`
            - `object`
              - `host` (`namespace-worker-put-script-content.response.200.result.placement.8.target.3.host`; string, required) — TCP host:port for targeted placement.
                - example: `"db.example.com:5432"`
  - `placement_mode` (`namespace-worker-put-script-content.response.200.result.placement_mode`; string, optional, deprecated) — Configuration for [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement). Specify mode='smart' for Smart Placement, or one of region/hostname/host.
    - one of `"smart"`, `"targeted"`
  - `placement_status` (`namespace-worker-put-script-content.response.200.result.placement_status`; string, optional, deprecated) — Status of [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
    - one of `"SUCCESS"`, `"UNSUPPORTED_APPLICATION"`, `"INSUFFICIENT_INVOCATIONS"`
  - `tag` (`namespace-worker-put-script-content.response.200.result.tag`; string, optional) — The immutable ID of the script.
    - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
  - `tags` (`namespace-worker-put-script-content.response.200.result.tags`; array of string, optional, nullable) — Tags associated with the Worker.
    - maxLength: `1024` · pattern: `^[^,&]*$` · example: `["my-team","my-public-api"]`
  - `tail_consumers` (`namespace-worker-put-script-content.response.200.result.tail_consumers`; array of object, optional, nullable) — List of Workers that will consume logs from the attached Worker.
    - `service` (`namespace-worker-put-script-content.response.200.result.tail_consumers.service`; string, required) — Name of Worker that is to be the consumer.
      - example: `"my-log-consumer"`
    - `environment` (`namespace-worker-put-script-content.response.200.result.tail_consumers.environment`; string, optional) — Optional environment if the Worker utilizes one.
      - example: `"production"`
    - `namespace` (`namespace-worker-put-script-content.response.200.result.tail_consumers.namespace`; string, optional) — Optional dispatch namespace the script belongs to.
      - example: `"my-namespace"`
  - `usage_model` (`namespace-worker-put-script-content.response.200.result.usage_model`; string, optional) — Usage model for the Worker invocations.
    - one of `"standard"`, `"bundled"`, `"unbound"` · default: `"standard"` · example: `"standard"`

### 4XX

Put script content failure (Workers for Platforms).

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

- `errors` (`namespace-worker-put-script-content.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`namespace-worker-put-script-content.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`namespace-worker-put-script-content.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`namespace-worker-put-script-content.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-for-platforms/dispatch-namespaces/scripts/content/methods/update/index.md
