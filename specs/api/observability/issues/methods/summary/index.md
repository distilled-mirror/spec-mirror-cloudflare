---
title: "Summarize detected issues"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Summarize detected issues

Path: API Reference › Observability › Issues

`GET /accounts/{account_id}/workers/observability/issues/summary`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/issues/summary`

Retrieve aggregate issue counts for the account.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`issues.summary.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `service` (`issues.summary.query.service`; string, optional)

## Code samples

### cf CLI

```cf
cf o11y issues summary
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/issues/summary \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const response = await client.workers.observability.issues.summary({ account_id: 'account_id' });

console.log(response.activeIssues);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
response = client.workers.observability.issues.summary(
    account_id="account_id",
)
print(response.active_issues)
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
  response, err := client.Workers.Observability.Issues.Summary(context.TODO(), workers.ObservabilityIssueSummaryParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ActiveIssues)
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
    "activeIssues": 0,
    "activeOccurrences": 0,
    "lastIssue": 0,
    "resolvedIssues": 0
  },
  "success": true
}
```

- `errors` (`issues.summary.response.200.errors`; array of object, required)
  - `message` (`issues.summary.response.200.errors.message`; string, required)
- `messages` (`issues.summary.response.200.messages`; array of object, required)
  - `message` (`issues.summary.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`issues.summary.response.200.result`; object, required)
  - `activeIssues` (`issues.summary.response.200.result.activeIssues`; number, required)
  - `activeOccurrences` (`issues.summary.response.200.result.activeOccurrences`; number, required)
  - `lastIssue` (`issues.summary.response.200.result.lastIssue`; number, required, nullable)
  - `resolvedIssues` (`issues.summary.response.200.result.resolvedIssues`; number, required)
- `success` (`issues.summary.response.200.success`; boolean, required)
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

- `errors` (`issues.summary.response.401.errors`; array of object, required)
  - `message` (`issues.summary.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`issues.summary.response.401.errors.detail`; string, optional)
- `messages` (`issues.summary.response.401.messages`; array of object, required)
  - `message` (`issues.summary.response.401.messages.message`; string, required)
- `success` (`issues.summary.response.401.success`; boolean, required)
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

- `errors` (`issues.summary.response.403.errors`; array of object, required)
  - `message` (`issues.summary.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`issues.summary.response.403.errors.detail`; string, optional)
- `messages` (`issues.summary.response.403.messages`; array of object, required)
  - `message` (`issues.summary.response.403.messages.message`; string, required)
- `success` (`issues.summary.response.403.success`; boolean, required)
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

- `errors` (`issues.summary.response.404.errors`; array of object, required)
  - `message` (`issues.summary.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`issues.summary.response.404.errors.detail`; string, optional)
- `messages` (`issues.summary.response.404.messages`; array of object, required)
  - `message` (`issues.summary.response.404.messages.message`; string, required)
- `success` (`issues.summary.response.404.success`; boolean, required)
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

- `errors` (`issues.summary.response.500.errors`; array of object, required)
  - `message` (`issues.summary.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`issues.summary.response.500.errors.detail`; string, optional)
- `messages` (`issues.summary.response.500.messages`; array of object, required)
  - `message` (`issues.summary.response.500.messages.message`; string, required)
- `success` (`issues.summary.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/issues/methods/summary/index.md
