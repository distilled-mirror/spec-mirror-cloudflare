---
title: "Update Registration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Registration

Path: API Reference › Registrar Sandbox › Registrations

`PATCH /accounts/{account_id}/registrar-sandbox/registrations/{domain_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar-sandbox/registrations/{domain_name}`

Updates an existing domain registration.

By default, the server holds the connection for a bounded, server-defined
amount of time while the update completes. Most updates finish within this
window and return `200 OK` with a completed workflow status.

If the update is still processing after this synchronous wait window, the
server returns `202 Accepted`. Poll the URL in `links.self` to track progress.

To skip the wait and receive an immediate `202`, send `Prefer: respond-async`.

This endpoint currently supports updating `auto_renew` only.

Accepted token permissions (at least one required): `Registrar Sandbox Domains Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`sandbox-registrar-domain-registration-update.path.account_id`; string, required) — Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `domain_name` (`sandbox-registrar-domain-registration-update.path.domain_name`; string, required) — Domain name to update.
  - example: `"example.com"`

## Header parameters

- `Prefer` (`sandbox-registrar-domain-registration-update.header.Prefer`; string, optional) — Set to `respond-async` to receive an immediate `202 Accepted` without waiting for the operation to complete (RFC 7240).
  - one of `"respond-async"`

## Request body

_Required._

- `auto_renew` (`sandbox-registrar-domain-registration-update.auto_renew`; boolean, optional) — Enable or disable automatic renewal. Setting this field to `true` authorizes Cloudflare to charge the account's default payment method up to 30 days before domain expiry to renew the domain automatically. Renewal pricing may change over time based on registry pricing.
  - example: `true`

## Example requests

### Disable auto-renewal

```json
{
  "auto_renew": false
}
```

### Enable auto-renewal

```json
{
  "auto_renew": true
}
```

## Code samples

### cf CLI

```cf
cf registrar-sandbox registrations update <domain-name>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar-sandbox/registrations/$DOMAIN_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"auto_renew":false}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.registrarSandbox.registrations.edit('example.com', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.completed);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.registrar_sandbox.registrations.edit(
    domain_name="example.com",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    auto_renew=False,
)
print(response.completed)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/registrar_sandbox"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.RegistrarSandbox.Registrations.Edit(
    context.TODO(),
    "example.com",
    registrar_sandbox.RegistrationEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Completed)
}

```

## Responses

### 200

Update completed successfully within the synchronous wait window.
The workflow status will have `state: succeeded` and `completed: true`.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "completed": true,
    "context": {
      "domain_name": "example.com",
      "registration": {
        "auto_renew": true,
        "created_at": "2025-01-15T10:00:00Z",
        "domain_name": "example.com",
        "expires_at": "2026-01-15T10:00:00Z",
        "locked": true,
        "privacy_mode": "redaction",
        "status": "active"
      }
    },
    "created_at": "2025-10-27T10:00:00Z",
    "links": {
      "resource": "/accounts/abc/registrar/registrations/example.com",
      "self": "/accounts/abc/registrar/registrations/example.com/update-status"
    },
    "state": "succeeded",
    "updated_at": "2025-10-27T10:00:02Z"
  },
  "success": true
}
```

Headers:

- `Preference-Applied` (`sandbox-registrar-domain-registration-update.response.200.header.Preference-Applied`; string, optional) — Echoed when the server honored a `Prefer` header.

Body:

