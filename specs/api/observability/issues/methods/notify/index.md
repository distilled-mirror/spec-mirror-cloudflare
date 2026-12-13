---
title: "Notify about an issue"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Notify about an issue

Path: API Reference › Observability › Issues

`POST /accounts/{account_id}/workers/observability/issues/{issueId}/notification-runs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/issues/{issueId}/notification-runs`

Send the issue to one ANS policy, or every matching Real-Time Issue policy when no policy ID is provided.

Accepted token permissions (at least one required): `Observability Write`, `Workers Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`issues.notificationRuns.create.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `issueId` (`issues.notificationRuns.create.path.issueId`; string, required)
  - minLength: `1`

## Request body

_Required._

- `policyId` (`issues.notificationRuns.create.policyId`; string, optional)
  - maxLength: `200` · minLength: `1`

## Example request

```json
{
  "policyId": "string"
}
```

## Code samples

### cf CLI

```cf
cf o11y issues notify <issueId>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/issues/$ISSUEID/notification-runs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const response = await client.workers.observability.issues.notify('x', {
  account_id: 'account_id',
});

console.log(response.run);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
response = client.workers.observability.issues.notify(
    issue_id="x",
    account_id="account_id",
)
print(response.run)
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
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  response, err := client.Workers.Observability.Issues.Notify(
    context.TODO(),
    "x",
    workers.ObservabilityIssueNotifyParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Run)
}

```

## Responses

### 200

Successful request

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "Successful request"
    }
  ],
  "result": {
    "run": {
      "automationId": "string",
      "automationName": "string",
      "automationRevision": 0,
      "created": 0,
      "id": "string",
      "inactivitySeconds": 0,
      "initiatedBy": "automatic",
      "issueCount": 0,
      "issueId": "string",
      "lastError": "string",
      "policyId": "string",
      "scope": "account",
      "status": "pending",
      "terminalAt": 0,
      "threshold": 0,
      "triggerType": "occurrence_threshold"
    }
  },
  "success": true
}
```

- `errors` (`issues.notificationRuns.create.response.200.errors`; array of object, required)
  - `message` (`issues.notificationRuns.create.response.200.errors.message`; string, required)
- `messages` (`issues.notificationRuns.create.response.200.messages`; array of object, required)
  - `message` (`issues.notificationRuns.create.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`issues.notificationRuns.create.response.200.result`; object, required)
  - `run` (`issues.notificationRuns.create.response.200.result.run`; object, required)
    - `created` (`issues.notificationRuns.create.response.200.result.run.created`; number, required)
    - `id` (`issues.notificationRuns.create.response.200.result.run.id`; string, required)
    - `inactivitySeconds` (`issues.notificationRuns.create.response.200.result.run.inactivitySeconds`; number, required, nullable)
    - `initiatedBy` (`issues.notificationRuns.create.response.200.result.run.initiatedBy`; string, required)
      - one of `"automatic"`, `"manual"`
    - `issueCount` (`issues.notificationRuns.create.response.200.result.run.issueCount`; number, required)
    - `issueId` (`issues.notificationRuns.create.response.200.result.run.issueId`; string, required)
    - `lastError` (`issues.notificationRuns.create.response.200.result.run.lastError`; string, required, nullable)
    - `policyId` (`issues.notificationRuns.create.response.200.result.run.policyId`; string, required)
    - `status` (`issues.notificationRuns.create.response.200.result.run.status`; string, required)
      - one of `"pending"`, `"succeeded"`, `"failed"`
    - `terminalAt` (`issues.notificationRuns.create.response.200.result.run.terminalAt`; number, required, nullable)
    - `threshold` (`issues.notificationRuns.create.response.200.result.run.threshold`; number, required, nullable)
    - `automationId` (`issues.notificationRuns.create.response.200.result.run.automationId`; string, optional)
    - `automationName` (`issues.notificationRuns.create.response.200.result.run.automationName`; string, optional)
    - `automationRevision` (`issues.notificationRuns.create.response.200.result.run.automationRevision`; number, optional)
    - `scope` (`issues.notificationRuns.create.response.200.result.run.scope`; string, optional)
      - one of `"account"`, `"service"`
    - `triggerType` (`issues.notificationRuns.create.response.200.result.run.triggerType`; string, optional)
      - one of `"occurrence_threshold"`, `"recurrence_after_inactivity"`
- `success` (`issues.notificationRuns.create.response.200.success`; boolean, required)
  - one of `true`

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Bad Request"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`issues.notificationRuns.create.response.400.errors`; array of object, required)
  - `message` (`issues.notificationRuns.create.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`issues.notificationRuns.create.response.400.errors.detail`; string, optional)
- `messages` (`issues.notificationRuns.create.response.400.messages`; array of object, required)
  - `message` (`issues.notificationRuns.create.response.400.messages.message`; string, required)
- `success` (`issues.notificationRuns.create.response.400.success`; boolean, required)
  - one of `false`

### 401

Unauthorized

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Unauthorized"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`issues.notificationRuns.create.response.401.errors`; array of object, required)
  - `message` (`issues.notificationRuns.create.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`issues.notificationRuns.create.response.401.errors.detail`; string, optional)
- `messages` (`issues.notificationRuns.create.response.401.messages`; array of object, required)
  - `message` (`issues.notificationRuns.create.response.401.messages.message`; string, required)
- `success` (`issues.notificationRuns.create.response.401.success`; boolean, required)
  - one of `false`

### 403

Forbidden

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Forbidden"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`issues.notificationRuns.create.response.403.errors`; array of object, required)
  - `message` (`issues.notificationRuns.create.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`issues.notificationRuns.create.response.403.errors.detail`; string, optional)
- `messages` (`issues.notificationRuns.create.response.403.messages`; array of object, required)
  - `message` (`issues.notificationRuns.create.response.403.messages.message`; string, required)
- `success` (`issues.notificationRuns.create.response.403.success`; boolean, required)
  - one of `false`

### 404

Not found

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Not found"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`issues.notificationRuns.create.response.404.errors`; array of object, required)
  - `message` (`issues.notificationRuns.create.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`issues.notificationRuns.create.response.404.errors.detail`; string, optional)
- `messages` (`issues.notificationRuns.create.response.404.messages`; array of object, required)
  - `message` (`issues.notificationRuns.create.response.404.messages.message`; string, required)
- `success` (`issues.notificationRuns.create.response.404.success`; boolean, required)
  - one of `false`

### 500

Internal error

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Internal error"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`issues.notificationRuns.create.response.500.errors`; array of object, required)
  - `message` (`issues.notificationRuns.create.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`issues.notificationRuns.create.response.500.errors.detail`; string, optional)
- `messages` (`issues.notificationRuns.create.response.500.messages`; array of object, required)
  - `message` (`issues.notificationRuns.create.response.500.messages.message`; string, required)
- `success` (`issues.notificationRuns.create.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/issues/methods/notify/index.md
