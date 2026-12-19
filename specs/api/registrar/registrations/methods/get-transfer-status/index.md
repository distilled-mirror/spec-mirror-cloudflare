---
title: "Get Transfer Status"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Transfer Status

Path: API Reference › Registrar › Registrations

`GET /accounts/{account_id}/registrar/registrations/{domain_name}/transfer-in-status`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar/registrations/{domain_name}/transfer-in-status`

Returns the current status of a domain transfer workflow.

Use this endpoint to poll transfer progress after initiating a transfer
with `POST /accounts/{account_id}/registrar/registrations/{domain_name}/transfer-in`.
The URL is provided in the `links.self` field of the transfer response.

### Transfer timelines
Transfers typically take 1–10 days due to ICANN-mandated approval windows.

### Workflow states

**Terminal states:** `succeeded` and `failed` are terminal and always
have `completed: true`.

**Non-terminal states:**
- `in_progress`: Transfer has been submitted to the registry and is being
  processed. Continue polling.
- `blocked`: The workflow is waiting on the losing registrar or registry
  to release the domain. This is the **most common state** for transfers
  and is entirely normal — it means the ICANN transfer approval window is
  in effect. The losing registrar has up to 5 days to approve or reject.
  Continue polling with longer intervals (e.g., every 30–60 minutes).
- `action_required`: The user needs to take action (e.g., the FOA email
  needs to be accepted). See `context` for details on what is needed.
- `pending`: Transfer workflow created but not yet started processing.

### Polling guidance
Adjust your polling interval based on the current workflow state:
- `pending` or `in_progress`: Poll every 30 seconds.
- `blocked`: The transfer is waiting on a third party (e.g., losing
  registrar approval). Poll every 30–60 minutes.
- `action_required`: Stop polling. The workflow will not advance until
  the user takes action. Check `context` for details on what is needed.
- `succeeded` or `failed`: Terminal — stop polling.

Accepted token permissions (at least one required): `Registrar Domains Admin`, `Registrar Domains Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`registrar-domain-transfer-get-status.path.account_id`; string, required) — Cloudflare account ID. Required for all Registrar API operations.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `domain_name` (`registrar-domain-transfer-get-status.path.domain_name`; string, required) — Provides a fully qualified domain name (FQDN), including the extension (e.g., `example.com`, `mybrand.app`). The domain name uniquely identifies a registration. Cloudflare permits only one registration per domain, making the domain name a natural idempotency key for registration requests.
  - example: `"example.com"`

## Code samples

### cf CLI

```cf
cf registrar registrations get-transfer-status <domain-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar/registrations/$DOMAIN_NAME/transfer-in-status \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const workflowStatus = await client.registrar.transferInStatus.get('example.com', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(workflowStatus.completed);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
workflow_status = client.registrar.transfer_in_status.get(
    domain_name="example.com",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(workflow_status.completed)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/registrar"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  workflowStatus, err := client.Registrar.TransferInStatus.Get(
    context.TODO(),
    "example.com",
    registrar.TransferInStatusGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", workflowStatus.Completed)
}

```

## Responses

### 200

Transfer workflow status.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "completed": false,
    "context": {
      "domain_name": "example.com",
      "foa_required": true,
      "transfer_status": "awaiting_foa"
    },
    "created_at": "2025-10-27T10:00:00Z",
    "links": {
      "resource": "/accounts/abc/registrar/registrations/example.com",
      "self": "/accounts/abc/registrar/registrations/example.com/transfer-in-status"
    },
    "state": "action_required",
    "updated_at": "2025-10-27T12:00:00Z"
  },
  "success": true
}
```

- `errors` (`registrar-domain-transfer-get-status.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`registrar-domain-transfer-get-status.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`registrar-domain-transfer-get-status.response.200.errors.message`; string, required)
  - `source` (`registrar-domain-transfer-get-status.response.200.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`registrar-domain-transfer-get-status.response.200.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`registrar-domain-transfer-get-status.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`registrar-domain-transfer-get-status.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`registrar-domain-transfer-get-status.response.200.messages.message`; string, required)
  - `source` (`registrar-domain-transfer-get-status.response.200.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`registrar-domain-transfer-get-status.response.200.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`registrar-domain-transfer-get-status.response.200.result`; object, required) — Status of an async registration workflow.
  - `completed` (`registrar-domain-transfer-get-status.response.200.result.completed`; boolean, required) — Indicates whether the workflow reached a terminal state. A `succeeded` or `failed` state returns `true`; `pending`, `in_progress`, `action_required`, and `blocked` return `false`.
    - example: `false`
  - `created_at` (`registrar-domain-transfer-get-status.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `links` (`registrar-domain-transfer-get-status.response.200.result.links`; object, required)
    - `self` (`registrar-domain-transfer-get-status.response.200.result.links.self`; string, required) — URL to this status resource.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com/registration-status"`
    - `resource` (`registrar-domain-transfer-get-status.response.200.result.links.resource`; string, optional) — URL to the resource affected by the workflow.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com"`
  - `state` (`registrar-domain-transfer-get-status.response.200.result.state`; string, required) — Describes the workflow lifecycle state. - `pending`: The workflow awaits processing. - `in_progress`: Processing started. Continue polling `links.self`. An internal deadline limits the duration of this state. - `action_required`: The workflow pauses for user action. See `context` for details. Stop automated polling until the user completes the required action. - `blocked`: A third party, such as the domain extension's registry or a losing registrar, prevents progress. Continue polling because the block may resolve when the third party responds. - `succeeded`: Terminal state. The operation completed successfully. `completed` equals `true`. For registrations, `context.registration` contains the resulting registration resource. - `failed`: Terminal state. The operation failed. `completed` equals `true`. See `error.code` and `error.message` for the reason. Require user review before retrying.
    - one of `"pending"`, `"in_progress"`, `"action_required"`, `"blocked"`, `"succeeded"`, `"failed"` · example: `"in_progress"`
  - `updated_at` (`registrar-domain-transfer-get-status.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `context` (`registrar-domain-transfer-get-status.response.200.result.context`; object, optional) — Provides workflow-specific data. For domain-centric workflows, `context.domain_name` identifies the workflow subject.
  - `error` (`registrar-domain-transfer-get-status.response.200.result.error`; object, optional, nullable) — Provides error details when a workflow reaches the `failed` state, or `null` when there is no error. The workflow type (registration, update, etc.) and underlying registry response determine the specific codes and messages. Workflow error codes differ from immediate HTTP error `errors[].code` values in non-2xx responses. Surface `error.message` to the user for context.
    - `code` (`registrar-domain-transfer-get-status.response.200.result.error.code`; string, required) — Machine-readable error code identifying the failure reason.
      - example: `"registry_rejected"`
    - `message` (`registrar-domain-transfer-get-status.response.200.result.error.message`; string, required) — Human-readable explanation of the failure. May include registry-specific details.
      - example: `"Registry rejected the request."`
- `success` (`registrar-domain-transfer-get-status.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get transfer status failure.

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

- `errors` (`registrar-domain-transfer-get-status.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`registrar-domain-transfer-get-status.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`registrar-domain-transfer-get-status.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`registrar-domain-transfer-get-status.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar/registrations/methods/get-transfer-status/index.md
