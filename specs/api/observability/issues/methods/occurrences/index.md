---
title: "List issue occurrences"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List issue occurrences

Path: API Reference › Observability › Issues

`GET /accounts/{account_id}/workers/observability/issues/{issueId}/occurrences`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/issues/{issueId}/occurrences`

List the retained error occurrences grouped into an issue, newest first.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`issues.occurrences.list.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `issueId` (`issues.occurrences.list.path.issueId`; string, required) — Issue ID returned by the issues API.
  - minLength: `1`

## Query parameters

- `cursor` (`issues.occurrences.list.query.cursor`; string, optional) — Opaque cursor returned in result_info.cursors.after.
  - maxLength: `512` · minLength: `1`
- `per_page` (`issues.occurrences.list.query.per_page`; integer, optional)
  - maximum: `100` · minimum: `1`

## Code samples

### cf CLI

```cf
cf o11y issues occurrences <issueId>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/issues/$ISSUEID/occurrences \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const response = await client.workers.observability.issues.occurrences('x', {
  account_id: 'account_id',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
response = client.workers.observability.issues.occurrences(
    issue_id="x",
    account_id="account_id",
)
print(response)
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
  response, err := client.Workers.Observability.Issues.Occurrences(
    context.TODO(),
    "x",
    workers.ObservabilityIssueOccurrencesParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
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
      "context": {
        "account": "string",
        "session": "string",
        "user": "string"
      },
      "error": {
        "handled": true,
        "mechanism": "structured-log",
        "message": "string",
        "name": "string",
        "signature": "string",
        "stack": "string"
      },
      "id": "string",
      "invocation": {
        "batchSize": 0,
        "cron": "string",
        "id": "string",
        "jsrpcMethod": "string",
        "mailFrom": "string",
        "method": "string",
        "path": "string",
        "queue": "string",
        "rawSize": 0,
        "rayId": "string",
        "rcptTo": "string",
        "scheduledTime": 0,
        "spanId": "string",
        "statusCode": 0,
        "traceId": "string",
        "type": "string",
        "url": "string",
        "websocketCloseCode": 0,
        "websocketEvent": "string"
      },
      "request": {
        "headers": {
          "property1": "string",
          "property2": "string"
        }
      },
      "timestamp": 0,
      "trail": [
        {
          "level": "string",
          "message": "string",
          "timestamp": 0,
          "type": "log"
        }
      ],
      "worker": {
        "dispatchNamespace": "string",
        "entrypoint": "string",
        "executionModel": "string",
        "scriptName": "string",
        "scriptTags": [
          "string"
        ],
        "scriptVersion": {
          "id": "string",
          "tag": "string"
        }
      }
    }
  ],
  "result_info": {
    "count": 0,
    "cursors": {
      "after": "string"
    },
    "per_page": 1
  },
  "success": true
}
```

- `errors` (`issues.occurrences.list.response.200.errors`; array of object, required)
  - `message` (`issues.occurrences.list.response.200.errors.message`; string, required)
