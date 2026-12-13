---
title: "List issue automations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List issue automations

Path: API Reference › Observability › Issues › Automations

`GET /accounts/{account_id}/workers/observability/issues/automations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/issues/automations`

List account and service issue automations.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`issues.automations.list.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `service` (`issues.automations.list.query.service`; string, optional)
  - maxLength: `128` · minLength: `1`

## Code samples

### cf CLI

```cf
cf o11y issues automations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/issues/automations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const automations = await client.workers.observability.issues.automations.list({
  account_id: 'account_id',
});

console.log(automations.automations);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
automations = client.workers.observability.issues.automations.list(
    account_id="account_id",
)
print(automations.automations)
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
  automations, err := client.Workers.Observability.Issues.Automations.List(context.TODO(), workers.ObservabilityIssueAutomationListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", automations.Automations)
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
    "automations": [
      {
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
    ]
  },
  "success": true
}
```

- `errors` (`issues.automations.list.response.200.errors`; array of object, required)
  - `message` (`issues.automations.list.response.200.errors.message`; string, required)
- `messages` (`issues.automations.list.response.200.messages`; array of object, required)
  - `message` (`issues.automations.list.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`issues.automations.list.response.200.result`; object, required)
  - `automations` (`issues.automations.list.response.200.result.automations`; array of object, required)
    - `ansPolicyId` (`issues.automations.list.response.200.result.automations.ansPolicyId`; string, required)
    - `created` (`issues.automations.list.response.200.result.automations.created`; number, required)
    - `createdByUserId` (`issues.automations.list.response.200.result.automations.createdByUserId`; string, required, nullable)
    - `enabled` (`issues.automations.list.response.200.result.automations.enabled`; boolean, required)
    - `id` (`issues.automations.list.response.200.result.automations.id`; string, required)
    - `inactivitySeconds` (`issues.automations.list.response.200.result.automations.inactivitySeconds`; number, required, nullable)
    - `name` (`issues.automations.list.response.200.result.automations.name`; string, required)
    - `revision` (`issues.automations.list.response.200.result.automations.revision`; number, required)
    - `scope` (`issues.automations.list.response.200.result.automations.scope`; string, required)
      - one of `"account"`, `"service"`
    - `service` (`issues.automations.list.response.200.result.automations.service`; string, required, nullable)
    - `serviceType` (`issues.automations.list.response.200.result.automations.serviceType`; string, required, nullable)
    - `threshold` (`issues.automations.list.response.200.result.automations.threshold`; number, required, nullable)
    - `triggerType` (`issues.automations.list.response.200.result.automations.triggerType`; string, required)
      - one of `"occurrence_threshold"`, `"recurrence_after_inactivity"`
    - `updated` (`issues.automations.list.response.200.result.automations.updated`; number, required)
    - `updatedByUserId` (`issues.automations.list.response.200.result.automations.updatedByUserId`; string, required, nullable)
- `success` (`issues.automations.list.response.200.success`; boolean, required)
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

- `errors` (`issues.automations.list.response.401.errors`; array of object, required)
  - `message` (`issues.automations.list.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`issues.automations.list.response.401.errors.detail`; string, optional)
- `messages` (`issues.automations.list.response.401.messages`; array of object, required)
  - `message` (`issues.automations.list.response.401.messages.message`; string, required)
- `success` (`issues.automations.list.response.401.success`; boolean, required)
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

- `errors` (`issues.automations.list.response.403.errors`; array of object, required)
  - `message` (`issues.automations.list.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`issues.automations.list.response.403.errors.detail`; string, optional)
- `messages` (`issues.automations.list.response.403.messages`; array of object, required)
  - `message` (`issues.automations.list.response.403.messages.message`; string, required)
- `success` (`issues.automations.list.response.403.success`; boolean, required)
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

- `errors` (`issues.automations.list.response.404.errors`; array of object, required)
  - `message` (`issues.automations.list.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`issues.automations.list.response.404.errors.detail`; string, optional)
- `messages` (`issues.automations.list.response.404.messages`; array of object, required)
  - `message` (`issues.automations.list.response.404.messages.message`; string, required)
- `success` (`issues.automations.list.response.404.success`; boolean, required)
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

- `errors` (`issues.automations.list.response.500.errors`; array of object, required)
  - `message` (`issues.automations.list.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`issues.automations.list.response.500.errors.detail`; string, optional)
- `messages` (`issues.automations.list.response.500.messages`; array of object, required)
  - `message` (`issues.automations.list.response.500.messages.message`; string, required)
- `success` (`issues.automations.list.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/issues/automations/methods/list/index.md
