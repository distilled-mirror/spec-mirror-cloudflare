---
title: "Get an Access JIT request log"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an Access JIT request log

Path: API Reference › Zero Trust › Access › Logs › JIT Requests

`GET /accounts/{account_id}/access/logs/jit_requests/{knock_request_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/logs/jit_requests/{knock_request_id}`

Gets an account-scoped Access JIT request summary and its lifecycle events in chronological order.

Accepted token permissions (at least one required): `Access: Audit Logs Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-jit-request-logs-get.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `knock_request_id` (`access-jit-request-logs-get.path.knock_request_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust access logs jit-requests get <knock-request-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/logs/jit_requests/$KNOCK_REQUEST_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const jitRequest = await client.zeroTrust.access.logs.jitRequests.get(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(jitRequest.knock_request_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
jit_request = client.zero_trust.access.logs.jit_requests.get(
    knock_request_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(jit_request.knock_request_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  jitRequest, err := client.ZeroTrust.Access.Logs.JitRequests.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.AccessLogJitRequestGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", jitRequest.KnockRequestID)
}

```

## Responses

### 200

Access JIT request log detail response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "app_aud": "string",
    "app_hostname": "string",
    "approvals_received": 0,
    "approver_emails": [
      "user@example.com"
    ],
    "created_at": "2014-01-01T05:20:00.12345Z",
    "expires_at": "2014-01-01T05:20:00.12345Z",
    "knock_request_id": "string",
    "purpose_justification": "string",
    "requester_email": "user@example.com",
    "status": "PENDING",
    "events": [
      {
        "actor_email": "user@example.com",
        "actor_idp": "string",
        "actor_uuid": "de359bf5-b5d6-4a92-8c70-836bc947b83a",
        "decision_outcome": "string",
        "ray_id": "string",
        "session_duration_seconds": 0,
        "success": true,
        "timestamp": "2014-01-01T05:20:00.12345Z",
        "type": "CREATED"
      }
    ]
  }
}
```

- `errors` (`access-jit-request-logs-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-jit-request-logs-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-jit-request-logs-get.response.200.errors.message`; string, required)
  - `documentation_url` (`access-jit-request-logs-get.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-jit-request-logs-get.response.200.errors.source`; object, optional)
    - `pointer` (`access-jit-request-logs-get.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-jit-request-logs-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-jit-request-logs-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-jit-request-logs-get.response.200.messages.message`; string, required)
  - `documentation_url` (`access-jit-request-logs-get.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-jit-request-logs-get.response.200.messages.source`; object, optional)
    - `pointer` (`access-jit-request-logs-get.response.200.messages.source.pointer`; string, optional)
- `success` (`access-jit-request-logs-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-jit-request-logs-get.response.200.result`; object, optional)
  - `app_aud` (`access-jit-request-logs-get.response.200.result.app_aud`; string, optional) — Audience of the Access application.
  - `app_hostname` (`access-jit-request-logs-get.response.200.result.app_hostname`; string, optional)
  - `approvals_received` (`access-jit-request-logs-get.response.200.result.approvals_received`; integer, optional) — Number of unique actors who approved the request.
  - `approver_emails` (`access-jit-request-logs-get.response.200.result.approver_emails`; array of string, optional) — Unique actors who approved the request.
    - format: `email`
  - `created_at` (`access-jit-request-logs-get.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `expires_at` (`access-jit-request-logs-get.response.200.result.expires_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `knock_request_id` (`access-jit-request-logs-get.response.200.result.knock_request_id`; string, optional) — Unique identifier for the JIT request.
  - `purpose_justification` (`access-jit-request-logs-get.response.200.result.purpose_justification`; string, optional)
  - `requester_email` (`access-jit-request-logs-get.response.200.result.requester_email`; string, optional)
    - format: `email`
  - `status` (`access-jit-request-logs-get.response.200.result.status`; string, optional) — JIT request status. `SPENT` is deprecated and interpreted as `APPROVED`.
    - one of `"PENDING"`, `"APPROVED"`, `"DENIED"`, `"CANCELED"`, `"SPENT"`
  - `events` (`access-jit-request-logs-get.response.200.result.events`; array of object, optional)
    - `actor_email` (`access-jit-request-logs-get.response.200.result.events.actor_email`; string, optional)
      - format: `email`
    - `actor_idp` (`access-jit-request-logs-get.response.200.result.events.actor_idp`; string, optional)
    - `actor_uuid` (`access-jit-request-logs-get.response.200.result.events.actor_uuid`; string, optional)
      - format: `uuid`
    - `decision_outcome` (`access-jit-request-logs-get.response.200.result.events.decision_outcome`; string, optional)
    - `ray_id` (`access-jit-request-logs-get.response.200.result.events.ray_id`; string, optional)
    - `session_duration_seconds` (`access-jit-request-logs-get.response.200.result.events.session_duration_seconds`; integer, optional)
    - `success` (`access-jit-request-logs-get.response.200.result.events.success`; boolean, optional)
    - `timestamp` (`access-jit-request-logs-get.response.200.result.events.timestamp`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `type` (`access-jit-request-logs-get.response.200.result.events.type`; string, optional)
      - one of `"CREATED"`, `"APPROVER_DECISION"`, `"COMMITTED"`, `"CANCELED"`, `"LOGIN_SUCCESS"`, `"REDIRECT_TO_ACTIVE"`

### 404

Access JIT request log not found

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`access-jit-request-logs-get.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-jit-request-logs-get.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`access-jit-request-logs-get.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`access-jit-request-logs-get.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Access JIT request log detail response failure

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`access-jit-request-logs-get.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-jit-request-logs-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-jit-request-logs-get.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-jit-request-logs-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/logs/jit-requests/methods/get/index.md
