---
title: "Get Worker"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Worker

Path: API Reference › Workers

`GET /accounts/{account_id}/workers/workers/{worker_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/workers/{worker_id}`

Get details about a specific Worker.

Accepted token permissions (at least one required): `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Workers Metadata Read-Only`, `Individual Workers Admin`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Metadata Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getWorker.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `worker_id` (`getWorker.path.worker_id`; string, required) — Identifier for the Worker, which can be ID or name.

## Code samples

### cf CLI

```cf
cf workers get \
    --worker <worker>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/workers/$WORKER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const worker = await client.workers.beta.workers.get('worker_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(worker.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
worker = client.workers.beta.workers.get(
    worker_id="worker_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(worker.id)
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
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  worker, err := client.Workers.Beta.Workers.Get(
    context.TODO(),
    "worker_id",
    workers.BetaWorkerGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", worker.ID)
}

```

### Terraform

```terraform
resource "cloudflare_worker" "example_worker" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "my-worker"
  logpush = true
  observability = {
    enabled = true
    head_sampling_rate = 1
    issues = {
      enabled = true
    }
    logs = {
      destinations = ["string"]
      enabled = true
      head_sampling_rate = 1
      invocation_logs = true
      persist = true
    }
    redact_query_string = true
    traces = {
      destinations = ["string"]
      enabled = true
      head_sampling_rate = 1
      persist = true
      propagation_policy = "authenticated"
    }
  }
  previews_base_config = {
    cache_options = {
      enabled = true
      cross_version_cache = true
    }
    env = {
      MY_ENV_VAR = {
        type = "plain_text"
      }
    }
    limits = {
      cpu_ms = 50
      subrequests = 1000
    }
    logpush = true
    observability = {
      enabled = true
      head_sampling_rate = 1
      issues = {
        enabled = true
      }
      logs = {
        destinations = ["string"]
        enabled = true
        head_sampling_rate = 1
        invocation_logs = true
        persist = true
      }
      redact_query_string = true
      traces = {
        destinations = ["string"]
        enabled = true
        head_sampling_rate = 1
        persist = true
        propagation_policy = "authenticated"
      }
    }
    placement = {
      mode = "smart"
    }
    tail_consumers = [{
      name = "my-tail-consumer"
    }]
  }
  subdomain = {
    enabled = true
    previews_enabled = true
  }
  tags = ["my-team", "my-public-api"]
  tail_consumers = [{
    name = "my-tail-consumer"
  }]
}

# Import an existing cloudflare_worker:
# terraform import cloudflare_worker.example '<account_id>/<worker_id>'

data "cloudflare_worker" "example_worker" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  worker_id = "worker_id"
}
```

## Responses

### 200

