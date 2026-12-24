---
title: "Cancel Registration Contacts Update"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Cancel Registration Contacts Update

Path: API Reference › Registrar Sandbox › Registrations › Contacts

`POST /accounts/{account_id}/registrar-sandbox/registrations/{domain_name}/contacts/update-cancel`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar-sandbox/registrations/{domain_name}/contacts/update-cancel`

Cancels an active contact update workflow while it is awaiting Change of
Registrant approval. Send this request without a body.

When cancellation finishes, the workflow has `state: failed`,
`completed: true`, `context.cor_status: cancelled`, and
`error.code: cor_cancelled`. The requested contact changes are not applied.

If cancellation is still being finalized, the response is `202 Accepted`.
Poll the workflow using the URL in `links.self` of the workflow response.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`sandbox-registrar-domain-registration-contacts-cancel-update.path.account_id`; string, required) — Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `domain_name` (`sandbox-registrar-domain-registration-contacts-cancel-update.path.domain_name`; string, required) — Fully qualified name of the registered domain.
  - example: `"example.com"`

## Code samples

### cf CLI

```cf
cf registrar-sandbox registrations contacts cancel-update <domain-name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar-sandbox/registrations/$DOMAIN_NAME/contacts/update-cancel \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Cancellation completed during the wait.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "completed": true,
    "context": {
      "cor_required": true,
      "cor_status": "cancelled",
      "domain_name": "example.com"
    },
    "created_at": "2026-11-02T10:00:00Z",
    "error": {
      "code": "cor_cancelled",
      "message": "The Change of Registrant request was cancelled"
    },
    "links": {
      "resource": "/accounts/023e105f4ecef8ad9ca31a8372d0c353/registrar/registrations/example.com/contacts",
      "self": "/accounts/023e105f4ecef8ad9ca31a8372d0c353/registrar/registrations/example.com/contacts/update-status"
    },
    "state": "failed",
    "updated_at": "2026-11-02T10:05:01Z"
  },
  "success": true
}
```

- `errors` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.errors.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.messages.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result`; object, required) — Status of an async registration workflow.
  - `completed` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.completed`; boolean, required) — Indicates whether the workflow reached a terminal state. A `succeeded` or `failed` state returns `true`; `pending`, `in_progress`, `action_required`, and `blocked` return `false`.
    - example: `false`
  - `context` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.context`; object, required)
    - `cor_required` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.context.cor_required`; boolean, required) — Whether this update requires Change of Registrant approval.
    - `domain_name` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.context.domain_name`; string, required) — Provides a fully qualified domain name (FQDN), including the extension (e.g., `example.com`, `mybrand.app`). The domain name uniquely identifies a registration. Cloudflare permits only one registration per domain, making the domain name a natural idempotency key for registration requests.
      - example: `"example.com"`
    - `confirmation_sent_to` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.context.confirmation_sent_to`; array of string, optional) — Email addresses that received a confirmation request. Present while approval is pending.
      - format: `email`
    - `cor_expires_at` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.context.cor_expires_at`; string, optional) — Deadline for all required approvals. Present while approval is pending.
      - format: `date-time`
    - `cor_status` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.context.cor_status`; string, optional) — Approval status, when available. `pending` means at least one recipient must still approve. `verified` means all required recipients approved; check `result.state` for the update outcome.
      - one of `"pending"`, `"verified"`, `"failed"`, `"cancelled"`
  - `created_at` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `links` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.links`; object, required)
    - `self` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.links.self`; string, required) — URL to this status resource.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com/registration-status"`
    - `resource` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.links.resource`; string, optional) — URL to the resource affected by the workflow.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com"`
  - `state` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.state`; string, required) — Describes the workflow lifecycle state. - `pending`: The workflow awaits processing. - `in_progress`: Processing started. Continue polling `links.self`. An internal deadline limits the duration of this state. - `action_required`: The workflow pauses for user action. See `context` for details. Stop automated polling until the user completes the required action. - `blocked`: A third party, such as the domain extension's registry or a losing registrar, prevents progress. Continue polling because the block may resolve when the third party responds. - `succeeded`: Terminal state. The operation completed successfully. `completed` equals `true`. For registrations, `context.registration` contains the resulting registration resource. - `failed`: Terminal state. The operation failed. `completed` equals `true`. See `error.code` and `error.message` for the reason. Require user review before retrying.
    - one of `"pending"`, `"in_progress"`, `"action_required"`, `"blocked"`, `"succeeded"`, `"failed"` · example: `"in_progress"`
  - `updated_at` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `error` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.error`; object, optional, nullable) — Provides error details when a workflow reaches the `failed` state, or `null` when there is no error. The workflow type (registration, update, etc.) and underlying registry response determine the specific codes and messages. Workflow error codes differ from immediate HTTP error `errors[].code` values in non-2xx responses. Surface `error.message` to the user for context.
    - `code` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.error.code`; string, required) — Machine-readable error code identifying the failure reason.
      - example: `"registry_rejected"`
    - `message` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.result.error.message`; string, required) — Human-readable explanation of the failure. May include registry-specific details.
      - example: `"Registry rejected the request."`
