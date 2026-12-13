---
title: "Edit Worker"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit Worker

Path: API Reference › Workers

`PATCH /accounts/{account_id}/workers/workers/{worker_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/workers/{worker_id}`

Perform a partial update on a Worker, where omitted properties are left unchanged from their current values.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Editor`, `Individual Workers Admin`, `Individual Workers Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`editWorker.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `worker_id` (`editWorker.path.worker_id`; string, required) — Identifier for the Worker, which can be ID or name.

## Request body (application/json)

_Required._

Worker partial update parameters.

- `logpush` (`editWorker.logpush`; boolean, required) — Whether logpush is enabled for the Worker.
  - default: `false`
- `name` (`editWorker.name`; string, required) — Name of the Worker.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"my-worker"`
- `observability` (`editWorker.observability`; object, required) — Observability settings for the Worker.
  - `enabled` (`editWorker.observability.enabled`; boolean, optional) — Whether observability is enabled for the Worker.
    - default: `false`
  - `head_sampling_rate` (`editWorker.observability.head_sampling_rate`; number, optional) — The sampling rate for observability. From 0 to 1 (1 = 100%, 0.1 = 10%).
    - default: `1` · example: `1`
  - `issues` (`editWorker.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Worker.
    - `enabled` (`editWorker.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Worker.
      - default: `false`
  - `logs` (`editWorker.observability.logs`; object, optional) — Log settings for the Worker.
    - `destinations` (`editWorker.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
      - default: `[]`
    - `enabled` (`editWorker.observability.logs.enabled`; boolean, optional) — Whether logs are enabled for the Worker.
      - default: `false`
    - `head_sampling_rate` (`editWorker.observability.logs.head_sampling_rate`; number, optional) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%).
      - default: `1` · example: `1`
    - `invocation_logs` (`editWorker.observability.logs.invocation_logs`; boolean, optional) — Whether [invocation logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#invocation-logs) are enabled for the Worker.
      - default: `true`
    - `persist` (`editWorker.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Worker.
      - default: `true`
  - `redact_query_string` (`editWorker.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
    - default: `false`
  - `traces` (`editWorker.observability.traces`; object, optional) — Trace settings for the Worker.
    - `destinations` (`editWorker.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
      - default: `[]`
    - `enabled` (`editWorker.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Worker.
      - default: `false`
    - `head_sampling_rate` (`editWorker.observability.traces.head_sampling_rate`; number, optional) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%).
      - default: `1` · example: `1`
    - `persist` (`editWorker.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Worker.
      - default: `true`
    - `propagation_policy` (`editWorker.observability.traces.propagation_policy`; string, optional, nullable) — Controls how inbound trace context (traceparent/tracestate) headers on incoming requests are handled. "authenticated" honors inbound trace context only when accompanied by a valid trace auth token. "accept" unconditionally accepts inbound trace context. Requires the trace propagation feature to be enabled. Returns null when the trace propagation feature is not enabled for the account.
      - one of `"authenticated"`, `"accept"`, `null`
- `subdomain` (`editWorker.subdomain`; object, required) — Subdomain settings for the Worker.
  - `enabled` (`editWorker.subdomain.enabled`; boolean, optional) — Whether the *.workers.dev subdomain is enabled for the Worker.
    - default: `false`
  - `previews_enabled` (`editWorker.subdomain.previews_enabled`; boolean, optional) — Whether [preview URLs](https://developers.cloudflare.com/workers/configuration/previews/) are enabled for the Worker.
- `tags` (`editWorker.tags`; array of string, required) — Tags associated with the Worker.
  - maxLength: `1024` · pattern: `^[^,&]*$` · default: `[]` · example: `["my-team","my-public-api"]`
- `tail_consumers` (`editWorker.tail_consumers`; array of object, required) — Other Workers that should consume logs from the Worker.
  - default: `[]`
  - `name` (`editWorker.tail_consumers.name`; string, required) — Name of the consumer Worker.
    - example: `"my-tail-consumer"`
- `previews_base_config` (`editWorker.previews_base_config`; object, optional) — Template configuration used when creating new Previews for this Worker.
  - `cache_options` (`editWorker.previews_base_config.cache_options`; object, optional) — Cache options used when creating new Previews.
    - `enabled` (`editWorker.previews_base_config.cache_options.enabled`; boolean, required) — Whether caching is enabled for this Worker.
      - default: `false` · example: `true`
    - `cross_version_cache` (`editWorker.previews_base_config.cache_options.cross_version_cache`; boolean, optional) — Whether cached responses are shared across Worker version uploads. This is independent of `enabled`. It can stay true while caching is off, so the preference survives turning caching off and back on.
      - default: `false` · example: `true`
  - `env` (`editWorker.previews_base_config.env`; map of object, optional) — Bindings used when creating new Previews, keyed by binding name.
    - example: `{"MY_ENV_VAR":{"text":"my_data","type":"plain_text"}}`
  - `limits` (`editWorker.previews_base_config.limits`; object, optional) — Resource limits enforced at runtime for newly created Previews.
    - `cpu_ms` (`editWorker.previews_base_config.limits.cpu_ms`; integer, optional) — The amount of CPU time this Worker can use in milliseconds.
      - example: `50`
    - `subrequests` (`editWorker.previews_base_config.limits.subrequests`; integer, optional) — The number of subrequests this Worker can make per request.
      - example: `1000`
  - `logpush` (`editWorker.previews_base_config.logpush`; boolean, optional) — Whether logpush is enabled when creating new Previews.
  - `observability` (`editWorker.previews_base_config.observability`; object, optional) — Observability settings used when creating new Previews.
    - `enabled` (`editWorker.previews_base_config.observability.enabled`; boolean, optional) — Whether observability is enabled for the Worker.
      - default: `false`
    - `head_sampling_rate` (`editWorker.previews_base_config.observability.head_sampling_rate`; number, optional) — The sampling rate for observability. From 0 to 1 (1 = 100%, 0.1 = 10%).
      - default: `1` · example: `1`
    - `issues` (`editWorker.previews_base_config.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Worker.
      - `enabled` (`editWorker.previews_base_config.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Worker.
        - default: `false`
    - `logs` (`editWorker.previews_base_config.observability.logs`; object, optional) — Log settings for the Worker.
      - `destinations` (`editWorker.previews_base_config.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
        - default: `[]`
      - `enabled` (`editWorker.previews_base_config.observability.logs.enabled`; boolean, optional) — Whether logs are enabled for the Worker.
        - default: `false`
      - `head_sampling_rate` (`editWorker.previews_base_config.observability.logs.head_sampling_rate`; number, optional) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%).
        - default: `1` · example: `1`
      - `invocation_logs` (`editWorker.previews_base_config.observability.logs.invocation_logs`; boolean, optional) — Whether [invocation logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#invocation-logs) are enabled for the Worker.
        - default: `true`
      - `persist` (`editWorker.previews_base_config.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Worker.
        - default: `true`
    - `redact_query_string` (`editWorker.previews_base_config.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
      - default: `false`
    - `traces` (`editWorker.previews_base_config.observability.traces`; object, optional) — Trace settings for the Worker.
      - `destinations` (`editWorker.previews_base_config.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
        - default: `[]`
      - `enabled` (`editWorker.previews_base_config.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Worker.
        - default: `false`
      - `head_sampling_rate` (`editWorker.previews_base_config.observability.traces.head_sampling_rate`; number, optional) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%).
        - default: `1` · example: `1`
      - `persist` (`editWorker.previews_base_config.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Worker.
        - default: `true`
      - `propagation_policy` (`editWorker.previews_base_config.observability.traces.propagation_policy`; string, optional, nullable) — Controls how inbound trace context (traceparent/tracestate) headers on incoming requests are handled. "authenticated" honors inbound trace context only when accompanied by a valid trace auth token. "accept" unconditionally accepts inbound trace context. Requires the trace propagation feature to be enabled. Returns null when the trace propagation feature is not enabled for the account.
        - one of `"authenticated"`, `"accept"`, `null`
  - `placement` (`editWorker.previews_base_config.placement`; one of, optional) — Placement configuration used when creating new Previews.
    - one of the following:
      - `object`
        - `mode` (`editWorker.previews_base_config.placement.1.mode`; string, required) — Enables [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
          - one of `"smart"`
      - `object`
        - `region` (`editWorker.previews_base_config.placement.2.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
          - example: `"aws:us-east-1"`
      - `object`
        - `hostname` (`editWorker.previews_base_config.placement.3.hostname`; string, required) — HTTP hostname for targeted placement.
          - example: `"api.example.com"`
      - `object`
        - `host` (`editWorker.previews_base_config.placement.4.host`; string, required) — TCP host and port for targeted placement.
          - example: `"db.example.com:5432"`
      - `object`
        - `mode` (`editWorker.previews_base_config.placement.5.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
        - `region` (`editWorker.previews_base_config.placement.5.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
          - example: `"aws:us-east-1"`
      - `object`
        - `hostname` (`editWorker.previews_base_config.placement.6.hostname`; string, required) — HTTP hostname for targeted placement.
          - example: `"api.example.com"`
        - `mode` (`editWorker.previews_base_config.placement.6.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
      - `object`
        - `host` (`editWorker.previews_base_config.placement.7.host`; string, required) — TCP host and port for targeted placement.
          - example: `"db.example.com:5432"`
        - `mode` (`editWorker.previews_base_config.placement.7.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
      - `object`
        - `mode` (`editWorker.previews_base_config.placement.8.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
        - `target` (`editWorker.previews_base_config.placement.8.target`; array of workers\_placement\_target, required) — Array of placement targets (currently limited to single target).
          - one of the following:
            - `object`
              - `region` (`editWorker.previews_base_config.placement.8.target.1.region`; string, required) — Cloud region in format 'provider:region'.
                - example: `"aws:us-east-1"`
            - `object`
              - `hostname` (`editWorker.previews_base_config.placement.8.target.2.hostname`; string, required) — HTTP hostname for targeted placement.
                - example: `"api.example.com"`
            - `object`
              - `host` (`editWorker.previews_base_config.placement.8.target.3.host`; string, required) — TCP host:port for targeted placement.
                - example: `"db.example.com:5432"`
  - `tail_consumers` (`editWorker.previews_base_config.tail_consumers`; array of object, optional) — Other Workers that should consume logs from newly created Previews.
    - `name` (`editWorker.previews_base_config.tail_consumers.name`; string, required) — Name of the consumer Worker.
      - example: `"my-tail-consumer"`

## Example request

```json
{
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
  "subdomain": {
    "enabled": false,
    "previews_enabled": true
  },
  "tags": [
    "my-team",
    "my-public-api"
  ],
  "tail_consumers": []
}
```

## Request body (application/merge-patch+json)

- `logpush` (`editWorker.application-merge-patch-json.logpush`; boolean, required) — Whether logpush is enabled for the Worker.
  - default: `false`
- `name` (`editWorker.application-merge-patch-json.name`; string, required) — Name of the Worker.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"my-worker"`
- `observability` (`editWorker.application-merge-patch-json.observability`; object, required) — Observability settings for the Worker.
  - `enabled` (`editWorker.application-merge-patch-json.observability.enabled`; boolean, optional) — Whether observability is enabled for the Worker.
    - default: `false`
  - `head_sampling_rate` (`editWorker.application-merge-patch-json.observability.head_sampling_rate`; number, optional) — The sampling rate for observability. From 0 to 1 (1 = 100%, 0.1 = 10%).
    - default: `1` · example: `1`
  - `issues` (`editWorker.application-merge-patch-json.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Worker.
    - `enabled` (`editWorker.application-merge-patch-json.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Worker.
      - default: `false`
  - `logs` (`editWorker.application-merge-patch-json.observability.logs`; object, optional) — Log settings for the Worker.
    - `destinations` (`editWorker.application-merge-patch-json.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
      - default: `[]`
    - `enabled` (`editWorker.application-merge-patch-json.observability.logs.enabled`; boolean, optional) — Whether logs are enabled for the Worker.
      - default: `false`
    - `head_sampling_rate` (`editWorker.application-merge-patch-json.observability.logs.head_sampling_rate`; number, optional) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%).
      - default: `1` · example: `1`
    - `invocation_logs` (`editWorker.application-merge-patch-json.observability.logs.invocation_logs`; boolean, optional) — Whether [invocation logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#invocation-logs) are enabled for the Worker.
      - default: `true`
    - `persist` (`editWorker.application-merge-patch-json.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Worker.
      - default: `true`
  - `redact_query_string` (`editWorker.application-merge-patch-json.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
    - default: `false`
  - `traces` (`editWorker.application-merge-patch-json.observability.traces`; object, optional) — Trace settings for the Worker.
    - `destinations` (`editWorker.application-merge-patch-json.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
      - default: `[]`
    - `enabled` (`editWorker.application-merge-patch-json.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Worker.
      - default: `false`
    - `head_sampling_rate` (`editWorker.application-merge-patch-json.observability.traces.head_sampling_rate`; number, optional) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%).
      - default: `1` · example: `1`
    - `persist` (`editWorker.application-merge-patch-json.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Worker.
      - default: `true`
    - `propagation_policy` (`editWorker.application-merge-patch-json.observability.traces.propagation_policy`; string, optional, nullable) — Controls how inbound trace context (traceparent/tracestate) headers on incoming requests are handled. "authenticated" honors inbound trace context only when accompanied by a valid trace auth token. "accept" unconditionally accepts inbound trace context. Requires the trace propagation feature to be enabled. Returns null when the trace propagation feature is not enabled for the account.
      - one of `"authenticated"`, `"accept"`, `null`
- `subdomain` (`editWorker.application-merge-patch-json.subdomain`; object, required) — Subdomain settings for the Worker.
  - `enabled` (`editWorker.application-merge-patch-json.subdomain.enabled`; boolean, optional) — Whether the *.workers.dev subdomain is enabled for the Worker.
    - default: `false`
  - `previews_enabled` (`editWorker.application-merge-patch-json.subdomain.previews_enabled`; boolean, optional) — Whether [preview URLs](https://developers.cloudflare.com/workers/configuration/previews/) are enabled for the Worker.
- `tags` (`editWorker.application-merge-patch-json.tags`; array of string, required) — Tags associated with the Worker.
  - maxLength: `1024` · pattern: `^[^,&]*$` · default: `[]` · example: `["my-team","my-public-api"]`
- `tail_consumers` (`editWorker.application-merge-patch-json.tail_consumers`; array of object, required) — Other Workers that should consume logs from the Worker.
  - default: `[]`
  - `name` (`editWorker.application-merge-patch-json.tail_consumers.name`; string, required) — Name of the consumer Worker.
    - example: `"my-tail-consumer"`
- `previews_base_config` (`editWorker.application-merge-patch-json.previews_base_config`; object, optional) — Template configuration used when creating new Previews for this Worker.
  - `cache_options` (`editWorker.application-merge-patch-json.previews_base_config.cache_options`; object, optional) — Cache options used when creating new Previews.
    - `enabled` (`editWorker.application-merge-patch-json.previews_base_config.cache_options.enabled`; boolean, required) — Whether caching is enabled for this Worker.
      - default: `false` · example: `true`
    - `cross_version_cache` (`editWorker.application-merge-patch-json.previews_base_config.cache_options.cross_version_cache`; boolean, optional) — Whether cached responses are shared across Worker version uploads. This is independent of `enabled`. It can stay true while caching is off, so the preference survives turning caching off and back on.
      - default: `false` · example: `true`
  - `env` (`editWorker.application-merge-patch-json.previews_base_config.env`; map of object, optional) — Bindings used when creating new Previews, keyed by binding name.
    - example: `{"MY_ENV_VAR":{"text":"my_data","type":"plain_text"}}`
  - `limits` (`editWorker.application-merge-patch-json.previews_base_config.limits`; object, optional) — Resource limits enforced at runtime for newly created Previews.
    - `cpu_ms` (`editWorker.application-merge-patch-json.previews_base_config.limits.cpu_ms`; integer, optional) — The amount of CPU time this Worker can use in milliseconds.
      - example: `50`
    - `subrequests` (`editWorker.application-merge-patch-json.previews_base_config.limits.subrequests`; integer, optional) — The number of subrequests this Worker can make per request.
      - example: `1000`
  - `logpush` (`editWorker.application-merge-patch-json.previews_base_config.logpush`; boolean, optional) — Whether logpush is enabled when creating new Previews.
  - `observability` (`editWorker.application-merge-patch-json.previews_base_config.observability`; object, optional) — Observability settings used when creating new Previews.
    - `enabled` (`editWorker.application-merge-patch-json.previews_base_config.observability.enabled`; boolean, optional) — Whether observability is enabled for the Worker.
      - default: `false`
    - `head_sampling_rate` (`editWorker.application-merge-patch-json.previews_base_config.observability.head_sampling_rate`; number, optional) — The sampling rate for observability. From 0 to 1 (1 = 100%, 0.1 = 10%).
      - default: `1` · example: `1`
    - `issues` (`editWorker.application-merge-patch-json.previews_base_config.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Worker.
      - `enabled` (`editWorker.application-merge-patch-json.previews_base_config.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Worker.
        - default: `false`
    - `logs` (`editWorker.application-merge-patch-json.previews_base_config.observability.logs`; object, optional) — Log settings for the Worker.
      - `destinations` (`editWorker.application-merge-patch-json.previews_base_config.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
        - default: `[]`
      - `enabled` (`editWorker.application-merge-patch-json.previews_base_config.observability.logs.enabled`; boolean, optional) — Whether logs are enabled for the Worker.
        - default: `false`
      - `head_sampling_rate` (`editWorker.application-merge-patch-json.previews_base_config.observability.logs.head_sampling_rate`; number, optional) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%).
        - default: `1` · example: `1`
      - `invocation_logs` (`editWorker.application-merge-patch-json.previews_base_config.observability.logs.invocation_logs`; boolean, optional) — Whether [invocation logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#invocation-logs) are enabled for the Worker.
        - default: `true`
      - `persist` (`editWorker.application-merge-patch-json.previews_base_config.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Worker.
        - default: `true`
    - `redact_query_string` (`editWorker.application-merge-patch-json.previews_base_config.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
      - default: `false`
    - `traces` (`editWorker.application-merge-patch-json.previews_base_config.observability.traces`; object, optional) — Trace settings for the Worker.
      - `destinations` (`editWorker.application-merge-patch-json.previews_base_config.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
        - default: `[]`
      - `enabled` (`editWorker.application-merge-patch-json.previews_base_config.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Worker.
        - default: `false`
      - `head_sampling_rate` (`editWorker.application-merge-patch-json.previews_base_config.observability.traces.head_sampling_rate`; number, optional) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%).
        - default: `1` · example: `1`
      - `persist` (`editWorker.application-merge-patch-json.previews_base_config.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Worker.
        - default: `true`
      - `propagation_policy` (`editWorker.application-merge-patch-json.previews_base_config.observability.traces.propagation_policy`; string, optional, nullable) — Controls how inbound trace context (traceparent/tracestate) headers on incoming requests are handled. "authenticated" honors inbound trace context only when accompanied by a valid trace auth token. "accept" unconditionally accepts inbound trace context. Requires the trace propagation feature to be enabled. Returns null when the trace propagation feature is not enabled for the account.
        - one of `"authenticated"`, `"accept"`, `null`
  - `placement` (`editWorker.application-merge-patch-json.previews_base_config.placement`; one of, optional) — Placement configuration used when creating new Previews.
    - one of the following:
      - `object`
        - `mode` (`editWorker.application-merge-patch-json.previews_base_config.placement.1.mode`; string, required) — Enables [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
          - one of `"smart"`
      - `object`
        - `region` (`editWorker.application-merge-patch-json.previews_base_config.placement.2.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
          - example: `"aws:us-east-1"`
      - `object`
        - `hostname` (`editWorker.application-merge-patch-json.previews_base_config.placement.3.hostname`; string, required) — HTTP hostname for targeted placement.
          - example: `"api.example.com"`
      - `object`
        - `host` (`editWorker.application-merge-patch-json.previews_base_config.placement.4.host`; string, required) — TCP host and port for targeted placement.
          - example: `"db.example.com:5432"`
      - `object`
        - `mode` (`editWorker.application-merge-patch-json.previews_base_config.placement.5.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
        - `region` (`editWorker.application-merge-patch-json.previews_base_config.placement.5.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
          - example: `"aws:us-east-1"`
      - `object`
        - `hostname` (`editWorker.application-merge-patch-json.previews_base_config.placement.6.hostname`; string, required) — HTTP hostname for targeted placement.
          - example: `"api.example.com"`
        - `mode` (`editWorker.application-merge-patch-json.previews_base_config.placement.6.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
      - `object`
        - `host` (`editWorker.application-merge-patch-json.previews_base_config.placement.7.host`; string, required) — TCP host and port for targeted placement.
          - example: `"db.example.com:5432"`
        - `mode` (`editWorker.application-merge-patch-json.previews_base_config.placement.7.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
      - `object`
        - `mode` (`editWorker.application-merge-patch-json.previews_base_config.placement.8.mode`; string, required) — Targeted placement mode.
          - one of `"targeted"`
        - `target` (`editWorker.application-merge-patch-json.previews_base_config.placement.8.target`; array of workers\_placement\_target, required) — Array of placement targets (currently limited to single target).
          - one of the following:
            - `object`
              - `region` (`editWorker.application-merge-patch-json.previews_base_config.placement.8.target.1.region`; string, required) — Cloud region in format 'provider:region'.
                - example: `"aws:us-east-1"`
            - `object`
              - `hostname` (`editWorker.application-merge-patch-json.previews_base_config.placement.8.target.2.hostname`; string, required) — HTTP hostname for targeted placement.
                - example: `"api.example.com"`
            - `object`
              - `host` (`editWorker.application-merge-patch-json.previews_base_config.placement.8.target.3.host`; string, required) — TCP host:port for targeted placement.
                - example: `"db.example.com:5432"`
  - `tail_consumers` (`editWorker.application-merge-patch-json.previews_base_config.tail_consumers`; array of object, optional) — Other Workers that should consume logs from newly created Previews.
    - `name` (`editWorker.application-merge-patch-json.previews_base_config.tail_consumers.name`; string, required) — Name of the consumer Worker.
      - example: `"my-tail-consumer"`

### Example

```json
{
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
  "subdomain": {
    "enabled": false,
    "previews_enabled": true
  },
  "tags": [
    "my-team",
    "my-public-api"
  ],
  "tail_consumers": []
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/workers/$WORKER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"created_on":"<created_on>","id":"e8f70fdbc8b1fb0b8ddb1af166186758","logpush":false,"name":"my-worker","observability":{},"references":{"dispatch_namespace_outbounds":[{"namespace_id":"e8f70fdbc8b1fb0b8ddb1af166186758","namespace_name":"my-dispatch-namespace","worker_id":"e8f70fdbc8b1fb0b8ddb1af166186758","worker_name":"my-worker"}],"domains":[{"certificate_id":"<certificate_id>","hostname":"my-worker.example.com","id":"e8f70fdbc8b1fb0b8ddb1af166186758","zone_id":"e8f70fdbc8b1fb0b8ddb1af166186758","zone_name":"example.com"}],"durable_objects":[{"namespace_id":"e8f70fdbc8b1fb0b8ddb1af166186758","namespace_name":"my-durable-object-namespace","worker_id":"e8f70fdbc8b1fb0b8ddb1af166186758","worker_name":"my-worker"}],"queues":[{"queue_consumer_id":"e8f70fdbc8b1fb0b8ddb1af166186758","queue_id":"e8f70fdbc8b1fb0b8ddb1af166186758","queue_name":"my-queue"}],"workers":[{"id":"e8f70fdbc8b1fb0b8ddb1af166186758","name":"my-worker"}]},"subdomain":{},"tags":["my-team","my-public-api"],"tail_consumers":[{"name":"my-tail-consumer"}],"updated_on":"<updated_on>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const worker = await client.workers.beta.workers.edit('worker_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  logpush: true,
  name: 'my-worker',
  observability: {},
  subdomain: {},
  tags: ['my-team', 'my-public-api'],
  tail_consumers: [{ name: 'my-tail-consumer' }],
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
worker = client.workers.beta.workers.edit(
    worker_id="worker_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    logpush=True,
    name="my-worker",
    observability={},
    subdomain={},
    tags=["my-team", "my-public-api"],
    tail_consumers=[{
        "name": "my-tail-consumer"
    }],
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
  worker, err := client.Workers.Beta.Workers.Edit(
    context.TODO(),
    "worker_id",
    workers.BetaWorkerEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Worker: workers.WorkerParam{
        Logpush: cloudflare.F(true),
        Name: cloudflare.F("my-worker"),
        Observability: cloudflare.F(workers.WorkerObservabilityParam{

        }),
        Subdomain: cloudflare.F(workers.WorkerSubdomainParam{

        }),
        Tags: cloudflare.F([]string{"my-team", "my-public-api"}),
        TailConsumers: cloudflare.F([]workers.WorkerTailConsumerParam{workers.WorkerTailConsumerParam{
          Name: cloudflare.F("my-tail-consumer"),
        }}),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", worker.ID)
}

```

## Responses

### 200

Partially Update Worker success.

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

- `errors` (`editWorker.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`editWorker.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`editWorker.response.200.errors.message`; string, required)
  - `documentation_url` (`editWorker.response.200.errors.documentation_url`; string, optional)
  - `source` (`editWorker.response.200.errors.source`; object, optional)
    - `pointer` (`editWorker.response.200.errors.source.pointer`; string, optional)
- `messages` (`editWorker.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`editWorker.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`editWorker.response.200.messages.message`; string, required)
  - `documentation_url` (`editWorker.response.200.messages.documentation_url`; string, optional)
  - `source` (`editWorker.response.200.messages.source`; object, optional)
    - `pointer` (`editWorker.response.200.messages.source.pointer`; string, optional)
- `success` (`editWorker.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`editWorker.response.200.result`; object, required)
  - `created_on` (`editWorker.response.200.result.created_on`; string, required) — When the Worker was created.
    - format: `date-time`
  - `id` (`editWorker.response.200.result.id`; string, required) — Immutable ID of the Worker.
    - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
  - `logpush` (`editWorker.response.200.result.logpush`; boolean, required) — Whether logpush is enabled for the Worker.
    - default: `false`
  - `name` (`editWorker.response.200.result.name`; string, required) — Name of the Worker.
    - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"my-worker"`
  - `observability` (`editWorker.response.200.result.observability`; object, required) — Observability settings for the Worker.
    - `enabled` (`editWorker.response.200.result.observability.enabled`; boolean, optional) — Whether observability is enabled for the Worker.
      - default: `false`
    - `head_sampling_rate` (`editWorker.response.200.result.observability.head_sampling_rate`; number, optional) — The sampling rate for observability. From 0 to 1 (1 = 100%, 0.1 = 10%).
      - default: `1` · example: `1`
    - `issues` (`editWorker.response.200.result.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Worker.
      - `enabled` (`editWorker.response.200.result.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Worker.
        - default: `false`
    - `logs` (`editWorker.response.200.result.observability.logs`; object, optional) — Log settings for the Worker.
      - `destinations` (`editWorker.response.200.result.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
        - default: `[]`
      - `enabled` (`editWorker.response.200.result.observability.logs.enabled`; boolean, optional) — Whether logs are enabled for the Worker.
        - default: `false`
      - `head_sampling_rate` (`editWorker.response.200.result.observability.logs.head_sampling_rate`; number, optional) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%).
        - default: `1` · example: `1`
      - `invocation_logs` (`editWorker.response.200.result.observability.logs.invocation_logs`; boolean, optional) — Whether [invocation logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#invocation-logs) are enabled for the Worker.
        - default: `true`
      - `persist` (`editWorker.response.200.result.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Worker.
        - default: `true`
    - `redact_query_string` (`editWorker.response.200.result.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
      - default: `false`
    - `traces` (`editWorker.response.200.result.observability.traces`; object, optional) — Trace settings for the Worker.
      - `destinations` (`editWorker.response.200.result.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
        - default: `[]`
      - `enabled` (`editWorker.response.200.result.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Worker.
        - default: `false`
      - `head_sampling_rate` (`editWorker.response.200.result.observability.traces.head_sampling_rate`; number, optional) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%).
        - default: `1` · example: `1`
      - `persist` (`editWorker.response.200.result.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Worker.
        - default: `true`
      - `propagation_policy` (`editWorker.response.200.result.observability.traces.propagation_policy`; string, optional, nullable) — Controls how inbound trace context (traceparent/tracestate) headers on incoming requests are handled. "authenticated" honors inbound trace context only when accompanied by a valid trace auth token. "accept" unconditionally accepts inbound trace context. Requires the trace propagation feature to be enabled. Returns null when the trace propagation feature is not enabled for the account.
        - one of `"authenticated"`, `"accept"`, `null`
  - `references` (`editWorker.response.200.result.references`; object, required) — Other resources that reference the Worker and depend on it existing.
    - `dispatch_namespace_outbounds` (`editWorker.response.200.result.references.dispatch_namespace_outbounds`; array of object, required) — Other Workers that reference the Worker as an outbound for a dispatch namespace.
      - `namespace_id` (`editWorker.response.200.result.references.dispatch_namespace_outbounds.namespace_id`; string, required) — ID of the dispatch namespace.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `namespace_name` (`editWorker.response.200.result.references.dispatch_namespace_outbounds.namespace_name`; string, required) — Name of the dispatch namespace.
        - example: `"my-dispatch-namespace"`
      - `worker_id` (`editWorker.response.200.result.references.dispatch_namespace_outbounds.worker_id`; string, required) — ID of the Worker using the dispatch namespace.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `worker_name` (`editWorker.response.200.result.references.dispatch_namespace_outbounds.worker_name`; string, required) — Name of the Worker using the dispatch namespace.
        - example: `"my-worker"`
    - `domains` (`editWorker.response.200.result.references.domains`; array of object, required) — Custom domains connected to the Worker.
      - `certificate_id` (`editWorker.response.200.result.references.domains.certificate_id`; string, required) — ID of the TLS certificate issued for the custom domain.
      - `hostname` (`editWorker.response.200.result.references.domains.hostname`; string, required) — Full hostname of the custom domain, including the zone name.
        - example: `"my-worker.example.com"`
      - `id` (`editWorker.response.200.result.references.domains.id`; string, required) — ID of the custom domain.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `zone_id` (`editWorker.response.200.result.references.domains.zone_id`; string, required) — ID of the zone.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `zone_name` (`editWorker.response.200.result.references.domains.zone_name`; string, required) — Name of the zone.
        - example: `"example.com"`
    - `durable_objects` (`editWorker.response.200.result.references.durable_objects`; array of object, required) — Other Workers that reference Durable Object classes implemented by the Worker.
      - `namespace_id` (`editWorker.response.200.result.references.durable_objects.namespace_id`; string, required) — ID of the Durable Object namespace being used.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `namespace_name` (`editWorker.response.200.result.references.durable_objects.namespace_name`; string, required) — Name of the Durable Object namespace being used.
        - example: `"my-durable-object-namespace"`
      - `worker_id` (`editWorker.response.200.result.references.durable_objects.worker_id`; string, required) — ID of the Worker using the Durable Object implementation.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `worker_name` (`editWorker.response.200.result.references.durable_objects.worker_name`; string, required) — Name of the Worker using the Durable Object implementation.
        - example: `"my-worker"`
    - `queues` (`editWorker.response.200.result.references.queues`; array of object, required) — Queues that send messages to the Worker.
      - `queue_consumer_id` (`editWorker.response.200.result.references.queues.queue_consumer_id`; string, required) — ID of the queue consumer configuration.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `queue_id` (`editWorker.response.200.result.references.queues.queue_id`; string, required) — ID of the queue.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `queue_name` (`editWorker.response.200.result.references.queues.queue_name`; string, required) — Name of the queue.
        - example: `"my-queue"`
    - `workers` (`editWorker.response.200.result.references.workers`; array of object, required) — Other Workers that reference the Worker using [service bindings](https://developers.cloudflare.com/workers/runtime-apis/bindings/service-bindings/).
      - `id` (`editWorker.response.200.result.references.workers.id`; string, required) — ID of the referencing Worker.
        - example: `"e8f70fdbc8b1fb0b8ddb1af166186758"`
      - `name` (`editWorker.response.200.result.references.workers.name`; string, required) — Name of the referencing Worker.
        - example: `"my-worker"`
  - `subdomain` (`editWorker.response.200.result.subdomain`; object, required) — Subdomain settings for the Worker.
    - `enabled` (`editWorker.response.200.result.subdomain.enabled`; boolean, optional) — Whether the *.workers.dev subdomain is enabled for the Worker.
      - default: `false`
    - `preview_url_suffix` (`editWorker.response.200.result.subdomain.preview_url_suffix`; string, optional) — Prepend a version or preview prefix to this host suffix to form the *.workers.dev [preview URL](https://developers.cloudflare.com/workers/configuration/previews/) the Worker would serve on once previews are enabled, e.g. `https://<prefix>-my-worker.my-subdomain.workers.dev`. Present whenever the account owns a workers.dev subdomain, regardless of whether `previews_enabled` is true, so presence does not imply preview URLs are currently live. Absent only when the account owns no workers.dev subdomain.
      - example: `"-my-worker.my-subdomain.workers.dev"`
    - `previews_enabled` (`editWorker.response.200.result.subdomain.previews_enabled`; boolean, optional) — Whether [preview URLs](https://developers.cloudflare.com/workers/configuration/previews/) are enabled for the Worker.
    - `url` (`editWorker.response.200.result.subdomain.url`; string, optional) — The address the Worker would serve on once its *.workers.dev subdomain is enabled. Present whenever the account owns a workers.dev subdomain, regardless of whether `enabled` is true, so presence does not imply the Worker is currently live at this URL. Absent only when the account owns no workers.dev subdomain.
      - format: `uri` · example: `"https://my-worker.my-subdomain.workers.dev"`
  - `tags` (`editWorker.response.200.result.tags`; array of string, required) — Tags associated with the Worker.
    - maxLength: `1024` · pattern: `^[^,&]*$` · default: `[]` · example: `["my-team","my-public-api"]`
  - `tail_consumers` (`editWorker.response.200.result.tail_consumers`; array of object, required) — Other Workers that should consume logs from the Worker.
    - default: `[]`
    - `name` (`editWorker.response.200.result.tail_consumers.name`; string, required) — Name of the consumer Worker.
      - example: `"my-tail-consumer"`
  - `updated_on` (`editWorker.response.200.result.updated_on`; string, required) — When the Worker was most recently updated.
    - format: `date-time`
  - `deployed_on` (`editWorker.response.200.result.deployed_on`; string, optional, nullable) — When the Worker's most recent deployment was created. `null` if the Worker has never been deployed.
    - format: `date-time`
  - `previews_base_config` (`editWorker.response.200.result.previews_base_config`; object, optional) — Template configuration used when creating new Previews for this Worker.
    - `cache_options` (`editWorker.response.200.result.previews_base_config.cache_options`; object, optional) — Cache options used when creating new Previews.
      - `enabled` (`editWorker.response.200.result.previews_base_config.cache_options.enabled`; boolean, required) — Whether caching is enabled for this Worker.
        - default: `false` · example: `true`
      - `cross_version_cache` (`editWorker.response.200.result.previews_base_config.cache_options.cross_version_cache`; boolean, optional) — Whether cached responses are shared across Worker version uploads. This is independent of `enabled`. It can stay true while caching is off, so the preference survives turning caching off and back on.
        - default: `false` · example: `true`
    - `env` (`editWorker.response.200.result.previews_base_config.env`; map of object, optional) — Bindings used when creating new Previews, keyed by binding name.
      - example: `{"MY_ENV_VAR":{"text":"my_data","type":"plain_text"}}`
    - `limits` (`editWorker.response.200.result.previews_base_config.limits`; object, optional) — Resource limits enforced at runtime for newly created Previews.
      - `cpu_ms` (`editWorker.response.200.result.previews_base_config.limits.cpu_ms`; integer, optional) — The amount of CPU time this Worker can use in milliseconds.
        - example: `50`
      - `subrequests` (`editWorker.response.200.result.previews_base_config.limits.subrequests`; integer, optional) — The number of subrequests this Worker can make per request.
        - example: `1000`
    - `logpush` (`editWorker.response.200.result.previews_base_config.logpush`; boolean, optional) — Whether logpush is enabled when creating new Previews.
    - `observability` (`editWorker.response.200.result.previews_base_config.observability`; object, optional) — Observability settings used when creating new Previews.
      - `enabled` (`editWorker.response.200.result.previews_base_config.observability.enabled`; boolean, optional) — Whether observability is enabled for the Worker.
        - default: `false`
      - `head_sampling_rate` (`editWorker.response.200.result.previews_base_config.observability.head_sampling_rate`; number, optional) — The sampling rate for observability. From 0 to 1 (1 = 100%, 0.1 = 10%).
        - default: `1` · example: `1`
      - `issues` (`editWorker.response.200.result.previews_base_config.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Worker.
        - `enabled` (`editWorker.response.200.result.previews_base_config.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Worker.
          - default: `false`
      - `logs` (`editWorker.response.200.result.previews_base_config.observability.logs`; object, optional) — Log settings for the Worker.
        - `destinations` (`editWorker.response.200.result.previews_base_config.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
          - default: `[]`
        - `enabled` (`editWorker.response.200.result.previews_base_config.observability.logs.enabled`; boolean, optional) — Whether logs are enabled for the Worker.
          - default: `false`
        - `head_sampling_rate` (`editWorker.response.200.result.previews_base_config.observability.logs.head_sampling_rate`; number, optional) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%).
          - default: `1` · example: `1`
        - `invocation_logs` (`editWorker.response.200.result.previews_base_config.observability.logs.invocation_logs`; boolean, optional) — Whether [invocation logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#invocation-logs) are enabled for the Worker.
          - default: `true`
        - `persist` (`editWorker.response.200.result.previews_base_config.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Worker.
          - default: `true`
      - `redact_query_string` (`editWorker.response.200.result.previews_base_config.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
        - default: `false`
      - `traces` (`editWorker.response.200.result.previews_base_config.observability.traces`; object, optional) — Trace settings for the Worker.
        - `destinations` (`editWorker.response.200.result.previews_base_config.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
          - default: `[]`
        - `enabled` (`editWorker.response.200.result.previews_base_config.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Worker.
          - default: `false`
        - `head_sampling_rate` (`editWorker.response.200.result.previews_base_config.observability.traces.head_sampling_rate`; number, optional) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%).
          - default: `1` · example: `1`
        - `persist` (`editWorker.response.200.result.previews_base_config.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Worker.
          - default: `true`
        - `propagation_policy` (`editWorker.response.200.result.previews_base_config.observability.traces.propagation_policy`; string, optional, nullable) — Controls how inbound trace context (traceparent/tracestate) headers on incoming requests are handled. "authenticated" honors inbound trace context only when accompanied by a valid trace auth token. "accept" unconditionally accepts inbound trace context. Requires the trace propagation feature to be enabled. Returns null when the trace propagation feature is not enabled for the account.
          - one of `"authenticated"`, `"accept"`, `null`
    - `placement` (`editWorker.response.200.result.previews_base_config.placement`; one of, optional) — Placement configuration used when creating new Previews.
      - one of the following:
        - `object`
          - `mode` (`editWorker.response.200.result.previews_base_config.placement.1.mode`; string, required) — Enables [Smart Placement](https://developers.cloudflare.com/workers/configuration/smart-placement).
            - one of `"smart"`
        - `object`
          - `region` (`editWorker.response.200.result.previews_base_config.placement.2.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
            - example: `"aws:us-east-1"`
        - `object`
          - `hostname` (`editWorker.response.200.result.previews_base_config.placement.3.hostname`; string, required) — HTTP hostname for targeted placement.
            - example: `"api.example.com"`
        - `object`
          - `host` (`editWorker.response.200.result.previews_base_config.placement.4.host`; string, required) — TCP host and port for targeted placement.
            - example: `"db.example.com:5432"`
        - `object`
          - `mode` (`editWorker.response.200.result.previews_base_config.placement.5.mode`; string, required) — Targeted placement mode.
            - one of `"targeted"`
          - `region` (`editWorker.response.200.result.previews_base_config.placement.5.region`; string, required) — Cloud region for targeted placement in format 'provider:region'.
            - example: `"aws:us-east-1"`
        - `object`
          - `hostname` (`editWorker.response.200.result.previews_base_config.placement.6.hostname`; string, required) — HTTP hostname for targeted placement.
            - example: `"api.example.com"`
          - `mode` (`editWorker.response.200.result.previews_base_config.placement.6.mode`; string, required) — Targeted placement mode.
            - one of `"targeted"`
        - `object`
          - `host` (`editWorker.response.200.result.previews_base_config.placement.7.host`; string, required) — TCP host and port for targeted placement.
            - example: `"db.example.com:5432"`
          - `mode` (`editWorker.response.200.result.previews_base_config.placement.7.mode`; string, required) — Targeted placement mode.
            - one of `"targeted"`
        - `object`
          - `mode` (`editWorker.response.200.result.previews_base_config.placement.8.mode`; string, required) — Targeted placement mode.
            - one of `"targeted"`
          - `target` (`editWorker.response.200.result.previews_base_config.placement.8.target`; array of workers\_placement\_target, required) — Array of placement targets (currently limited to single target).
            - one of the following:
              - `object`
                - `region` (`editWorker.response.200.result.previews_base_config.placement.8.target.1.region`; string, required) — Cloud region in format 'provider:region'.
                  - example: `"aws:us-east-1"`
              - `object`
                - `hostname` (`editWorker.response.200.result.previews_base_config.placement.8.target.2.hostname`; string, required) — HTTP hostname for targeted placement.
                  - example: `"api.example.com"`
              - `object`
                - `host` (`editWorker.response.200.result.previews_base_config.placement.8.target.3.host`; string, required) — TCP host:port for targeted placement.
                  - example: `"db.example.com:5432"`
    - `tail_consumers` (`editWorker.response.200.result.previews_base_config.tail_consumers`; array of object, optional) — Other Workers that should consume logs from newly created Previews.
      - `name` (`editWorker.response.200.result.previews_base_config.tail_consumers.name`; string, required) — Name of the consumer Worker.
        - example: `"my-tail-consumer"`

### 400

Bad Request - Invalid input data.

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

- `errors` (`editWorker.response.400.errors`; array\<one of\>, required)
  - one of the following:
    - `workers_ErrorMissingParam` (`10003`)
      - `code` (`workers_ErrorMissingParam.code`; integer, required) — Code indicating that a required URL parameter is missing.
        - one of `10003`
      - `message` (`workers_ErrorMissingParam.message`; string, required) — Message explaining which required parameter is missing and suggesting to check the URL.
    - `workers_ErrorWorkerNameInvalid` (`10016`)
      - `code` (`workers_ErrorWorkerNameInvalid.code`; integer, required) — Code indicating that the Worker name is invalid.
        - one of `10016`
      - `message` (`workers_ErrorWorkerNameInvalid.message`; string, required) — Message explaining why the Worker name is invalid.
    - `workers_ErrorWorkerInvalid` (`10021`)
      - `code` (`workers_ErrorWorkerInvalid.code`; integer, required) — Code indicating that the Worker request contains invalid data.
        - one of `10021`
      - `message` (`workers_ErrorWorkerInvalid.message`; string, required) — Message explaining why the Worker request is invalid, such as malformed JSON.
    - `workers_ErrorWorkerTagLengthLimit` (`100102`)
      - `code` (`workers_ErrorWorkerTagLengthLimit.code`; integer, required) — Code indicating that the Worker has a tag that exceeds the maximum tag length.
        - one of `100102`
      - `message` (`workers_ErrorWorkerTagLengthLimit.message`; string, required) — Message explaining why the tag is too long, including the maximum tag length.
    - `workers_ErrorWorkerNameSubdomainLengthLimit` (`100132`)
      - `code` (`workers_ErrorWorkerNameSubdomainLengthLimit.code`; integer, required) — Code indicating that the Worker name is too long to be used as a subdomain.
        - one of `100132`
      - `message` (`workers_ErrorWorkerNameSubdomainLengthLimit.message`; string, required) — Message explaining that the Worker name exceeds the 63 character limit for subdomains.
    - `workers_ErrorWorkerTagInvalid` (`100134`)
      - `code` (`workers_ErrorWorkerTagInvalid.code`; integer, required) — Code indicating that the Worker has a tag containing invalid characters.
        - one of `100134`
      - `message` (`workers_ErrorWorkerTagInvalid.message`; string, required) — Message explaining that tags cannot contain certain characters like comma or ampersand.
    - `workers_ErrorWorkerObservabilitySamplingRateInvalid` (`100308`)
      - `code` (`workers_ErrorWorkerObservabilitySamplingRateInvalid.code`; integer, required) — Code indicating that an observability sampling rate is invalid.
        - one of `100308`
      - `message` (`workers_ErrorWorkerObservabilitySamplingRateInvalid.message`; string, required) — Message explaining that sampling rates must be between 0 and 1 inclusive.
    - `workers_ErrorWorkerNamePreviewLengthLimit` (`100315`)
      - `code` (`workers_ErrorWorkerNamePreviewLengthLimit.code`; integer, required) — Code indicating that the Worker name is too long to be used with previews enabled.
        - one of `100315`
      - `message` (`workers_ErrorWorkerNamePreviewLengthLimit.message`; string, required) — Message explaining that Worker names with previews enabled cannot exceed 54 characters.
  - discriminator: `code`
- `messages` (`editWorker.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`editWorker.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`editWorker.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 401

Authentication required or insufficient permissions.

#### Example

```json
{
  "errors": [
    {
      "code": 10023,
      "message": "string"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`editWorker.response.401.errors`; array of object, required)
  - `code` (`editWorker.response.401.errors.code`; integer, required) — Code indicating that the user is not authorized to perform this action.
    - one of `10023`
  - `message` (`editWorker.response.401.errors.message`; string, required) — Message explaining that the user lacks access to this feature.
- `messages` (`editWorker.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`editWorker.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`editWorker.response.401.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 403

Forbidden - Insufficient permissions or quota exceeded.

#### Example

```json
{
  "errors": [
    {
      "code": 10037,
      "message": "string"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`editWorker.response.403.errors`; array\<one of\>, required)
  - one of the following:
    - `workers_ErrorWorkerLimit` (`10037`)
      - `code` (`workers_ErrorWorkerLimit.code`; integer, required) — Code indicating that the account has exceeded the maximum number of Workers allowed.
        - one of `10037`
      - `message` (`workers_ErrorWorkerLimit.message`; string, required) — Message explaining that the Worker limit has been exceeded and providing guidance.
    - `workers_ErrorWorkerTagLimit` (`100103`)
      - `code` (`workers_ErrorWorkerTagLimit.code`; integer, required) — Code indicating that the Worker has exceeded the maximum number of tags allowed.
        - one of `100103`
      - `message` (`workers_ErrorWorkerTagLimit.message`; string, required) — Message explaining that the tag limit has been exceeded and suggesting to remove a tag.
  - discriminator: `code`
- `messages` (`editWorker.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`editWorker.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`editWorker.response.403.success`; boolean, required) — Whether the API call was successful.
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

- `errors` (`editWorker.response.404.errors`; array of object, required)
  - `code` (`editWorker.response.404.errors.code`; integer, required) — Code indicating that the Worker does not exist.
    - one of `10007`
  - `message` (`editWorker.response.404.errors.message`; string, required) — Message explaining that the Worker was not found.
- `messages` (`editWorker.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`editWorker.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`editWorker.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 409

Conflict - Worker name already exists.

#### Example

```json
{
  "errors": [
    {
      "code": 10040,
      "message": "string"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`editWorker.response.409.errors`; array\<one of\>, required)
  - one of the following:
    - `workers_ErrorWorkerNameConflict` (`10040`)
      - `code` (`workers_ErrorWorkerNameConflict.code`; integer, required) — Code indicating that a Worker with this name already exists.
        - one of `10040`
      - `message` (`workers_ErrorWorkerNameConflict.message`; string, required) — Message explaining that the Worker name is already in use and suggesting to choose a different name.
  - discriminator: `code`
- `messages` (`editWorker.response.409.messages`; array of object, required)
  - example: `[]`
- `result` (`editWorker.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`editWorker.response.409.success`; boolean, required) — Whether the API call was successful.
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

- `errors` (`editWorker.response.500.errors`; array of object, required)
  - `code` (`editWorker.response.500.errors.code`; integer, required) — Code indicating that an unknown internal server error has occurred.
    - one of `10002`
  - `message` (`editWorker.response.500.errors.message`; string, required) — Message explaining that an unknown error occurred and providing guidance for reporting the issue.
- `messages` (`editWorker.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`editWorker.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`editWorker.response.500.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/methods/edit/index.md
