---
title: "Get Registration Status"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Registration Status

Path: API Reference › Registrar Sandbox › Registrations

`GET /accounts/{account_id}/registrar-sandbox/registrations/{domain_name}/registration-status`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar-sandbox/registrations/{domain_name}/registration-status`

Returns the current status of a domain registration workflow.

Use this endpoint to poll for completion when the POST response
returned `202 Accepted`. The URL is provided in the `links.self`
field of the workflow status response.

Poll this endpoint until the workflow reaches a terminal state or a
state that requires user attention.

**Terminal states:** `succeeded` and `failed` are terminal and always
have `completed: true`.

**Non-terminal states:**
- `action_required` has `completed: false` and will not resolve on its
  own. The workflow is paused pending user intervention.
- `blocked` has `completed: false` and indicates the workflow is waiting
  on a third party such as the extension registry or losing registrar.
  Continue polling while informing the user of the delay.

Use increasing backoff between polls. When `state: blocked`, use a
longer polling interval and do not poll indefinitely.

A naive polling loop that only checks `completed` can run indefinitely
when `state: action_required`. Break explicitly on `action_required`:

```js
let status;
do {
  await new Promise(r => setTimeout(r, 2000));
  status = await cloudflare.request({
    method: 'GET',
    path: reg.result.links.self,
  });
} while (
  !status.result.completed &&
  status.result.state !== 'action_required'
);

if (status.result.state === 'action_required') {
  // Surface context.action and context.confirmation_sent_to to the user.
  // Do not re-submit the registration request.
}
```

Accepted token permissions (at least one required): `Registrar Sandbox Domains Read`, `Registrar Sandbox Domains Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`sandbox-registrar-domain-registration-get-status.path.account_id`; string, required) — Cloudflare account ID. Required for all Registrar API operations.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `domain_name` (`sandbox-registrar-domain-registration-get-status.path.domain_name`; string, required) — Provides a fully qualified domain name (FQDN), including the extension (e.g., `example.com`, `mybrand.app`). The domain name uniquely identifies a registration. Cloudflare permits only one registration per domain, making the domain name a natural idempotency key for registration requests.
  - example: `"example.com"`

## Code samples

### cf CLI

```cf
cf registrar-sandbox registrations get-registration-status <domain-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar-sandbox/registrations/$DOMAIN_NAME/registration-status \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const registrationStatus = await client.registrarSandbox.registrationStatus.get('example.com', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(registrationStatus.completed);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
registration_status = client.registrar_sandbox.registration_status.get(
    domain_name="example.com",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(registration_status.completed)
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
  registrationStatus, err := client.RegistrarSandbox.RegistrationStatus.Get(
    context.TODO(),
    "example.com",
    registrar_sandbox.RegistrationStatusGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", registrationStatus.Completed)
}

```

## Responses

### 200

Registration workflow status.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "completed": false,
    "context": {
      "action": "registrant_email_confirmation_pending",
      "confirmation_sent_to": "a***@example.com",
      "domain_name": "example.com"
    },
    "created_at": "2025-10-27T10:00:00Z",
    "links": {
      "resource": "/accounts/abc/registrar/registrations/example.com",
      "self": "/accounts/abc/registrar/registrations/example.com/registration-status"
    },
    "state": "action_required",
    "updated_at": "2025-10-27T10:01:00Z"
  },
  "success": true
}
```

- `errors` (`sandbox-registrar-domain-registration-get-status.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-get-status.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-get-status.response.200.errors.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-get-status.response.200.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-get-status.response.200.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-domain-registration-get-status.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-get-status.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-get-status.response.200.messages.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-get-status.response.200.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-get-status.response.200.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-domain-registration-get-status.response.200.result`; object, required) — Status of an async registration workflow.
  - `completed` (`sandbox-registrar-domain-registration-get-status.response.200.result.completed`; boolean, required) — Indicates whether the workflow reached a terminal state. A `succeeded` or `failed` state returns `true`; `pending`, `in_progress`, `action_required`, and `blocked` return `false`.
    - example: `false`
  - `created_at` (`sandbox-registrar-domain-registration-get-status.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `links` (`sandbox-registrar-domain-registration-get-status.response.200.result.links`; object, required)
    - `self` (`sandbox-registrar-domain-registration-get-status.response.200.result.links.self`; string, required) — URL to this status resource.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com/registration-status"`
    - `resource` (`sandbox-registrar-domain-registration-get-status.response.200.result.links.resource`; string, optional) — URL to the resource affected by the workflow.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com"`
  - `state` (`sandbox-registrar-domain-registration-get-status.response.200.result.state`; string, required) — Describes the workflow lifecycle state. - `pending`: The workflow awaits processing. - `in_progress`: Processing started. Continue polling `links.self`. An internal deadline limits the duration of this state. - `action_required`: The workflow pauses for user action. See `context` for details. Stop automated polling until the user completes the required action. - `blocked`: A third party, such as the domain extension's registry or a losing registrar, prevents progress. Continue polling because the block may resolve when the third party responds. - `succeeded`: Terminal state. The operation completed successfully. `completed` equals `true`. For registrations, `context.registration` contains the resulting registration resource. - `failed`: Terminal state. The operation failed. `completed` equals `true`. See `error.code` and `error.message` for the reason. Require user review before retrying.
    - one of `"pending"`, `"in_progress"`, `"action_required"`, `"blocked"`, `"succeeded"`, `"failed"` · example: `"in_progress"`
  - `updated_at` (`sandbox-registrar-domain-registration-get-status.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `context` (`sandbox-registrar-domain-registration-get-status.response.200.result.context`; object, optional) — Provides workflow-specific data. For domain-centric workflows, `context.domain_name` identifies the workflow subject.
  - `error` (`sandbox-registrar-domain-registration-get-status.response.200.result.error`; object, optional, nullable) — Provides error details when a workflow reaches the `failed` state, or `null` when there is no error. The workflow type (registration, update, etc.) and underlying registry response determine the specific codes and messages. Workflow error codes differ from immediate HTTP error `errors[].code` values in non-2xx responses. Surface `error.message` to the user for context.
    - `code` (`sandbox-registrar-domain-registration-get-status.response.200.result.error.code`; string, required) — Machine-readable error code identifying the failure reason.
      - example: `"registry_rejected"`
    - `message` (`sandbox-registrar-domain-registration-get-status.response.200.result.error.message`; string, required) — Human-readable explanation of the failure. May include registry-specific details.
      - example: `"Registry rejected the request."`
- `success` (`sandbox-registrar-domain-registration-get-status.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get status failure.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "No workflow found for example.com"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`sandbox-registrar-domain-registration-get-status.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-registration-get-status.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-registration-get-status.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-registration-get-status.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar-sandbox/registrations/methods/get-registration-status/index.md
