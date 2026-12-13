---
title: "List detected issues"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List detected issues

Path: API Reference › Observability › Issues

`GET /accounts/{account_id}/workers/observability/issues`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/issues`

List detected issues.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`issues.list.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`issues.list.query.page`; integer, optional)
  - minimum: `1`
- `perPage` (`issues.list.query.perPage`; integer, optional)
  - maximum: `100` · minimum: `1`
- `order` (`issues.list.query.order`; string, optional)
  - one of `"asc"`, `"desc"`
- `orderBy` (`issues.list.query.orderBy`; string, optional)
  - one of `"id"`, `"service"`, `"title"`, `"type"`, `"status"`, `"statusUpdated"`, `"count"`, `"firstObserved"`, `"lastObserved"`, `"created"`, `"updated"`
- `search` (`issues.list.query.search`; string, optional)
  - maxLength: `256`
- `service` (`issues.list.query.service`; string, optional)
- `type` (`issues.list.query.type`; string, optional)
  - maxLength: `32` · minLength: `1`
- `status` (`issues.list.query.status`; string, optional)
  - one of `"active"`, `"resolved"`, `"ignored"`

## Code samples

### cf CLI

```cf
cf o11y issues list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/issues \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const issueListResponse of client.workers.observability.issues.list({
  account_id: 'account_id',
})) {
  console.log(issueListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
page = client.workers.observability.issues.list(
    account_id="account_id",
)
page = page.result[0]
print(page.id)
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
  page, err := client.Workers.Observability.Issues.List(context.TODO(), workers.ObservabilityIssueListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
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
  "result": [
    {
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
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0,
    "total_pages": 0
  },
  "success": true
}
```

- `errors` (`issues.list.response.200.errors`; array of object, required)
  - `message` (`issues.list.response.200.errors.message`; string, required)
- `messages` (`issues.list.response.200.messages`; array of object, required)
  - `message` (`issues.list.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`issues.list.response.200.result`; array of object, required)
  - `activity` (`issues.list.response.200.result.activity`; array of object, required)
    - `created` (`issues.list.response.200.result.activity.created`; number, required)
    - `id` (`issues.list.response.200.result.activity.id`; string, required)
    - `inactivitySeconds` (`issues.list.response.200.result.activity.inactivitySeconds`; number, required, nullable)
    - `initiatedBy` (`issues.list.response.200.result.activity.initiatedBy`; string, required)
      - one of `"automatic"`, `"manual"`
    - `issueCount` (`issues.list.response.200.result.activity.issueCount`; number, required)
    - `issueId` (`issues.list.response.200.result.activity.issueId`; string, required)
    - `lastError` (`issues.list.response.200.result.activity.lastError`; string, required, nullable)
    - `policyId` (`issues.list.response.200.result.activity.policyId`; string, required)
    - `status` (`issues.list.response.200.result.activity.status`; string, required)
      - one of `"pending"`, `"succeeded"`, `"failed"`
    - `terminalAt` (`issues.list.response.200.result.activity.terminalAt`; number, required, nullable)
    - `threshold` (`issues.list.response.200.result.activity.threshold`; number, required, nullable)
    - `type` (`issues.list.response.200.result.activity.type`; string, required)
      - one of `"notification"`
    - `automationId` (`issues.list.response.200.result.activity.automationId`; string, optional)
    - `automationName` (`issues.list.response.200.result.activity.automationName`; string, optional)
    - `automationRevision` (`issues.list.response.200.result.activity.automationRevision`; number, optional)
    - `scope` (`issues.list.response.200.result.activity.scope`; string, optional)
      - one of `"account"`, `"service"`
    - `triggerType` (`issues.list.response.200.result.activity.triggerType`; string, optional)
      - one of `"occurrence_threshold"`, `"recurrence_after_inactivity"`
  - `count` (`issues.list.response.200.result.count`; number, required)
  - `created` (`issues.list.response.200.result.created`; number, required)
  - `firstObserved` (`issues.list.response.200.result.firstObserved`; number, required)
  - `id` (`issues.list.response.200.result.id`; string, required)
  - `lastObserved` (`issues.list.response.200.result.lastObserved`; number, required)
  - `service` (`issues.list.response.200.result.service`; string, required)
  - `status` (`issues.list.response.200.result.status`; string, required)
    - one of `"active"`, `"resolved"`, `"ignored"`
  - `statusUpdated` (`issues.list.response.200.result.statusUpdated`; number, required)
  - `title` (`issues.list.response.200.result.title`; string, required)
  - `updated` (`issues.list.response.200.result.updated`; number, required)
  - `fingerprint` (`issues.list.response.200.result.fingerprint`; string, optional)
  - `members` (`issues.list.response.200.result.members`; array of object, optional)
    - `fingerprint` (`issues.list.response.200.result.members.fingerprint`; string, required)
    - `issueId` (`issues.list.response.200.result.members.issueId`; string, required)
    - `title` (`issues.list.response.200.result.members.title`; string, required)
  - `type` (`issues.list.response.200.result.type`; string, optional)
- `result_info` (`issues.list.response.200.result_info`; object, required)
  - `count` (`issues.list.response.200.result_info.count`; number, required)
  - `page` (`issues.list.response.200.result_info.page`; number, required)
  - `per_page` (`issues.list.response.200.result_info.per_page`; number, required)
  - `total_count` (`issues.list.response.200.result_info.total_count`; number, required)
  - `total_pages` (`issues.list.response.200.result_info.total_pages`; number, required)
- `success` (`issues.list.response.200.success`; boolean, required)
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

- `errors` (`issues.list.response.401.errors`; array of object, required)
  - `message` (`issues.list.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`issues.list.response.401.errors.detail`; string, optional)
- `messages` (`issues.list.response.401.messages`; array of object, required)
  - `message` (`issues.list.response.401.messages.message`; string, required)
- `success` (`issues.list.response.401.success`; boolean, required)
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

- `errors` (`issues.list.response.403.errors`; array of object, required)
  - `message` (`issues.list.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`issues.list.response.403.errors.detail`; string, optional)
- `messages` (`issues.list.response.403.messages`; array of object, required)
  - `message` (`issues.list.response.403.messages.message`; string, required)
- `success` (`issues.list.response.403.success`; boolean, required)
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

- `errors` (`issues.list.response.404.errors`; array of object, required)
  - `message` (`issues.list.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`issues.list.response.404.errors.detail`; string, optional)
- `messages` (`issues.list.response.404.messages`; array of object, required)
  - `message` (`issues.list.response.404.messages.message`; string, required)
- `success` (`issues.list.response.404.success`; boolean, required)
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

- `errors` (`issues.list.response.500.errors`; array of object, required)
  - `message` (`issues.list.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`issues.list.response.500.errors.detail`; string, optional)
- `messages` (`issues.list.response.500.messages`; array of object, required)
  - `message` (`issues.list.response.500.messages.message`; string, required)
- `success` (`issues.list.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/issues/methods/list/index.md
