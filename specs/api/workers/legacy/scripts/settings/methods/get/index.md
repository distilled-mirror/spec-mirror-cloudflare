---
title: "Get Worker Script Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Worker Script Settings

> **Deprecated.**

Path: API Reference › Workers › Legacy › Scripts › Settings

`GET /accounts/{account_id}/workers/scripts/{script_name}/script-settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/script-settings`

Get Worker script-level settings when using [Worker Versions](https://developers.cloudflare.com/api/operations/worker-versions-list-versions). Includes Logpush and Tail Consumers.

Accepted token permissions (at least one required): `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Workers Metadata Read-Only`, `Individual Workers Admin`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Metadata Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-script-settings-get-settings.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-script-settings-get-settings.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/script-settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const scriptSetting = await client.workers.scripts.settings.get('this-is_my_script-01', {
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
script_setting = client.workers.scripts.settings.get(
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
  scriptSetting, err := client.Workers.Scripts.Settings.Get(
    context.TODO(),
    "this-is_my_script-01",
    workers.ScriptSettingGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

Fetch script settings.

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

- `errors` (`worker-script-settings-get-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-script-settings-get-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-script-settings-get-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-script-settings-get-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-script-settings-get-settings.response.200.errors.source`; object, optional)
    - `pointer` (`worker-script-settings-get-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-script-settings-get-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-script-settings-get-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-script-settings-get-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-script-settings-get-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-script-settings-get-settings.response.200.messages.source`; object, optional)
    - `pointer` (`worker-script-settings-get-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-script-settings-get-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-script-settings-get-settings.response.200.result`; object, required)
  - `logpush` (`worker-script-settings-get-settings.response.200.result.logpush`; boolean, optional) — Whether Logpush is turned on for the Worker.
    - default: `false` · example: `false`
  - `observability` (`worker-script-settings-get-settings.response.200.result.observability`; object, optional, nullable) — Observability settings for the Worker.
    - `enabled` (`worker-script-settings-get-settings.response.200.result.observability.enabled`; boolean, required) — Whether observability is enabled for the Worker.
      - example: `true`
    - `head_sampling_rate` (`worker-script-settings-get-settings.response.200.result.observability.head_sampling_rate`; number, optional, nullable) — The sampling rate for incoming requests. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
      - example: `0.1`
    - `issues` (`worker-script-settings-get-settings.response.200.result.observability.issues`; object, optional, nullable) — Real-time Issues settings for the Worker.
      - `enabled` (`worker-script-settings-get-settings.response.200.result.observability.issues.enabled`; boolean, optional) — Whether real-time Issues are enabled for the Worker.
        - example: `true`
    - `logs` (`worker-script-settings-get-settings.response.200.result.observability.logs`; object, optional, nullable) — Log settings for the Worker.
      - `enabled` (`worker-script-settings-get-settings.response.200.result.observability.logs.enabled`; boolean, required) — Whether logs are enabled for the Worker.
        - example: `true`
      - `invocation_logs` (`worker-script-settings-get-settings.response.200.result.observability.logs.invocation_logs`; boolean, required) — Whether [invocation logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/#invocation-logs) are enabled for the Worker.
        - example: `true`
      - `destinations` (`worker-script-settings-get-settings.response.200.result.observability.logs.destinations`; array of string, optional) — A list of destinations where logs will be exported to.
        - example: `["cloudflare"]`
      - `head_sampling_rate` (`worker-script-settings-get-settings.response.200.result.observability.logs.head_sampling_rate`; number, optional, nullable) — The sampling rate for logs. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
        - example: `0.1`
      - `persist` (`worker-script-settings-get-settings.response.200.result.observability.logs.persist`; boolean, optional) — Whether log persistence is enabled for the Worker.
        - default: `true` · example: `true`
    - `redact_query_string` (`worker-script-settings-get-settings.response.200.result.observability.redact_query_string`; boolean, optional) — Whether query strings are removed from request URLs in logs and traces.
      - default: `false` · example: `false`
    - `traces` (`worker-script-settings-get-settings.response.200.result.observability.traces`; object, optional, nullable) — Trace settings for the Worker.
      - `destinations` (`worker-script-settings-get-settings.response.200.result.observability.traces.destinations`; array of string, optional) — A list of destinations where traces will be exported to.
        - example: `["cloudflare"]`
      - `enabled` (`worker-script-settings-get-settings.response.200.result.observability.traces.enabled`; boolean, optional) — Whether traces are enabled for the Worker.
        - example: `true`
      - `head_sampling_rate` (`worker-script-settings-get-settings.response.200.result.observability.traces.head_sampling_rate`; number, optional, nullable) — The sampling rate for traces. From 0 to 1 (1 = 100%, 0.1 = 10%). Default is 1.
        - example: `0.1`
      - `persist` (`worker-script-settings-get-settings.response.200.result.observability.traces.persist`; boolean, optional) — Whether trace persistence is enabled for the Worker.
        - default: `true` · example: `true`
      - `propagation_policy` (`worker-script-settings-get-settings.response.200.result.observability.traces.propagation_policy`; string, optional, nullable) — Controls how inbound trace context (traceparent/tracestate) headers on incoming requests are handled. "authenticated" honors inbound trace context only when accompanied by a valid trace auth token. "accept" unconditionally accepts inbound trace context. Requires the trace propagation feature to be enabled. Returns null when the trace propagation feature is not enabled for the account.
        - one of `"authenticated"`, `"accept"`, `null`
  - `tags` (`worker-script-settings-get-settings.response.200.result.tags`; array of string, optional, nullable) — Tags associated with the Worker.
    - maxLength: `1024` · pattern: `^[^,&]*$` · example: `["my-team","my-public-api"]`
  - `tail_consumers` (`worker-script-settings-get-settings.response.200.result.tail_consumers`; array of object, optional, nullable) — List of Workers that will consume logs from the attached Worker.
    - `service` (`worker-script-settings-get-settings.response.200.result.tail_consumers.service`; string, required) — Name of Worker that is to be the consumer.
      - example: `"my-log-consumer"`
    - `environment` (`worker-script-settings-get-settings.response.200.result.tail_consumers.environment`; string, optional) — Optional environment if the Worker utilizes one.
      - example: `"production"`
    - `namespace` (`worker-script-settings-get-settings.response.200.result.tail_consumers.namespace`; string, optional) — Optional dispatch namespace the script belongs to.
      - example: `"my-namespace"`

### 4XX

Fetch script settings failure.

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

- `errors` (`worker-script-settings-get-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-script-settings-get-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-script-settings-get-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-script-settings-get-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/legacy/scripts/settings/methods/get/index.md