- `errors` (`sandbox-registrar-domain-registration-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-update.response.200.errors.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-update.response.200.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-update.response.200.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-domain-registration-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-update.response.200.messages.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-update.response.200.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-update.response.200.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-domain-registration-update.response.200.result`; object, required) — Status of an async registration workflow.
  - `completed` (`sandbox-registrar-domain-registration-update.response.200.result.completed`; boolean, required) — Indicates whether the workflow reached a terminal state. A `succeeded` or `failed` state returns `true`; `pending`, `in_progress`, `action_required`, and `blocked` return `false`.
    - example: `false`
  - `created_at` (`sandbox-registrar-domain-registration-update.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `links` (`sandbox-registrar-domain-registration-update.response.200.result.links`; object, required)
    - `self` (`sandbox-registrar-domain-registration-update.response.200.result.links.self`; string, required) — URL to this status resource.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com/registration-status"`
    - `resource` (`sandbox-registrar-domain-registration-update.response.200.result.links.resource`; string, optional) — URL to the resource affected by the workflow.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com"`
  - `state` (`sandbox-registrar-domain-registration-update.response.200.result.state`; string, required) — Describes the workflow lifecycle state. - `pending`: The workflow awaits processing. - `in_progress`: Processing started. Continue polling `links.self`. An internal deadline limits the duration of this state. - `action_required`: The workflow pauses for user action. See `context` for details. Stop automated polling until the user completes the required action. - `blocked`: A third party, such as the domain extension's registry or a losing registrar, prevents progress. Continue polling because the block may resolve when the third party responds. - `succeeded`: Terminal state. The operation completed successfully. `completed` equals `true`. For registrations, `context.registration` contains the resulting registration resource. - `failed`: Terminal state. The operation failed. `completed` equals `true`. See `error.code` and `error.message` for the reason. Require user review before retrying.
    - one of `"pending"`, `"in_progress"`, `"action_required"`, `"blocked"`, `"succeeded"`, `"failed"` · example: `"in_progress"`
  - `updated_at` (`sandbox-registrar-domain-registration-update.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `context` (`sandbox-registrar-domain-registration-update.response.200.result.context`; object, optional) — Provides workflow-specific data. For domain-centric workflows, `context.domain_name` identifies the workflow subject.
  - `error` (`sandbox-registrar-domain-registration-update.response.200.result.error`; object, optional, nullable) — Provides error details when a workflow reaches the `failed` state, or `null` when there is no error. The workflow type (registration, update, etc.) and underlying registry response determine the specific codes and messages. Workflow error codes differ from immediate HTTP error `errors[].code` values in non-2xx responses. Surface `error.message` to the user for context.
    - `code` (`sandbox-registrar-domain-registration-update.response.200.result.error.code`; string, required) — Machine-readable error code identifying the failure reason.
      - example: `"registry_rejected"`
    - `message` (`sandbox-registrar-domain-registration-update.response.200.result.error.message`; string, required) — Human-readable explanation of the failure. May include registry-specific details.
      - example: `"Registry rejected the request."`
- `success` (`sandbox-registrar-domain-registration-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 202

Update is still processing. This occurs when the operation did not
complete within the synchronous wait window, or when `Prefer: respond-async`
was sent. Poll the URL in `links.self` to track progress.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "completed": false,
    "context": {
      "domain_name": "example.com"
    },
    "created_at": "2025-10-27T10:00:00Z",
    "links": {
      "resource": "/accounts/abc/registrar/registrations/example.com",
      "self": "/accounts/abc/registrar/registrations/example.com/update-status"
    },
    "state": "in_progress",
    "updated_at": "2025-10-27T10:00:10Z"
  },
  "success": true
}
```

Headers:

- `Location` (`sandbox-registrar-domain-registration-update.response.202.header.Location`; string, optional) — URL of the workflow status resource (same as `links.self`).
- `Preference-Applied` (`sandbox-registrar-domain-registration-update.response.202.header.Preference-Applied`; string, optional) — Set to `respond-async` when the server honored the preference.

Body:

- `errors` (`sandbox-registrar-domain-registration-update.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-update.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-update.response.202.errors.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-update.response.202.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-update.response.202.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-domain-registration-update.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-update.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-update.response.202.messages.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-update.response.202.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-update.response.202.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-domain-registration-update.response.202.result`; object, required) — Status of an async registration workflow.
  - `completed` (`sandbox-registrar-domain-registration-update.response.202.result.completed`; boolean, required) — Indicates whether the workflow reached a terminal state. A `succeeded` or `failed` state returns `true`; `pending`, `in_progress`, `action_required`, and `blocked` return `false`.
    - example: `false`
  - `created_at` (`sandbox-registrar-domain-registration-update.response.202.result.created_at`; string, required)
    - format: `date-time`
  - `links` (`sandbox-registrar-domain-registration-update.response.202.result.links`; object, required)
    - `self` (`sandbox-registrar-domain-registration-update.response.202.result.links.self`; string, required) — URL to this status resource.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com/registration-status"`
    - `resource` (`sandbox-registrar-domain-registration-update.response.202.result.links.resource`; string, optional) — URL to the resource affected by the workflow.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com"`
  - `state` (`sandbox-registrar-domain-registration-update.response.202.result.state`; string, required) — Describes the workflow lifecycle state. - `pending`: The workflow awaits processing. - `in_progress`: Processing started. Continue polling `links.self`. An internal deadline limits the duration of this state. - `action_required`: The workflow pauses for user action. See `context` for details. Stop automated polling until the user completes the required action. - `blocked`: A third party, such as the domain extension's registry or a losing registrar, prevents progress. Continue polling because the block may resolve when the third party responds. - `succeeded`: Terminal state. The operation completed successfully. `completed` equals `true`. For registrations, `context.registration` contains the resulting registration resource. - `failed`: Terminal state. The operation failed. `completed` equals `true`. See `error.code` and `error.message` for the reason. Require user review before retrying.
    - one of `"pending"`, `"in_progress"`, `"action_required"`, `"blocked"`, `"succeeded"`, `"failed"` · example: `"in_progress"`
  - `updated_at` (`sandbox-registrar-domain-registration-update.response.202.result.updated_at`; string, required)
    - format: `date-time`
  - `context` (`sandbox-registrar-domain-registration-update.response.202.result.context`; object, optional) — Provides workflow-specific data. For domain-centric workflows, `context.domain_name` identifies the workflow subject.
  - `error` (`sandbox-registrar-domain-registration-update.response.202.result.error`; object, optional, nullable) — Provides error details when a workflow reaches the `failed` state, or `null` when there is no error. The workflow type (registration, update, etc.) and underlying registry response determine the specific codes and messages. Workflow error codes differ from immediate HTTP error `errors[].code` values in non-2xx responses. Surface `error.message` to the user for context.
    - `code` (`sandbox-registrar-domain-registration-update.response.202.result.error.code`; string, required) — Machine-readable error code identifying the failure reason.
      - example: `"registry_rejected"`
    - `message` (`sandbox-registrar-domain-registration-update.response.202.result.error.message`; string, required) — Human-readable explanation of the failure. May include registry-specific details.
      - example: `"Registry rejected the request."`
- `success` (`sandbox-registrar-domain-registration-update.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Update registration failure.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "Domain not found"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`sandbox-registrar-domain-registration-update.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-registration-update.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-registration-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-registration-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar-sandbox/registrations/methods/update/index.md