- `messages` (`issues.occurrences.list.response.200.messages`; array of object, required)
  - `message` (`issues.occurrences.list.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`issues.occurrences.list.response.200.result`; array of object, required)
  - `error` (`issues.occurrences.list.response.200.result.error`; object, required)
    - `handled` (`issues.occurrences.list.response.200.result.error.handled`; boolean, required)
    - `mechanism` (`issues.occurrences.list.response.200.result.error.mechanism`; string, required)
      - one of `"structured-log"`, `"error-log"`, `"stack-log"`, `"http-status"`, `"exception"`, `"outcome"`
    - `message` (`issues.occurrences.list.response.200.result.error.message`; string, required)
    - `name` (`issues.occurrences.list.response.200.result.error.name`; string, required)
    - `signature` (`issues.occurrences.list.response.200.result.error.signature`; string, required)
    - `stack` (`issues.occurrences.list.response.200.result.error.stack`; string, optional)
  - `id` (`issues.occurrences.list.response.200.result.id`; string, required) — Unique occurrence ID.
  - `invocation` (`issues.occurrences.list.response.200.result.invocation`; object, required)
    - `id` (`issues.occurrences.list.response.200.result.invocation.id`; string, required) — Worker invocation request ID.
    - `traceId` (`issues.occurrences.list.response.200.result.invocation.traceId`; string, required)
    - `type` (`issues.occurrences.list.response.200.result.invocation.type`; string, required)
    - `batchSize` (`issues.occurrences.list.response.200.result.invocation.batchSize`; number, optional)
    - `cron` (`issues.occurrences.list.response.200.result.invocation.cron`; string, optional)
    - `jsrpcMethod` (`issues.occurrences.list.response.200.result.invocation.jsrpcMethod`; string, optional)
    - `mailFrom` (`issues.occurrences.list.response.200.result.invocation.mailFrom`; string, optional)
    - `method` (`issues.occurrences.list.response.200.result.invocation.method`; string, optional)
    - `path` (`issues.occurrences.list.response.200.result.invocation.path`; string, optional)
    - `queue` (`issues.occurrences.list.response.200.result.invocation.queue`; string, optional)
    - `rawSize` (`issues.occurrences.list.response.200.result.invocation.rawSize`; number, optional)
    - `rayId` (`issues.occurrences.list.response.200.result.invocation.rayId`; string, optional)
    - `rcptTo` (`issues.occurrences.list.response.200.result.invocation.rcptTo`; string, optional)
    - `scheduledTime` (`issues.occurrences.list.response.200.result.invocation.scheduledTime`; number, optional)
    - `spanId` (`issues.occurrences.list.response.200.result.invocation.spanId`; string, optional)
    - `statusCode` (`issues.occurrences.list.response.200.result.invocation.statusCode`; integer, optional)
      - minimum: `0`
    - `url` (`issues.occurrences.list.response.200.result.invocation.url`; string, optional) — Redacted request URL without query parameters.
    - `websocketCloseCode` (`issues.occurrences.list.response.200.result.invocation.websocketCloseCode`; number, optional)
    - `websocketEvent` (`issues.occurrences.list.response.200.result.invocation.websocketEvent`; string, optional)
  - `timestamp` (`issues.occurrences.list.response.200.result.timestamp`; number, required) — Occurrence timestamp as Unix epoch milliseconds.
  - `trail` (`issues.occurrences.list.response.200.result.trail`; array\<any of\>, required)
    - every option has:
      - `timestamp` (`<option>.timestamp`; number, required)
    - any of the following, each adding:
      - `object` (`issues.occurrences.list.response.200.result.trail.1`)
        - `level` (`issues.occurrences.list.response.200.result.trail.1.level`; string, required)
        - `message` (`issues.occurrences.list.response.200.result.trail.1.message`; string, required)
        - `type` (`issues.occurrences.list.response.200.result.trail.1.type`; string, required)
          - one of `"log"`
      - `object` (`issues.occurrences.list.response.200.result.trail.2`)
        - `name` (`issues.occurrences.list.response.200.result.trail.2.name`; string, required)
        - `ongoing` (`issues.occurrences.list.response.200.result.trail.2.ongoing`; boolean, required)
        - `spanId` (`issues.occurrences.list.response.200.result.trail.2.spanId`; string, required)
        - `type` (`issues.occurrences.list.response.200.result.trail.2.type`; string, required)
          - one of `"span"`
        - `parentSpanId` (`issues.occurrences.list.response.200.result.trail.2.parentSpanId`; string, optional)
  - `worker` (`issues.occurrences.list.response.200.result.worker`; object, required)
    - `executionModel` (`issues.occurrences.list.response.200.result.worker.executionModel`; string, required)
    - `scriptName` (`issues.occurrences.list.response.200.result.worker.scriptName`; string, required)
    - `scriptTags` (`issues.occurrences.list.response.200.result.worker.scriptTags`; array of string, required)
    - `dispatchNamespace` (`issues.occurrences.list.response.200.result.worker.dispatchNamespace`; string, optional)
    - `entrypoint` (`issues.occurrences.list.response.200.result.worker.entrypoint`; string, optional)
    - `scriptVersion` (`issues.occurrences.list.response.200.result.worker.scriptVersion`; object, optional)
      - `id` (`issues.occurrences.list.response.200.result.worker.scriptVersion.id`; string, required)
      - `tag` (`issues.occurrences.list.response.200.result.worker.scriptVersion.tag`; string, optional)
  - `context` (`issues.occurrences.list.response.200.result.context`; object, optional)
    - `account` (`issues.occurrences.list.response.200.result.context.account`; string, optional)
    - `session` (`issues.occurrences.list.response.200.result.context.session`; string, optional)
    - `user` (`issues.occurrences.list.response.200.result.context.user`; string, optional)
  - `request` (`issues.occurrences.list.response.200.result.request`; object, optional)
    - `headers` (`issues.occurrences.list.response.200.result.request.headers`; map of string, required)
- `result_info` (`issues.occurrences.list.response.200.result_info`; object, required)
  - `count` (`issues.occurrences.list.response.200.result_info.count`; integer, required)
    - minimum: `0`
  - `cursors` (`issues.occurrences.list.response.200.result_info.cursors`; object, required)
    - `after` (`issues.occurrences.list.response.200.result_info.cursors.after`; string, required, nullable)
  - `per_page` (`issues.occurrences.list.response.200.result_info.per_page`; integer, required)
    - minimum: `1`
- `success` (`issues.occurrences.list.response.200.success`; boolean, required)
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

- `errors` (`issues.occurrences.list.response.400.errors`; array of object, required)
  - `message` (`issues.occurrences.list.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`issues.occurrences.list.response.400.errors.detail`; string, optional)
