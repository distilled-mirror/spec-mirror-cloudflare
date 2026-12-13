---
title: "Modify an issue"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Modify an issue

Path: API Reference › Observability › Issues

`PATCH /accounts/{account_id}/workers/observability/issues/{issueId}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/issues/{issueId}`

Modify an issue status or group title.

Accepted token permissions (at least one required): `Observability Write`, `Workers Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`issues.patch.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `issueId` (`issues.patch.path.issueId`; string, required)
  - minLength: `1`

## Request body

_Required._

Modify an issue status or group title.

- `status` (`issues.patch.status`; string, optional)
  - one of `"active"`, `"resolved"`, `"ignored"`
- `title` (`issues.patch.title`; string, optional)
  - maxLength: `128` · minLength: `1`

## Example request

```json
{
  "status": "active",
  "title": "string"
}
```

## Code samples

### cf CLI

```cf
cf o11y issues update <issueId>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/issues/$ISSUEID \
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

const issue = await client.workers.observability.issues.update('x', { account_id: 'account_id' });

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
issue = client.workers.observability.issues.update(
    issue_id="x",
    account_id="account_id",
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
  issue, err := client.Workers.Observability.Issues.Update(
    context.TODO(),
    "x",
    workers.ObservabilityIssueUpdateParams{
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

- `errors` (`issues.patch.response.200.errors`; array of object, required)
  - `message` (`issues.patch.response.200.errors.message`; string, required)
- `messages` (`issues.patch.response.200.messages`; array of object, required)
  - `message` (`issues.patch.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`issues.patch.response.200.result`; object, required)
  - `count` (`issues.patch.response.200.result.count`; number, required)
  - `created` (`issues.patch.response.200.result.created`; number, required)
  - `firstObserved` (`issues.patch.response.200.result.firstObserved`; number, required)
  - `id` (`issues.patch.response.200.result.id`; string, required)
  - `lastObserved` (`issues.patch.response.200.result.lastObserved`; number, required)
  - `service` (`issues.patch.response.200.result.service`; string, required)
  - `status` (`issues.patch.response.200.result.status`; string, required)
    - one of `"active"`, `"resolved"`, `"ignored"`
  - `statusUpdated` (`issues.patch.response.200.result.statusUpdated`; number, required)
  - `title` (`issues.patch.response.200.result.title`; string, required)
  - `updated` (`issues.patch.response.200.result.updated`; number, required)
  - `fingerprint` (`issues.patch.response.200.result.fingerprint`; string, optional)
  - `members` (`issues.patch.response.200.result.members`; array of object, optional)
    - `fingerprint` (`issues.patch.response.200.result.members.fingerprint`; string, required)
    - `issueId` (`issues.patch.response.200.result.members.issueId`; string, required)
    - `title` (`issues.patch.response.200.result.members.title`; string, required)
  - `type` (`issues.patch.response.200.result.type`; string, optional)
- `success` (`issues.patch.response.200.success`; boolean, required)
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

- `errors` (`issues.patch.response.400.errors`; array of object, required)
  - `message` (`issues.patch.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`issues.patch.response.400.errors.detail`; string, optional)
- `messages` (`issues.patch.response.400.messages`; array of object, required)
  - `message` (`issues.patch.response.400.messages.message`; string, required)
- `success` (`issues.patch.response.400.success`; boolean, required)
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

- `errors` (`issues.patch.response.401.errors`; array of object, required)
  - `message` (`issues.patch.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`issues.patch.response.401.errors.detail`; string, optional)
- `messages` (`issues.patch.response.401.messages`; array of object, required)
  - `message` (`issues.patch.response.401.messages.message`; string, required)
- `success` (`issues.patch.response.401.success`; boolean, required)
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

- `errors` (`issues.patch.response.403.errors`; array of object, required)
  - `message` (`issues.patch.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`issues.patch.response.403.errors.detail`; string, optional)
- `messages` (`issues.patch.response.403.messages`; array of object, required)
  - `message` (`issues.patch.response.403.messages.message`; string, required)
- `success` (`issues.patch.response.403.success`; boolean, required)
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

- `errors` (`issues.patch.response.404.errors`; array of object, required)
  - `message` (`issues.patch.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`issues.patch.response.404.errors.detail`; string, optional)
- `messages` (`issues.patch.response.404.messages`; array of object, required)
  - `message` (`issues.patch.response.404.messages.message`; string, required)
- `success` (`issues.patch.response.404.success`; boolean, required)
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

- `errors` (`issues.patch.response.500.errors`; array of object, required)
  - `message` (`issues.patch.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`issues.patch.response.500.errors.detail`; string, optional)
- `messages` (`issues.patch.response.500.messages`; array of object, required)
  - `message` (`issues.patch.response.500.messages.message`; string, required)
- `success` (`issues.patch.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/issues/methods/update/index.md
