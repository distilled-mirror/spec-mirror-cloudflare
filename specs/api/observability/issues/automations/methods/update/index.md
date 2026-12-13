---
title: "Update an issue automation"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an issue automation

Path: API Reference › Observability › Issues › Automations

`PUT /accounts/{account_id}/workers/observability/issues/automations/{automationId}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/issues/automations/{automationId}`

Replace an issue automation configuration.

Accepted token permissions (at least one required): `Observability Write`, `Workers Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`issues.automations.update.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `automationId` (`issues.automations.update.path.automationId`; string, required)
  - minLength: `1`

## Request body

_Required._

- `policyId` (`issues.automations.update.policyId`; string, required)
  - maxLength: `200` · minLength: `1`
- `afterInactivitySeconds` (`issues.automations.update.afterInactivitySeconds`; integer, optional)
  - maximum: `31536000` · minimum: `3600`
- `afterOccurrences` (`issues.automations.update.afterOccurrences`; integer, optional)
  - maximum: `9007199254740991` · minimum: `1`
- `enabled` (`issues.automations.update.enabled`; boolean, optional)
- `name` (`issues.automations.update.name`; string, optional)
  - maxLength: `200` · minLength: `1`
- `service` (`issues.automations.update.service`; string, optional)
  - maxLength: `128` · minLength: `1`

## Example request

```json
{
  "afterInactivitySeconds": 3600,
  "afterOccurrences": 1,
  "enabled": true,
  "name": "string",
  "policyId": "string",
  "service": "string"
}
```

## Code samples

### cf CLI

```cf
cf o11y issues automations update <automationId> \
    --policy-id <policy-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/issues/automations/$AUTOMATIONID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"policyId":"<policyId>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const automation = await client.workers.observability.issues.automations.update('x', {
  account_id: 'account_id',
  policyId: 'x',
});

console.log(automation.automation);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
automation = client.workers.observability.issues.automations.update(
    automation_id="x",
    account_id="account_id",
    policy_id="x",
)
print(automation.automation)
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
  automation, err := client.Workers.Observability.Issues.Automations.Update(
    context.TODO(),
    "x",
    workers.ObservabilityIssueAutomationUpdateParams{
      AccountID: cloudflare.F("account_id"),
      PolicyID: cloudflare.F("x"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", automation.Automation)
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
    "automation": {
      "ansPolicyId": "string",
      "created": 0,
      "createdByUserId": "string",
      "enabled": true,
      "id": "string",
      "inactivitySeconds": 0,
      "name": "string",
      "revision": 0,
      "scope": "account",
      "service": "string",
      "serviceType": "string",
      "threshold": 0,
      "triggerType": "occurrence_threshold",
      "updated": 0,
      "updatedByUserId": "string"
    }
  },
  "success": true
}
```

- `errors` (`issues.automations.update.response.200.errors`; array of object, required)
  - `message` (`issues.automations.update.response.200.errors.message`; string, required)
- `messages` (`issues.automations.update.response.200.messages`; array of object, required)
  - `message` (`issues.automations.update.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`issues.automations.update.response.200.result`; object, required)
  - `automation` (`issues.automations.update.response.200.result.automation`; object, required)
    - `ansPolicyId` (`issues.automations.update.response.200.result.automation.ansPolicyId`; string, required)
    - `created` (`issues.automations.update.response.200.result.automation.created`; number, required)
    - `createdByUserId` (`issues.automations.update.response.200.result.automation.createdByUserId`; string, required, nullable)
    - `enabled` (`issues.automations.update.response.200.result.automation.enabled`; boolean, required)
    - `id` (`issues.automations.update.response.200.result.automation.id`; string, required)
    - `inactivitySeconds` (`issues.automations.update.response.200.result.automation.inactivitySeconds`; number, required, nullable)
    - `name` (`issues.automations.update.response.200.result.automation.name`; string, required)
    - `revision` (`issues.automations.update.response.200.result.automation.revision`; number, required)
    - `scope` (`issues.automations.update.response.200.result.automation.scope`; string, required)
      - one of `"account"`, `"service"`
    - `service` (`issues.automations.update.response.200.result.automation.service`; string, required, nullable)
    - `serviceType` (`issues.automations.update.response.200.result.automation.serviceType`; string, required, nullable)
    - `threshold` (`issues.automations.update.response.200.result.automation.threshold`; number, required, nullable)
    - `triggerType` (`issues.automations.update.response.200.result.automation.triggerType`; string, required)
      - one of `"occurrence_threshold"`, `"recurrence_after_inactivity"`
    - `updated` (`issues.automations.update.response.200.result.automation.updated`; number, required)
    - `updatedByUserId` (`issues.automations.update.response.200.result.automation.updatedByUserId`; string, required, nullable)
- `success` (`issues.automations.update.response.200.success`; boolean, required)
  - one of `true`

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

- `errors` (`issues.automations.update.response.401.errors`; array of object, required)
  - `message` (`issues.automations.update.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`issues.automations.update.response.401.errors.detail`; string, optional)
- `messages` (`issues.automations.update.response.401.messages`; array of object, required)
  - `message` (`issues.automations.update.response.401.messages.message`; string, required)
- `success` (`issues.automations.update.response.401.success`; boolean, required)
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

- `errors` (`issues.automations.update.response.403.errors`; array of object, required)
  - `message` (`issues.automations.update.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`issues.automations.update.response.403.errors.detail`; string, optional)
- `messages` (`issues.automations.update.response.403.messages`; array of object, required)
  - `message` (`issues.automations.update.response.403.messages.message`; string, required)
- `success` (`issues.automations.update.response.403.success`; boolean, required)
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

- `errors` (`issues.automations.update.response.404.errors`; array of object, required)
  - `message` (`issues.automations.update.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`issues.automations.update.response.404.errors.detail`; string, optional)
- `messages` (`issues.automations.update.response.404.messages`; array of object, required)
  - `message` (`issues.automations.update.response.404.messages.message`; string, required)
- `success` (`issues.automations.update.response.404.success`; boolean, required)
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

- `errors` (`issues.automations.update.response.500.errors`; array of object, required)
  - `message` (`issues.automations.update.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`issues.automations.update.response.500.errors.detail`; string, optional)
- `messages` (`issues.automations.update.response.500.messages`; array of object, required)
  - `message` (`issues.automations.update.response.500.messages.message`; string, required)
- `success` (`issues.automations.update.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/issues/automations/methods/update/index.md