- `messages` (`issues.occurrences.list.response.400.messages`; array of object, required)
  - `message` (`issues.occurrences.list.response.400.messages.message`; string, required)
- `success` (`issues.occurrences.list.response.400.success`; boolean, required)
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

- `errors` (`issues.occurrences.list.response.401.errors`; array of object, required)
  - `message` (`issues.occurrences.list.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`issues.occurrences.list.response.401.errors.detail`; string, optional)
- `messages` (`issues.occurrences.list.response.401.messages`; array of object, required)
  - `message` (`issues.occurrences.list.response.401.messages.message`; string, required)
- `success` (`issues.occurrences.list.response.401.success`; boolean, required)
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

- `errors` (`issues.occurrences.list.response.403.errors`; array of object, required)
  - `message` (`issues.occurrences.list.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`issues.occurrences.list.response.403.errors.detail`; string, optional)
- `messages` (`issues.occurrences.list.response.403.messages`; array of object, required)
  - `message` (`issues.occurrences.list.response.403.messages.message`; string, required)
- `success` (`issues.occurrences.list.response.403.success`; boolean, required)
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

- `errors` (`issues.occurrences.list.response.404.errors`; array of object, required)
  - `message` (`issues.occurrences.list.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`issues.occurrences.list.response.404.errors.detail`; string, optional)
- `messages` (`issues.occurrences.list.response.404.messages`; array of object, required)
  - `message` (`issues.occurrences.list.response.404.messages.message`; string, required)
- `success` (`issues.occurrences.list.response.404.success`; boolean, required)
  - one of `false`

### 429

Too many requests

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Too many requests"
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

- `errors` (`issues.occurrences.list.response.429.errors`; array of object, required)
  - `message` (`issues.occurrences.list.response.429.errors.message`; string, required)
    - one of `"Too many requests"`
  - `detail` (`issues.occurrences.list.response.429.errors.detail`; string, optional)
- `messages` (`issues.occurrences.list.response.429.messages`; array of object, required)
  - `message` (`issues.occurrences.list.response.429.messages.message`; string, required)
- `success` (`issues.occurrences.list.response.429.success`; boolean, required)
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

- `errors` (`issues.occurrences.list.response.500.errors`; array of object, required)
  - `message` (`issues.occurrences.list.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`issues.occurrences.list.response.500.errors.detail`; string, optional)
- `messages` (`issues.occurrences.list.response.500.messages`; array of object, required)
  - `message` (`issues.occurrences.list.response.500.messages.message`; string, required)
- `success` (`issues.occurrences.list.response.500.success`; boolean, required)
  - one of `false`

### 504

Gateway timeout

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Gateway timeout"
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

- `errors` (`issues.occurrences.list.response.504.errors`; array of object, required)
  - `message` (`issues.occurrences.list.response.504.errors.message`; string, required)
    - one of `"Gateway timeout"`
  - `detail` (`issues.occurrences.list.response.504.errors.detail`; string, optional)
- `messages` (`issues.occurrences.list.response.504.messages`; array of object, required)
  - `message` (`issues.occurrences.list.response.504.messages.message`; string, required)
- `success` (`issues.occurrences.list.response.504.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/issues/methods/occurrences/index.md
