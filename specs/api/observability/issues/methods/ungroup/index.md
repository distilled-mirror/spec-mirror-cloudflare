---
title: "Dissolve an issue group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Dissolve an issue group

Path: API Reference › Observability › Issues

`DELETE /accounts/{account_id}/workers/observability/issues/groups/{groupId}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/issues/groups/{groupId}`

Dissolve an issue group and restore its members as standalone issues.

Accepted token permissions (at least one required): `Observability Write`, `Workers Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`issues.groups.delete.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `groupId` (`issues.groups.delete.path.groupId`; string, required)
  - minLength: `1`

## Code samples

### cf CLI

```cf
cf o11y issues ungroup <groupId>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/issues/groups/$GROUPID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const response = await client.workers.observability.issues.ungroup('x', {
  account_id: 'account_id',
});

console.log(response.deleted);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
response = client.workers.observability.issues.ungroup(
    group_id="x",
    account_id="account_id",
)
print(response.deleted)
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
  response, err := client.Workers.Observability.Issues.Ungroup(
    context.TODO(),
    "x",
    workers.ObservabilityIssueUngroupParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Deleted)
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
    "deleted": true
  },
  "success": true
}
```

- `errors` (`issues.groups.delete.response.200.errors`; array of object, required)
  - `message` (`issues.groups.delete.response.200.errors.message`; string, required)
- `messages` (`issues.groups.delete.response.200.messages`; array of object, required)
  - `message` (`issues.groups.delete.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`issues.groups.delete.response.200.result`; object, required)
  - `deleted` (`issues.groups.delete.response.200.result.deleted`; boolean, required)
    - one of `true`
- `success` (`issues.groups.delete.response.200.success`; boolean, required)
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

- `errors` (`issues.groups.delete.response.401.errors`; array of object, required)
  - `message` (`issues.groups.delete.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`issues.groups.delete.response.401.errors.detail`; string, optional)
- `messages` (`issues.groups.delete.response.401.messages`; array of object, required)
  - `message` (`issues.groups.delete.response.401.messages.message`; string, required)
- `success` (`issues.groups.delete.response.401.success`; boolean, required)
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

- `errors` (`issues.groups.delete.response.403.errors`; array of object, required)
  - `message` (`issues.groups.delete.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`issues.groups.delete.response.403.errors.detail`; string, optional)
- `messages` (`issues.groups.delete.response.403.messages`; array of object, required)
  - `message` (`issues.groups.delete.response.403.messages.message`; string, required)
- `success` (`issues.groups.delete.response.403.success`; boolean, required)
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

- `errors` (`issues.groups.delete.response.404.errors`; array of object, required)
  - `message` (`issues.groups.delete.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`issues.groups.delete.response.404.errors.detail`; string, optional)
- `messages` (`issues.groups.delete.response.404.messages`; array of object, required)
  - `message` (`issues.groups.delete.response.404.messages.message`; string, required)
- `success` (`issues.groups.delete.response.404.success`; boolean, required)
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

- `errors` (`issues.groups.delete.response.500.errors`; array of object, required)
  - `message` (`issues.groups.delete.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`issues.groups.delete.response.500.errors.detail`; string, optional)
- `messages` (`issues.groups.delete.response.500.messages`; array of object, required)
  - `message` (`issues.groups.delete.response.500.messages.message`; string, required)
- `success` (`issues.groups.delete.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/issues/methods/ungroup/index.md