- `success` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 202

Cancellation was accepted and the workflow has not reached a terminal state.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "completed": false,
    "context": {
      "cor_required": true,
      "cor_status": "cancelled",
      "domain_name": "example.com"
    },
    "created_at": "2026-11-02T10:00:00Z",
    "error": null,
    "links": {
      "resource": "/accounts/023e105f4ecef8ad9ca31a8372d0c353/registrar/registrations/example.com/contacts",
      "self": "/accounts/023e105f4ecef8ad9ca31a8372d0c353/registrar/registrations/example.com/contacts/update-status"
    },
    "state": "action_required",
    "updated_at": "2026-11-02T10:05:00Z"
  },
  "success": true
}
```

Headers:

- `Location` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.header.Location`; string, optional) — Path to the contact update status resource (same as `result.links.self`).

Body:

- `errors` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.errors.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.messages.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result`; object, required) — Status of an async registration workflow.
  - `completed` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.completed`; boolean, required) — Indicates whether the workflow reached a terminal state. A `succeeded` or `failed` state returns `true`; `pending`, `in_progress`, `action_required`, and `blocked` return `false`.
    - example: `false`
  - `context` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.context`; object, required)
    - `cor_required` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.context.cor_required`; boolean, required) — Whether this update requires Change of Registrant approval.
    - `domain_name` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.context.domain_name`; string, required) — Provides a fully qualified domain name (FQDN), including the extension (e.g., `example.com`, `mybrand.app`). The domain name uniquely identifies a registration. Cloudflare permits only one registration per domain, making the domain name a natural idempotency key for registration requests.
      - example: `"example.com"`
    - `confirmation_sent_to` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.context.confirmation_sent_to`; array of string, optional) — Email addresses that received a confirmation request. Present while approval is pending.
      - format: `email`
    - `cor_expires_at` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.context.cor_expires_at`; string, optional) — Deadline for all required approvals. Present while approval is pending.
      - format: `date-time`
    - `cor_status` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.context.cor_status`; string, optional) — Approval status, when available. `pending` means at least one recipient must still approve. `verified` means all required recipients approved; check `result.state` for the update outcome.
      - one of `"pending"`, `"verified"`, `"failed"`, `"cancelled"`
  - `created_at` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.created_at`; string, required)
    - format: `date-time`
  - `links` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.links`; object, required)
    - `self` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.links.self`; string, required) — URL to this status resource.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com/registration-status"`
    - `resource` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.links.resource`; string, optional) — URL to the resource affected by the workflow.
      - example: `"/accounts/{account_id}/registrar/registrations/example.com"`
  - `state` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.state`; string, required) — Describes the workflow lifecycle state. - `pending`: The workflow awaits processing. - `in_progress`: Processing started. Continue polling `links.self`. An internal deadline limits the duration of this state. - `action_required`: The workflow pauses for user action. See `context` for details. Stop automated polling until the user completes the required action. - `blocked`: A third party, such as the domain extension's registry or a losing registrar, prevents progress. Continue polling because the block may resolve when the third party responds. - `succeeded`: Terminal state. The operation completed successfully. `completed` equals `true`. For registrations, `context.registration` contains the resulting registration resource. - `failed`: Terminal state. The operation failed. `completed` equals `true`. See `error.code` and `error.message` for the reason. Require user review before retrying.
    - one of `"pending"`, `"in_progress"`, `"action_required"`, `"blocked"`, `"succeeded"`, `"failed"` · example: `"in_progress"`
  - `updated_at` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.updated_at`; string, required)
    - format: `date-time`
  - `error` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.error`; object, optional, nullable) — Provides error details when a workflow reaches the `failed` state, or `null` when there is no error. The workflow type (registration, update, etc.) and underlying registry response determine the specific codes and messages. Workflow error codes differ from immediate HTTP error `errors[].code` values in non-2xx responses. Surface `error.message` to the user for context.
    - `code` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.error.code`; string, required) — Machine-readable error code identifying the failure reason.
      - example: `"registry_rejected"`
    - `message` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.result.error.message`; string, required) — Human-readable explanation of the failure. May include registry-specific details.
      - example: `"Registry rejected the request."`
- `success` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 404

The domain was not found in the account's Cloudflare registrations or has no active API contact update.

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

- `errors` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.404.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 409

The active contact update is not awaiting Change of Registrant approval and cannot be cancelled.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "The contact update is not awaiting CoR approval"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.409.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.409.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.409.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 422

Invalid domain name.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "Invalid domain name"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.422.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.422.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.422.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-registration-contacts-cancel-update.response.422.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar-sandbox/registrations/contacts/methods/cancel-update/index.md
