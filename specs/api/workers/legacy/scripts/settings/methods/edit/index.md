---
title: "Patch Worker Script Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Patch Worker Script Settings

> **Deprecated.**

Path: API Reference › Workers › Legacy › Scripts › Settings

`PATCH /accounts/{account_id}/workers/scripts/{script_name}/script-settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/script-settings`

Patch Worker script-level settings when using [Worker Versions](https://developers.cloudflare.com/api/operations/worker-versions-list-versions). Including but not limited to Logpush and Tail Consumers.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Editor`, `Individual Workers Admin`, `Individual Workers Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-script-settings-patch-settings.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-script-settings-patch-settings.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Request body

_Required._

- `logpush` (`worker-script-settings-patch-settings.logpush`; boolean, optional) — Whether Logpush is turned on for the Worker.
  - default: `false` · example: `false`
- `observability` (`worker-script-settings-patch-settings.observability`; object, optional, nullable) — Observability settings for the Worker.
  - `enabled` (`worker-script-settings-patch-settings.observability.enabled`; boolean, required) — Whether observability is enabled for the Worker.
    - example: `true`
  - `head_sampling_rate` (`worker-script-settings-patch-settings.observability.head_sampling_rate`; number, optional, nullable) — The sampling rate for incoming requests. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
    - example: `0.1`
  - `issues` (`worker-script-settings-patch-settings.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Worker.
    - `enabled` (`worker-script-settings-patch-settings.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Worker.
      - example: `true`
  - `logs` (`worker-script-settings-patch-settings.observability.logs`; object, optional, nullable) — Log settings for the Worker.
    - `enabled` (`worker-script-settings-patch-settings.observability.logs.enabled`; boolean, required) — Whether logs are enabled for the Worker.
      - example: `true`
    - `invocation_logs` (`worker-script-settings-patch-settings.observability.logs.invocation_logs`; boolean, required) — Whether [invocation logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#invocation-logs) are enabled for the Worker.
      - example: `true`
    - `destinations` (`worker-script-settings-patch-settings.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
      - example: `["cloudflare"]`
    - `head_sampling_rate` (`worker-script-settings-patch-settings.observability.logs.head_sampling_rate`; number, optional, nullable) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
      - example: `0.1`
    - `persist` (`worker-script-settings-patch-settings.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Worker.
      - default: `true` · example: `true`
  - `redact_query_string` (`worker-script-settings-patch-settings.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
    - default: `false` · example: `false`
  - `traces` (`worker-script-settings-patch-settings.observability.traces`; object, optional, nullable) — Trace settings for the Worker.
    - `destinations` (`worker-script-settings-patch-settings.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
      - example: `["cloudflare"]`
    - `enabled` (`worker-script-settings-patch-settings.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Worker.
      - example: `true`
    - `head_sampling_rate` (`worker-script-settings-patch-settings.observability.traces.head_sampling_rate`; number, optional, nullable) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
      - example: `0.1`
    - `persist` (`worker-script-settings-patch-settings.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Worker.
      - default: `true` · example: `true`
    - `propagation_policy` (`worker-script-settings-patch-settings.observability.traces.propagation_policy`; string, optional, nullable) — Controls how inbound trace context (traceparent/tracestate) headers on incoming requests are handled. "authenticated" honors inbound trace context only when accompanied by a valid trace auth token. "accept" unconditionally accepts inbound trace context. Requires the trace propagation feature to be enabled. Returns null when the trace propagation feature is not enabled for the account.
      - one of `"authenticated"`, `"accept"`, `null`
- `tags` (`worker-script-settings-patch-settings.tags`; array of string, optional, nullable) — Tags associated with the Worker.
  - maxLength: `1024` · pattern: `^[^,&]*$` · example: `["my-team","my-public-api"]`
- `tail_consumers` (`worker-script-settings-patch-settings.tail_consumers`; array of object, optional, nullable) — List of Workers that will consume logs from the attached Worker.
  - `service` (`worker-script-settings-patch-settings.tail_consumers.service`; string, required) — Name of Worker that is to be the consumer.
    - example: `"my-log-consumer"`
  - `environment` (`worker-script-settings-patch-settings.tail_consumers.environment`; string, optional) — Optional environment if the Worker utilizes one.
    - example: `"production"`
  - `namespace` (`worker-script-settings-patch-settings.tail_consumers.namespace`; string, optional) — Optional dispatch namespace the script belongs to.
    - example: `"my-namespace"`

## Example request

```json
{
  "logpush": false,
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
  "tags": [
    "my-tag"
  ],
  "tail_consumers": [
    {
      "environment": "production",
      "namespace": "my-namespace",
      "service": "my-log-consumer"
    }
  ]
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/script-settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"logpush":false}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const scriptSetting = await client.workers.scripts.settings.edit('this-is_my_script-01', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(scriptSetting.logpush);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
script_setting = client.workers.scripts.settings.edit(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(script_setting.logpush)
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
  scriptSetting, err := client.Workers.Scripts.Settings.Edit(
    context.TODO(),
    "this-is_my_script-01",
    workers.ScriptSettingEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      ScriptSetting: workers.ScriptSettingParam{

      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", scriptSetting.Logpush)
}

```

## Responses

### 200

Patch script settings.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "logpush": false,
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
    "tags": [
      "my-tag"
    ],
    "tail_consumers": [
      {
        "environment": "production",
        "namespace": "my-namespace",
        "service": "my-log-consumer"
      }
    ]
  }
}
```

- `errors` (`worker-script-settings-patch-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-script-settings-patch-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-script-settings-patch-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-script-settings-patch-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-script-settings-patch-settings.response.200.errors.source`; object, optional)
    - `pointer` (`worker-script-settings-patch-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-script-settings-patch-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-script-settings-patch-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-script-settings-patch-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-script-settings-patch-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-script-settings-patch-settings.response.200.messages.source`; object, optional)
    - `pointer` (`worker-script-settings-patch-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-script-settings-patch-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-script-settings-patch-settings.response.200.result`; object, required)
  - `logpush` (`worker-script-settings-patch-settings.response.200.result.logpush`; boolean, optional) — Whether Logpush is turned on for the Worker.
    - default: `false` · example: `false`
  - `observability` (`worker-script-settings-patch-settings.response.200.result.observability`; object, optional, nullable) — Observability settings for the Worker.
    - `enabled` (`worker-script-settings-patch-settings.response.200.result.observability.enabled`; boolean, required) — Whether observability is enabled for the Worker.
      - example: `true`
    - `head_sampling_rate` (`worker-script-settings-patch-settings.response.200.result.observability.head_sampling_rate`; number, optional, nullable) — The sampling rate for incoming requests. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
      - example: `0.1`
    - `issues` (`worker-script-settings-patch-settings.response.200.result.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Worker.
      - `enabled` (`worker-script-settings-patch-settings.response.200.result.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Worker.
        - example: `true`
    - `logs` (`worker-script-settings-patch-settings.response.200.result.observability.logs`; object, optional, nullable) — Log settings for the Worker.
      - `enabled` (`worker-script-settings-patch-settings.response.200.result.observability.logs.enabled`; boolean, required) — Whether logs are enabled for the Worker.
        - example: `true`
      - `invocation_logs` (`worker-script-settings-patch-settings.response.200.result.observability.logs.invocation_logs`; boolean, required) — Whether [invocation logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#invocation-logs) are enabled for the Worker.
        - example: `true`
      - `destinations` (`worker-script-settings-patch-settings.response.200.result.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
        - example: `["cloudflare"]`
      - `head_sampling_rate` (`worker-script-settings-patch-settings.response.200.result.observability.logs.head_sampling_rate`; number, optional, nullable) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
        - example: `0.1`
      - `persist` (`worker-script-settings-patch-settings.response.200.result.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Worker.
        - default: `true` · example: `true`
    - `redact_query_string` (`worker-script-settings-patch-settings.response.200.result.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
      - default: `false` · example: `false`
    - `traces` (`worker-script-settings-patch-settings.response.200.result.observability.traces`; object, optional, nullable) — Trace settings for the Worker.
      - `destinations` (`worker-script-settings-patch-settings.response.200.result.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
        - example: `["cloudflare"]`
      - `enabled` (`worker-script-settings-patch-settings.response.200.result.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Worker.
        - example: `true`
      - `head_sampling_rate` (`worker-script-settings-patch-settings.response.200.result.observability.traces.head_sampling_rate`; number, optional, nullable) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
        - example: `0.1`
      - `persist` (`worker-script-settings-patch-settings.response.200.result.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Worker.
        - default: `true` · example: `true`
      - `propagation_policy` (`worker-script-settings-patch-settings.response.200.result.observability.traces.propagation_policy`; string, optional, nullable) — Controls how inbound trace context (traceparent/tracestate) headers on incoming requests are handled. "authenticated" honors inbound trace context only when accompanied by a valid trace auth token. "accept" unconditionally accepts inbound trace context. Requires the trace propagation feature to be enabled. Returns null when the trace propagation feature is not enabled for the account.
        - one of `"authenticated"`, `"accept"`, `null`
  - `tags` (`worker-script-settings-patch-settings.response.200.result.tags`; array of string, optional, nullable) — Tags associated with the Worker.
    - maxLength: `1024` · pattern: `^[^,&]*$` · example: `["my-team","my-public-api"]`
  - `tail_consumers` (`worker-script-settings-patch-settings.response.200.result.tail_consumers`; array of object, optional, nullable) — List of Workers that will consume logs from the attached Worker.
    - `service` (`worker-script-settings-patch-settings.response.200.result.tail_consumers.service`; string, required) — Name of Worker that is to be the consumer.
      - example: `"my-log-consumer"`
    - `environment` (`worker-script-settings-patch-settings.response.200.result.tail_consumers.environment`; string, optional) — Optional environment if the Worker utilizes one.
      - example: `"production"`
    - `namespace` (`worker-script-settings-patch-settings.response.200.result.tail_consumers.namespace`; string, optional) — Optional dispatch namespace the script belongs to.
      - example: `"my-namespace"`

### 4XX

Patch script settings failure. When the patch uses the
declarative `exports` field and one or more entries fail
reconciliation, the response is the exports reconciliation
error envelope (error code 100402) with per-class detail in
`errors[].meta.details`.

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

Every option has:

- `result` (`<option>.result`; object, required, nullable)
  - one of `null`

Any of the following, each adding:

- `workers_api-response-common-failure`
  - `errors` (`workers_api-response-common-failure.errors`; array of object, required)
    - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `messages` (`workers_api-response-common-failure.messages`; array of object, required)
    - example: `[]`
  - `success` (`workers_api-response-common-failure.success`; boolean, required) — Whether the API call was successful.
    - one of `false` · example: `false`
- `workers_exports_reconciliation_error_response`
  - `errors` (`workers_exports_reconciliation_error_response.errors`; array of object, required)
    - `code` (`workers_exports_reconciliation_error_response.errors.code`; integer, required)
      - one of `100402` · example: `100402`
    - `message` (`workers_exports_reconciliation_error_response.errors.message`; string, required) — Aggregate, multi-line, human-readable summary of every per-class reconciliation failure.
    - `meta` (`workers_exports_reconciliation_error_response.errors.meta`; object, required)
      - `details` (`workers_exports_reconciliation_error_response.errors.meta.details`; array of object, required) — Structured per-class reconciliation failures, sorted by class name.
        - `class` (`workers_exports_reconciliation_error_response.errors.meta.details.class`; string, required) — The class name the error is about.
        - `message` (`workers_exports_reconciliation_error_response.errors.meta.details.message`; string, required) — Human-readable explanation.
        - `scenario` (`workers_exports_reconciliation_error_response.errors.meta.details.scenario`; string, required) — Stable, machine-readable tag identifying which reconciliation scenario produced an error, warning, or info entry. Clients may branch on this value instead of parsing `message`.
          - one of `"code_class_not_in_exports"`, `"provisioned_class_missing_from_config"`, `"config_export_not_in_code"`, `"config_references_nonexistent_class"`, `"orphaned_provisioned_namespace"`, `"storage_type_mismatch"`, `"free_tier_requires_sqlite"`, `"invalid_export"`, `"tombstone_delete_class_still_in_code"`, `"tombstone_delete_blocked_by_external_bindings"`, `"tombstone_renamed_to_occupied"`, `"transferred_pending_not_found"`, `"transferred_target_missing"`, `"transferred_target_mismatch"`, `"phase_one_transfer_source_missing"`, `"phase_one_transfer_source_namespace_missing"`, `"phase_one_transfer_target_class_provisioned"`, `"phase_one_transfer_after_commit_mismatch"`, `"phase_one_transfer_duplicate"`, `"phase_one_transfer_target_in_dispatch_namespace"`, `"phase_one_transfer_source_in_dispatch_namespace"`, `"transferred_source_in_dispatch_namespace"`, `"transferred_target_in_dispatch_namespace"`, `"container_undeclared_reference"`, `"container_class_not_durable_object"`, `"container_wiring_inconsistent"`, `"container_multiple_durable_objects"`, `"transfer_container_parity_mismatch"`, `"transfer_container_parity_mismatch_on_commit"`, `"tombstone_class_still_in_code"`, `"stale_tombstone"`, `"transfer_receive_already_applied"`, `"transfer_receive_cleanup_complete"`
        - `namespace_id` (`workers_exports_reconciliation_error_response.errors.meta.details.namespace_id`; string, optional) — The provisioned namespace the error relates to, when applicable.
          - format: `uuid`
        - `referencing_scripts` (`workers_exports_reconciliation_error_response.errors.meta.details.referencing_scripts`; array of string, optional) — Other Workers in the account whose bindings block the operation (e.g. a `deleted` tombstone blocked by external bindings).
        - `suggestion` (`workers_exports_reconciliation_error_response.errors.meta.details.suggestion`; string, optional) — An actionable hint for resolving the error, when available.
  - `messages` (`workers_exports_reconciliation_error_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`workers_exports_reconciliation_error_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`workers_exports_reconciliation_error_response.messages.message`; string, required)
    - `documentation_url` (`workers_exports_reconciliation_error_response.messages.documentation_url`; string, optional)
    - `source` (`workers_exports_reconciliation_error_response.messages.source`; object, optional)
      - `pointer` (`workers_exports_reconciliation_error_response.messages.source.pointer`; string, optional)
  - `success` (`workers_exports_reconciliation_error_response.success`; boolean, required)
    - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/legacy/scripts/settings/methods/edit/index.md
