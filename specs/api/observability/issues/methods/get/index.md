---
title: "Get an issue"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an issue

Path: API Reference › Observability › Issues

`GET /accounts/{account_id}/workers/observability/issues/{issueId}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/issues/{issueId}`

Retrieve an issue.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`issues.get.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `issueId` (`issues.get.path.issueId`; string, required)
  - minLength: `1`

## Code samples

### cf CLI

```cf
cf o11y issues get <issueId>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/issues/$ISSUEID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const issue = await client.workers.observability.issues.get('x', { account_id: 'account_id' });

console.log(issue.issue);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
issue = client.workers.observability.issues.get(
    issue_id="x",
    account_id="account_id",
)
print(issue.issue)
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
  issue, err := client.Workers.Observability.Issues.Get(
    context.TODO(),
    "x",
    workers.ObservabilityIssueGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", issue.Issue)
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
    "issue": {
      "activity": [
        {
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
          "triggerType": "occurrence_threshold",
          "type": "notification"
        }
      ],
      "count": 0,
      "created": 0,
      "fingerprint": "string",
      "firstObserved": 0,
      "id": "string",
      "lastObserved": 0,
      "members": [
        {
          "fingerprint": "string",
          "issueId": "string",
          "title": "string"
        }
      ],
      "service": "string",
      "status": "active",
      "statusUpdated": 0,
      "title": "string",
      "type": "string",
      "updated": 0
    }
  },
  "success": true
}
```

- `errors` (`issues.get.response.200.errors`; array of object, required)
  - `message` (`issues.get.response.200.errors.message`; string, required)
- `messages` (`issues.get.response.200.messages`; array of object, required)
  - `message` (`issues.get.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`issues.get.response.200.result`; object, required)
  - `issue` (`issues.get.response.200.result.issue`; object, required)
    - `activity` (`issues.get.response.200.result.issue.activity`; array of object, required)
      - `created` (`issues.get.response.200.result.issue.activity.created`; number, required)
      - `id` (`issues.get.response.200.result.issue.activity.id`; string, required)
      - `inactivitySeconds` (`issues.get.response.200.result.issue.activity.inactivitySeconds`; number, required, nullable)
      - `initiatedBy` (`issues.get.response.200.result.issue.activity.initiatedBy`; string, required)
        - one of `"automatic"`, `"manual"`
      - `issueCount` (`issues.get.response.200.result.issue.activity.issueCount`; number, required)
      - `issueId` (`issues.get.response.200.result.issue.activity.issueId`; string, required)
      - `lastError` (`issues.get.response.200.result.issue.activity.lastError`; string, required, nullable)
      - `policyId` (`issues.get.response.200.result.issue.activity.policyId`; string, required)
      - `status` (`issues.get.response.200.result.issue.activity.status`; string, required)
        - one of `"pending"`, `"succeeded"`, `"failed"`
      - `terminalAt` (`issues.get.response.200.result.issue.activity.terminalAt`; number, required, nullable)
      - `threshold` (`issues.get.response.200.result.issue.activity.threshold`; number, required, nullable)
      - `type` (`issues.get.response.200.result.issue.activity.type`; string, required)
        - one of `"notification"`
      - `automationId` (`issues.get.response.200.result.issue.activity.automationId`; string, optional)
      - `automationName` (`issues.get.response.200.result.issue.activity.automationName`; string, optional)
      - `automationRevision` (`issues.get.response.200.result.issue.activity.automationRevision`; number, optional)
      - `scope` (`issues.get.response.200.result.issue.activity.scope`; string, optional)
        - one of `"account"`, `"service"`
      - `triggerType` (`issues.get.response.200.result.issue.activity.triggerType`; string, optional)
        - one of `"occurrence_threshold"`, `"recurrence_after_inactivity"`
    - `count` (`issues.get.response.200.result.issue.count`; number, required)
    - `created` (`issues.get.response.200.result.issue.created`; number, required)
    - `firstObserved` (`issues.get.response.200.result.issue.firstObserved`; number, required)
    - `id` (`issues.get.response.200.result.issue.id`; string, required)
    - `lastObserved` (`issues.get.response.200.result.issue.lastObserved`; number, required)
    - `service` (`issues.get.response.200.result.issue.service`; string, required)
    - `status` (`issues.get.response.200.result.issue.status`; string, required)
      - one of `"active"`, `"resolved"`, `"ignored"`
    - `statusUpdated` (`issues.get.response.200.result.issue.statusUpdated`; number, required)
    - `title` (`issues.get.response.200.result.issue.title`; string, required)
    - `updated` (`issues.get.response.200.result.issue.updated`; number, required)
    - `fingerprint` (`issues.get.response.200.result.issue.fingerprint`; string, optional)
    - `members` (`issues.get.response.200.result.issue.members`; array of object, optional)
      - `fingerprint` (`issues.get.response.200.result.issue.members.fingerprint`; string, required)
      - `issueId` (`issues.get.response.200.result.issue.members.issueId`; string, required)
      - `title` (`issues.get.response.200.result.issue.members.title`; string, required)
    - `type` (`issues.get.response.200.result.issue.type`; string, optional)
- `success` (`issues.get.response.200.success`; boolean, required)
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

- `errors` (`issues.get.response.401.errors`; array of object, required)
  - `message` (`issues.get.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`issues.get.response.401.errors.detail`; string, optional)
- `messages` (`issues.get.response.401.messages`; array of object, required)
  - `message` (`issues.get.response.401.messages.message`; string, required)
- `success` (`issues.get.response.401.success`; boolean, required)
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

- `errors` (`issues.get.response.403.errors`; array of object, required)
  - `message` (`issues.get.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`issues.get.response.403.errors.detail`; string, optional)
- `messages` (`issues.get.response.403.messages`; array of object, required)
  - `message` (`issues.get.response.403.messages.message`; string, required)
- `success` (`issues.get.response.403.success`; boolean, required)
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

- `errors` (`issues.get.response.404.errors`; array of object, required)
  - `message` (`issues.get.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`issues.get.response.404.errors.detail`; string, optional)
- `messages` (`issues.get.response.404.messages`; array of object, required)
  - `message` (`issues.get.response.404.messages.message`; string, required)
- `success` (`issues.get.response.404.success`; boolean, required)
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

- `errors` (`issues.get.response.500.errors`; array of object, required)
  - `message` (`issues.get.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`issues.get.response.500.errors.detail`; string, optional)
- `messages` (`issues.get.response.500.messages`; array of object, required)
  - `message` (`issues.get.response.500.messages.message`; string, required)
- `success` (`issues.get.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/issues/methods/get/index.md
