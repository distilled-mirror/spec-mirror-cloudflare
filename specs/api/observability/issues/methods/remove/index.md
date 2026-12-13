---
title: "Remove an issue group member"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Remove an issue group member

Path: API Reference › Observability › Issues

`DELETE /accounts/{account_id}/workers/observability/issues/groups/{groupId}/members/{issueId}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/issues/groups/{groupId}/members/{issueId}`

Remove an issue from a group, dissolving the group when fewer than two members remain.

Accepted token permissions (at least one required): `Observability Write`, `Workers Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`issues.groups.members.remove.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `groupId` (`issues.groups.members.remove.path.groupId`; string, required)
  - minLength: `1`
- `issueId` (`issues.groups.members.remove.path.issueId`; string, required)
  - minLength: `1`

## Code samples

### cf CLI

```cf
cf o11y issues remove <issueId> \
    --group-id <group-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/issues/groups/$GROUPID/members/$ISSUEID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const issue = await client.workers.observability.issues.remove('x', {
  account_id: 'account_id',
  groupId: 'x',
});

console.log(issue.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
issue = client.workers.observability.issues.remove(
    issue_id="x",
    account_id="account_id",
    group_id="x",
)
print(issue.id)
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
  issue, err := client.Workers.Observability.Issues.Remove(
    context.TODO(),
    "x",
    "x",
    workers.ObservabilityIssueRemoveParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", issue.ID)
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
  },
  "success": true
}
```

- `errors` (`issues.groups.members.remove.response.200.errors`; array of object, required)
  - `message` (`issues.groups.members.remove.response.200.errors.message`; string, required)
- `messages` (`issues.groups.members.remove.response.200.messages`; array of object, required)
  - `message` (`issues.groups.members.remove.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`issues.groups.members.remove.response.200.result`; object, required, nullable)
  - `count` (`issues.groups.members.remove.response.200.result.count`; number, required)
  - `created` (`issues.groups.members.remove.response.200.result.created`; number, required)
  - `firstObserved` (`issues.groups.members.remove.response.200.result.firstObserved`; number, required)
  - `id` (`issues.groups.members.remove.response.200.result.id`; string, required)
  - `lastObserved` (`issues.groups.members.remove.response.200.result.lastObserved`; number, required)
  - `service` (`issues.groups.members.remove.response.200.result.service`; string, required)
  - `status` (`issues.groups.members.remove.response.200.result.status`; string, required)
    - one of `"active"`, `"resolved"`, `"ignored"`
  - `statusUpdated` (`issues.groups.members.remove.response.200.result.statusUpdated`; number, required)
  - `title` (`issues.groups.members.remove.response.200.result.title`; string, required)
  - `updated` (`issues.groups.members.remove.response.200.result.updated`; number, required)
  - `fingerprint` (`issues.groups.members.remove.response.200.result.fingerprint`; string, optional)
  - `members` (`issues.groups.members.remove.response.200.result.members`; array of object, optional)
    - `fingerprint` (`issues.groups.members.remove.response.200.result.members.fingerprint`; string, required)
    - `issueId` (`issues.groups.members.remove.response.200.result.members.issueId`; string, required)
    - `title` (`issues.groups.members.remove.response.200.result.members.title`; string, required)
  - `type` (`issues.groups.members.remove.response.200.result.type`; string, optional)
- `success` (`issues.groups.members.remove.response.200.success`; boolean, required)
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

- `errors` (`issues.groups.members.remove.response.400.errors`; array of object, required)
  - `message` (`issues.groups.members.remove.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`issues.groups.members.remove.response.400.errors.detail`; string, optional)
- `messages` (`issues.groups.members.remove.response.400.messages`; array of object, required)
  - `message` (`issues.groups.members.remove.response.400.messages.message`; string, required)
- `success` (`issues.groups.members.remove.response.400.success`; boolean, required)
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

- `errors` (`issues.groups.members.remove.response.401.errors`; array of object, required)
  - `message` (`issues.groups.members.remove.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`issues.groups.members.remove.response.401.errors.detail`; string, optional)
- `messages` (`issues.groups.members.remove.response.401.messages`; array of object, required)
  - `message` (`issues.groups.members.remove.response.401.messages.message`; string, required)
- `success` (`issues.groups.members.remove.response.401.success`; boolean, required)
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

- `errors` (`issues.groups.members.remove.response.403.errors`; array of object, required)
  - `message` (`issues.groups.members.remove.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`issues.groups.members.remove.response.403.errors.detail`; string, optional)
- `messages` (`issues.groups.members.remove.response.403.messages`; array of object, required)
  - `message` (`issues.groups.members.remove.response.403.messages.message`; string, required)
- `success` (`issues.groups.members.remove.response.403.success`; boolean, required)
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

- `errors` (`issues.groups.members.remove.response.404.errors`; array of object, required)
  - `message` (`issues.groups.members.remove.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`issues.groups.members.remove.response.404.errors.detail`; string, optional)
- `messages` (`issues.groups.members.remove.response.404.messages`; array of object, required)
  - `message` (`issues.groups.members.remove.response.404.messages.message`; string, required)
- `success` (`issues.groups.members.remove.response.404.success`; boolean, required)
  - one of `false`

### 409

Conflict

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Conflict"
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

- `errors` (`issues.groups.members.remove.response.409.errors`; array of object, required)
  - `message` (`issues.groups.members.remove.response.409.errors.message`; string, required)
    - one of `"Conflict"`
  - `detail` (`issues.groups.members.remove.response.409.errors.detail`; string, optional)
- `messages` (`issues.groups.members.remove.response.409.messages`; array of object, required)
  - `message` (`issues.groups.members.remove.response.409.messages.message`; string, required)
- `success` (`issues.groups.members.remove.response.409.success`; boolean, required)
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

- `errors` (`issues.groups.members.remove.response.500.errors`; array of object, required)
  - `message` (`issues.groups.members.remove.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`issues.groups.members.remove.response.500.errors.detail`; string, optional)
- `messages` (`issues.groups.members.remove.response.500.messages`; array of object, required)
  - `message` (`issues.groups.members.remove.response.500.messages.message`; string, required)
- `success` (`issues.groups.members.remove.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/issues/methods/remove/index.md