Get Worker success.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_on": "2019-08-24T14:15:22Z",
    "deployed_on": "2019-08-24T14:15:22Z",
    "id": "e8f70fdbc8b1fb0b8ddb1af166186758",
    "logpush": false,
    "name": "my-worker",
    "observability": {
      "enabled": false,
      "head_sampling_rate": 1,
      "issues": {
        "enabled": false
      },
      "logs": {
        "destinations": [],
        "enabled": false,
        "head_sampling_rate": 1,
        "invocation_logs": true,
        "persist": true
      },
      "redact_query_string": false,
      "traces": {
        "destinations": [],
        "enabled": false,
        "head_sampling_rate": 1,
        "persist": true,
        "propagation_policy": "authenticated"
      }
    },
    "previews_base_config": {
      "cache_options": {
        "cross_version_cache": true,
        "enabled": true
      },
      "env": {
        "MY_ENV_VAR": {
          "text": "my_data",
          "type": "plain_text"
        }
      },
      "limits": {
        "cpu_ms": 50,
        "subrequests": 1000
      },
      "logpush": true,
      "observability": {
        "enabled": false,
        "head_sampling_rate": 1,
        "issues": {
          "enabled": false
        },
        "logs": {
          "destinations": [],
          "enabled": false,
          "head_sampling_rate": 1,
          "invocation_logs": true,
          "persist": true
        },
        "redact_query_string": false,
        "traces": {
          "destinations": [],
          "enabled": false,
          "head_sampling_rate": 1,
          "persist": true,
          "propagation_policy": "authenticated"
        }
      },
      "placement": {
        "mode": "smart"
      },
      "tail_consumers": [
        {
          "name": "my-tail-consumer"
        }
      ]
    },
    "references": {
      "dispatch_namespace_outbounds": [
        {
          "namespace_id": "e8f70fdbc8b1fb0b8ddb1af166186758",
          "namespace_name": "my-dispatch-namespace",
          "worker_id": "e8f70fdbc8b1fb0b8ddb1af166186758",
          "worker_name": "my-worker"
        }
      ],
      "domains": [
        {
          "certificate_id": "string",
          "hostname": "my-worker.example.com",
          "id": "e8f70fdbc8b1fb0b8ddb1af166186758",
          "zone_id": "e8f70fdbc8b1fb0b8ddb1af166186758",
          "zone_name": "example.com"
        }
      ],
      "durable_objects": [
        {
          "namespace_id": "e8f70fdbc8b1fb0b8ddb1af166186758",
          "namespace_name": "my-durable-object-namespace",
          "worker_id": "e8f70fdbc8b1fb0b8ddb1af166186758",
          "worker_name": "my-worker"
        }
      ],
      "queues": [
        {
          "queue_consumer_id": "e8f70fdbc8b1fb0b8ddb1af166186758",
          "queue_id": "e8f70fdbc8b1fb0b8ddb1af166186758",
          "queue_name": "my-queue"
        }
      ],
      "workers": [
        {
          "id": "e8f70fdbc8b1fb0b8ddb1af166186758",
          "name": "my-worker"
        }
      ]
    },
    "subdomain": {
      "enabled": false,
      "preview_url_suffix": "-my-worker.my-subdomain.workers.dev",
      "previews_enabled": true,
      "url": "https://my-worker.my-subdomain.workers.dev"
    },
    "tags": [
      "my-team",
      "my-public-api"
    ],
    "tail_consumers": [],
    "updated_on": "2019-08-24T14:15:22Z"
  }
}
```

- `errors` (`getWorker.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`getWorker.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`getWorker.response.200.errors.message`; string, required)
  - `documentation_url` (`getWorker.response.200.errors.documentation_url`; string, optional)
  - `source` (`getWorker.response.200.errors.source`; object, optional)
    - `pointer` (`getWorker.response.200.errors.source.pointer`; string, optional)
- `messages` (`getWorker.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`getWorker.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`getWorker.response.200.messages.message`; string, required)
  - `documentation_url` (`getWorker.response.200.messages.documentation_url`; string, optional)
  - `source` (`getWorker.response.200.messages.source`; object, optional)
    - `pointer` (`getWorker.response.200.messages.source.pointer`; string, optional)
- `success` (`getWorker.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`getWorker.response.200.result`; object, required)
  - `created_on` (`getWorker.response.200.result.created_on`; string, required) — When the Worker was created.
    - format: `date-time`
  - `id` (`getWorker.response.200.result.id`; string, required) — Immutable ID of the Worker.
    - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
  - `logpush` (`getWorker.response.200.result.logpush`; boolean, required) — Whether logpush is enabled for the Worker.
    - default: `false`
  - `name` (`getWorker.response.200.result.name`; string, required) — Name of the Worker.
    - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"my-worker"`
  - `observability` (`getWorker.response.200.result.observability`; object, required) — Observability settings for the Worker.
    - `enabled` (`getWorker.response.200.result.observability.enabled`; boolean, optional) — Whether observability is enabled for the Worker.
      - default: `false`
    - `head_sampling_rate` (`getWorker.response.200.result.observability.head_sampling_rate`; number, optional) — The sampling rate for observability. From 0 to 1 (1 = 100%, 0.1 = 10%).
      - default: `1` · example: `1`
    - `issues` (`getWorker.response.200.result.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Worker.
      - `enabled` (`getWorker.response.200.result.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Worker.
        - default: `false`
    - `logs` (`getWorker.response.200.result.observability.logs`; object, optional) — Log settings for the Worker.
      - `destinations` (`getWorker.response.200.result.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
        - default: `[]`
      - `enabled` (`getWorker.response.200.result.observability.logs.enabled`; boolean, optional) — Whether logs are enabled for the Worker.
        - default: `false`
      - `head_sampling_rate` (`getWorker.response.200.result.observability.logs.head_sampling_rate`; number, optional) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%).
        - default: `1` · example: `1`
      - `invocation_logs` (`getWorker.response.200.result.observability.logs.invocation_logs`; boolean, optional) — Whether [invocation logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#invocation-logs) are enabled for the Worker.
        - default: `true`
      - `persist` (`getWorker.response.200.result.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Worker.
        - default: `true`
    - `redact_query_string` (`getWorker.response.200.result.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
      - default: `false`
    - `traces` (`getWorker.response.200.result.observability.traces`; object, optional) — Trace settings for the Worker.
      - `destinations` (`getWorker.response.200.result.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
        - default: `[]`
      - `enabled` (`getWorker.response.200.result.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Worker.
        - default: `false`
      - `head_sampling_rate` (`getWorker.response.200.result.observability.traces.head_sampling_rate`; number, optional) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%).
        - default: `1` · example: `1`
      - `persist` (`getWorker.response.200.result.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Worker.
        - default: `true`
      - `propagation_policy` (`getWorker.response.200.result.observability.traces.propagation_policy`; string, optional, nullable) — Controls how inbound trace context (traceparent/tracestate) headers on incoming requests are handled. "authenticated" honors inbound trace context only when accompanied by a valid trace auth token. "accept" unconditionally accepts inbound trace context. Requires the trace propagation feature to be enabled. Returns null when the trace propagation feature is not enabled for the account.
        - one of `"authenticated"`, `"accept"`, `null`
  - `references` (`getWorker.response.200.result.references`; object, required) — Other resources that reference the Worker and depend on it existing.
    - `dispatch_namespace_outbounds` (`getWorker.response.200.result.references.dispatch_namespace_outbounds`; array of object, required) — Other Workers that reference the Worker as an outbound for a dispatch namespace.
      - `namespace_id` (`getWorker.response.200.result.references.dispatch_namespace_outbounds.namespace_id`; string, required) — ID of the dispatch namespace.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `namespace_name` (`getWorker.response.200.result.references.dispatch_namespace_outbounds.namespace_name`; string, required) — Name of the dispatch namespace.
        - example: `"my-dispatch-namespace"`
      - `worker_id` (`getWorker.response.200.result.references.dispatch_namespace_outbounds.worker_id`; string, required) — ID of the Worker using the dispatch namespace.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `worker_name` (`getWorker.response.200.result.references.dispatch_namespace_outbounds.worker_name`; string, required) — Name of the Worker using the dispatch namespace.
        - example: `"my-worker"`
    - `domains` (`getWorker.response.200.result.references.domains`; array of object, required) — Custom domains connected to the Worker.
      - `certificate_id` (`getWorker.response.200.result.references.domains.certificate_id`; string, required) — ID of the TLS certificate issued for the custom domain.
      - `hostname` (`getWorker.response.200.result.references.domains.hostname`; string, required) — Full hostname of the custom domain, including the zone name.
        - example: `"my-worker.example.com"`
      - `id` (`getWorker.response.200.result.references.domains.id`; string, required) — ID of the custom domain.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `zone_id` (`getWorker.response.200.result.references.domains.zone_id`; string, required) — ID of the zone.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `zone_name` (`getWorker.response.200.result.references.domains.zone_name`; string, required) — Name of the zone.
        - example: `"example.com"`
    - `durable_objects` (`getWorker.response.200.result.references.durable_objects`; array of object, required) — Other Workers that reference Durable Object classes implemented by the Worker.
      - `namespace_id` (`getWorker.response.200.result.references.durable_objects.namespace_id`; string, required) — ID of the Durable Object namespace being used.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `namespace_name` (`getWorker.response.200.result.references.durable_objects.namespace_name`; string, required) — Name of the Durable Object namespace being used.
        - example: `"my-durable-object-namespace"`
      - `worker_id` (`getWorker.response.200.result.references.durable_objects.worker_id`; string, required) — ID of the Worker using the Durable Object implementation.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `worker_name` (`getWorker.response.200.result.references.durable_objects.worker_name`; string, required) — Name of the Worker using the Durable Object implementation.
        - example: `"my-worker"`
    - `queues` (`getWorker.response.200.result.references.queues`; array of object, required) — Queues that send messages to the Worker.
      - `queue_consumer_id` (`getWorker.response.200.result.references.queues.queue_consumer_id`; string, required) — ID of the queue consumer configuration.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `queue_id` (`getWorker.response.200.result.references.queues.queue_id`; string, required) — ID of the queue.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `queue_name` (`getWorker.response.200.result.references.queues.queue_name`; string, required) — Name of the queue.
        - example: `"my-queue"`
    - `workers` (`getWorker.response.200.result.references.workers`; array of object, required) — Other Workers that reference the Worker using [service bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/service-bindings/).
      - `id` (`getWorker.response.200.result.references.workers.id`; string, required) — ID of the referencing Worker.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `name` (`getWorker.response.200.result.references.workers.name`; string, required) — Name of the referencing Worker.
        - example: `"my-worker"`
  - `subdomain` (`getWorker.response.200.result.subdomain`; object, required) — Subdomain settings for the Worker.
    - `enabled` (`getWorker.response.200.result.subdomain.enabled`; boolean, optional) — Whether the *.workers.dev subdomain is enabled for the Worker.
      - default: `false`
    - `preview_url_suffix` (`getWorker.response.200.result.subdomain.preview_url_suffix`; string, optional) — Prepend a version or preview prefix to this host suffix to form the *.workers.dev [preview URL](https://developers.cloudflare.com/workers/configuration/previews/) the Worker would serve on once previews are enabled, e.g. `https://<prefix>-my-worker.my-subdomain.workers.dev`. Present whenever the account owns a workers.dev subdomain, regardless of whether `previews_enabled` is true, so presence does not imply preview URLs are currently live. Absent only when the account owns no workers.dev subdomain.
      - example: `"-my-worker.my-subdomain.workers.dev"`
    - `previews_enabled` (`getWorker.response.200.result.subdomain.previews_enabled`; boolean, optional) — Whether [preview URLs](https://developers.cloudflare.com/workers/configuration/previews/) are enabled for the Worker.
    - `url` (`getWorker.response.200.result.subdomain.url`; string, optional) — The address the Worker would serve on once its *.workers.dev subdomain is enabled. Present whenever the account owns a workers.dev subdomain, regardless of whether `enabled` is true, so presence does not imply the Worker is currently live at this URL. Absent only when the account owns no workers.dev subdomain.
      - format: `uri` · example: `"https://my-worker.my-subdomain.workers.dev"`
  - `tags` (`getWorker.response.200.result.tags`; array of string, required) — Tags associated with the Worker.
    - maxLength: `1024` · pattern: `^[^,&]*$` · default: `[]` · example: `["my-team","my-public-api"]`
  - `tail_consumers` (`getWorker.response.200.result.tail_consumers`; array of object, required) — Other Workers that should consume logs from the Worker.
    - default: `[]`
    - `name` (`getWorker.response.200.result.tail_consumers.name`; string, required) — Name of the consumer Worker.
      - example: `"my-tail-consumer"`
  - `updated_on` (`getWorker.response.200.result.updated_on`; string, required) — When the Worker was most recently updated.
    - format: `date-time`
  - `deployed_on` (`getWorker.response.200.result.deployed_on`; string, optional, nullable) — When the Worker's most recent deployment was created. `null` if the Worker has never been deployed.
    - format: `date-time`
  - `previews_base_config` (`getWorker.response.200.result.previews_base_config`; object, optional) — Template configuration used when creating new Previews for this Worker.
    - `cache_options` (`getWorker.response.200.result.previews_base_config.cache_options`; object, optional) — Cache options used when creating new Previews.
      - `enabled` (`getWorker.response.200.result.previews_base_config.cache_options.enabled`; boolean, required) — Whether caching is enabled for this Worker.
        - default: `false` · example: `true`
      - `cross_version_cache` (`getWorker.response.200.result.previews_base_config.cache_options.cross_version_cache`; boolean, optional) — Whether cached responses are shared across Worker version uploads. This is independent of `enabled`. It can stay true while caching is off, so the preference survives turning caching off and back on.
        - default: `false` · example: `true`
    - `env` (`getWorker.response.200.result.previews_base_config.env`; map of object, optional) — Bindings used when creating new Previews, keyed by binding name.
      - example: `{"MY_ENV_VAR":{"text":"my_data","type":"plain_text"}}`
    - `limits` (`getWorker.response.200.result.previews_base_config.limits`; object, optional) — Resource limits enforced at runtime for newly created Previews.
      - `cpu_ms` (`getWorker.response.200.result.previews_base_config.limits.cpu_ms`; integer, optional) — The amount of CPU time this Worker can use in milliseconds.
        - example: `50`
      - `subrequests` (`getWorker.response.200.result.previews_base_config.limits.subrequests`; integer, optional) — The number of subrequests this Worker can make per request.
        - example: `1000`
    - `logpush` (`getWorker.response.200.result.previews_base_config.logpush`; boolean, optional) — Whether logpush is enabled when creating new Previews.
    - `observability` (`getWorker.response.200.result.previews_base_config.observability`; object, optional) — Observability settings used when creating new Previews.
      - `enabled` (`getWorker.response.200.result.previews_base_config.observability.enabled`; boolean, optional) — Whether observability is enabled for the Worker.
        - default: `false`
      - `head_sampling_rate` (`getWorker.response.200.result.previews_base_config.observability.head_sampling_rate`; number, optional) — The sampling rate for observability. From 0 to 1 (1 = 100%, 0.1 = 10%).
        - default: `1` · example: `1`
      - `issues` (`getWorker.response.200.result.previews_base_config.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Worker.
        - `enabled` (`getWorker.response.200.result.previews_base_config.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Worker.
          - default: `false`
      - `logs` (`getWorker.response.200.result.previews_base_config.observability.logs`; object, optional) — Log settings for the Worker.
        - `destinations` (`getWorker.response.200.result.previews_base_config.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
          - default: `[]`
        - `enabled` (`getWorker.response.200.result.previews_base_config.observability.logs.enabled`; boolean, optional) — Whether logs are enabled for the Worker.
          - default: `false`
        - `head_sampling_rate` (`getWorker.response.200.result.previews_base_config.observability.logs.head_sampling_rate`; number, optional) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%).
          - default: `1` · example: `1`
        - `invocation_logs` (`getWorker.response.200.result.previews_base_config.observability.logs.invocation_logs`; boolean, optional) — Whether [invocation logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#invocation-logs) are enabled for the Worker.
          - default: `true`
        - `persist` (`getWorker.response.200.result.previews_base_config.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Worker.
          - default: `true`
      - `redact_query_string` (`getWorker.response.200.result.previews_base_config.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
        - default: `false`
      - `traces` (`getWorker.response.200.result.previews_base_config.observability.traces`; object, optional) — Trace settings for the Worker.
        - `destinations` (`getWorker.response.200.result.previews_base_config.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
          - default: `[]`
        - `enabled` (`getWorker.response.200.result.previews_base_config.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Worker.
          - default: `false`
        - `head_sampling_rate` (`getWorker.response.200.result.previews_base_config.observability.traces.head_sampling_rate`; number, optional) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%).
          - default: `1` · example: `1`
        - `persist` (`getWorker.response.200.result.previews_base_config.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Worker.
          - default: `true`
        - `propagation_policy` (`getWorker.response.200.result.previews_base_config.observability.traces.propagation_policy`; string, optional, nullable) — Controls how inbound trace context (traceparent/tracestate) headers on incoming requests are handled. "authenticated" honors inbound trace context only when accompanied by a valid trace auth token. "accept" unconditionally accepts inbound trace context. Requires the trace propagation feature to be enabled. Returns null when the trace propagation feature is not enabled for the account.
          - one of `"authenticated"`, `"accept"`, `null`
    - `placement` (`getWorker.response.200.result.previews_base_config.placement`; one of, optional) — Placement configuration used when creating new Previews.
      - one of the following:
        - `object`
          - `mode` (`getWorker.response.200.result.previews_base_config.placement.1.mode`; string, required) — Enables [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
            - one of `"smart"`
        - `object`
          - `region` (`getWorker.response.200.result.previews_base_config.placement.2.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
            - example: `"aws:us-east-1"`
        - `object`
          - `hostname` (`getWorker.response.200.result.previews_base_config.placement.3.hostname`; string, required) — HTTP hostname for targeted placement.
            - example: `"api.example.com"`
        - `object`
          - `host` (`getWorker.response.200.result.previews_base_config.placement.4.host`; string, required) — TCP host and port for targeted placement.
            - example: `"db.example.com:5432"`
        - `object`
          - `mode` (`getWorker.response.200.result.previews_base_config.placement.5.mode`; string, required) — Targeted placement mode.
            - one of `"targeted"`
          - `region` (`getWorker.response.200.result.previews_base_config.placement.5.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
            - example: `"aws:us-east-1"`
        - `object`
          - `hostname` (`getWorker.response.200.result.previews_base_config.placement.6.hostname`; string, required) — HTTP hostname for targeted placement.
            - example: `"api.example.com"`
          - `mode` (`getWorker.response.200.result.previews_base_config.placement.6.mode`; string, required) — Targeted placement mode.
            - one of `"targeted"`
        - `object`
          - `host` (`getWorker.response.200.result.previews_base_config.placement.7.host`; string, required) — TCP host and port for targeted placement.
            - example: `"db.example.com:5432"`
          - `mode` (`getWorker.response.200.result.previews_base_config.placement.7.mode`; string, required) — Targeted placement mode.
            - one of `"targeted"`
        - `object`
          - `mode` (`getWorker.response.200.result.previews_base_config.placement.8.mode`; string, required) — Targeted placement mode.
            - one of `"targeted"`
          - `target` (`getWorker.response.200.result.previews_base_config.placement.8.target`; array of workers\_placement\_target, required) — Array of placement targets (currently limited to single target).
            - one of the following:
              - `object`
                - `region` (`getWorker.response.200.result.previews_base_config.placement.8.target.1.region`; string, required) — Cloud region in format 'provider:region'.
                  - example: `"aws:us-east-1"`
              - `object`
                - `hostname` (`getWorker.response.200.result.previews_base_config.placement.8.target.2.hostname`; string, required) — HTTP hostname for targeted placement.
                  - example: `"api.example.com"`
              - `object`
                - `host` (`getWorker.response.200.result.previews_base_config.placement.8.target.3.host`; string, required) — TCP host:port for targeted placement.
                  - example: `"db.example.com:5432"`
    - `tail_consumers` (`getWorker.response.200.result.previews_base_config.tail_consumers`; array of object, optional) — Other Workers that should consume logs from newly created Previews.
      - `name` (`getWorker.response.200.result.previews_base_config.tail_consumers.name`; string, required) — Name of the consumer Worker.
        - example: `"my-tail-consumer"`

### 400

Bad Request - Missing or invalid parameters.

#### Example

```json
{
  "errors": [
    {
      "code": 10003,
      "message": "string"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`getWorker.response.400.errors`; array\<one of\>, required)
  - one of the following:
    - `workers_ErrorMissingParam` (`10003`)
      - `code` (`workers_ErrorMissingParam.code`; integer, required) — Code indicating that a required URL parameter is missing.
        - one of `10003`
      - `message` (`workers_ErrorMissingParam.message`; string, required) — Message explaining which required parameter is missing and suggesting to check the URL.
  - discriminator: `code`
- `messages` (`getWorker.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`getWorker.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`getWorker.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 404

Not Found - Worker does not exist.

#### Example

```json
{
  "errors": [
    {
      "code": 10007,
      "message": "string"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`getWorker.response.404.errors`; array of object, required)
  - `code` (`getWorker.response.404.errors.code`; integer, required) — Code indicating that the Worker does not exist.
    - one of `10007`
  - `message` (`getWorker.response.404.errors.message`; string, required) — Message explaining that the Worker was not found.
- `messages` (`getWorker.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`getWorker.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`getWorker.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 500

Internal Server Error - An unexpected server error occurred.

#### Example

```json
{
  "errors": [
    {
      "code": 10002,
      "message": "string"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`getWorker.response.500.errors`; array of object, required)
  - `code` (`getWorker.response.500.errors.code`; integer, required) — Code indicating that an unknown internal server error has occurred.
    - one of `10002`
  - `message` (`getWorker.response.500.errors.message`; string, required) — Message explaining that an unknown error occurred and providing guidance for reporting the issue.
- `messages` (`getWorker.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`getWorker.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`getWorker.response.500.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/methods/get/index.md
